# CatanTimer KMP – Decyzje Biznesowe i Architektoniczne

## Zasady ogólne
- Wszystkie repozytoria operują na modelach domenowych – mapowanie do/z encji bazodanowych należy wyłącznie do warstwy data
- Brak mechanizmu pending changes – każda zmiana stanu tury trafia do bazy natychmiast
- Wszystkie operacje mogące się nie powieść zwracają `Result<D, DataError.Local>` lub `EmptyResult<DataError.Local>`

---

## Encje domenowe

### Turn
```kotlin
data class Turn(
    val id: Long = 0L,
    val number: Int,
    val playerId: Long,
    val redDice: Int? = null,
    val yellowDice: Int? = null,
    val eventDice: EventDiceType? = null,
    val durationMillis: Long = 0L
)
```
- Tura zapisywana do bazy natychmiast przy tworzeniu i nadpisywana przy każdej zmianie
- `eventDice` jest zawsze nullem dla trybów innych niż `CITIES_AND_KNIGHTS`

### Player
```kotlin
data class Player(
    val id: Long = -1L,
    val name: String = ""
)
```
- Lista graczy jest niezmienna po rozpoczęciu gry

### GameConfig
```kotlin
data class GameConfig(
    val gameMode: GameMode,
    val turnDurationMillis: Long,
    val players: List<Player>
)
```
- Tryb bez timera nie jest przewidziany
- `GameMode.CITIES_AND_KNIGHTS` jako jedyny tryb udostępniający `eventDice`:
```kotlin
fun GameMode.supportsEventDice(): Boolean = this == GameMode.CITIES_AND_KNIGHTS
```

### Game
```kotlin
data class Game(
    val id: Long,
    val config: GameConfig,
    val status: GameStatus
)

enum class GameStatus { ACTIVE, FINISHED }
```

### GameSession
```kotlin
data class GameSession(
    val game: Game,
    val selectedTurn: Turn,
    val recentTurns: List<Turn> // max 3 poprzednie tury dostępne do nawigacji
) {
    val isViewingActiveTurn: Boolean
        get() = recentTurns.maxOfOrNull { it.number }
            ?.let { selectedTurn.number > it } ?: true
}
```
- `selectedTurn` inicjalizowane jako ostatnia tura przy `startSession`
- Brak osobnej `activeTurn` – ostatnia tura dostępna przez `getLastTurn` z repozytorium

---

## Repozytoria

### TurnRepository
```kotlin
interface TurnRepository {
    suspend fun addTurn(turn: Turn): EmptyResult<DataError.Local>
    suspend fun updateTurn(turn: Turn): EmptyResult<DataError.Local>
    suspend fun getLastTurn(gameId: Long): Result<Turn?, DataError.Local>
    suspend fun getTurnsForGame(gameId: Long): Result<List<Turn>, DataError.Local>
}
```
- Kolejność tur gwarantowana przez `ORDER BY number ASC` w DAO

### GameRepository
```kotlin
interface GameRepository {
    suspend fun addGame(config: GameConfig): Result<Long, DataError.Local>
    suspend fun getGame(gameId: Long): Result<Game?, DataError.Local>
    suspend fun getActiveGame(): Result<Game?, DataError.Local>
    suspend fun getGames(): Result<List<Game>, DataError.Local>
    suspend fun saveGameAsFinished(gameId: Long): EmptyResult<DataError.Local>
}
```

---

## GameSessionCoordinator

```kotlin
class GameSessionCoordinator(
    private val gameRepository: GameRepository,
    private val playerRepository: PlayerRepository,
    private val turnRepository: TurnRepository
) {
    val currentSession: StateFlow<GameSession?>

    suspend fun startSession(gameId: Long): EmptyResult<DataError.Local>
    suspend fun finishSession(): EmptyResult<DataError.Local>
    suspend fun completeTurn(durationMillis: Long): EmptyResult<DataError.Local>
    fun selectTurn(turn: Turn)
    suspend fun selectActiveTurn(): EmptyResult<DataError.Local>
    suspend fun updateSelectedTurnDice(redDice: Int?, yellowDice: Int?, eventDice: EventDiceType?): EmptyResult<DataError.Local>
    suspend fun updateSelectedTurnDuration(durationMillis: Long): EmptyResult<DataError.Local>
}
```
- Singleton w Koin
- `startSession` czyści poprzedni stan przed inicjalizacją – obsługuje zarówno nową grę jak i wznowienie
- Nie jest interfejsem – testowany przez wstrzykiwanie fałszywych repozytoriów
- `selectTurn` nie zwraca Result – czysta operacja in-memory bez możliwości błędu
- `selectActiveTurn` enkapsuluje powrót do aktywnej tury – ViewModel nie musi samodzielnie orkiestrować `getLastTurn` + `selectTurn`

---

## Nawigacja między turami i widokami

- Swobodna nawigacja back/forward między `DICE_SELECTION / ROBBER / TIMER` w ramach bieżącej tury
- Cofnięcie do poprzedniej tury – wszystkie trzy widoki dostępne
- Cofnięcie o 2-3 tury – tylko widok `DICE_SELECTION`
- Cofanie o więcej niż 3 tury niemożliwe
- Brak domenowego `undoTurn` – cofanie to wyłącznie nawigacja po historii w UI
- Zatwierdzenie bieżącej tury następuje przez kliknięcie "Dalej" w widoku timera

---

## Warstwa prezentacji

### Timer
- `TimerManager` w warstwie prezentacji
- `TimeSource` jako abstrakcja platformowa zamiast bezpośredniego `SystemClock`
- Przy przeglądaniu poprzedniej tury `durationMillis` z bazy + `turnDurationMillis` z `GameConfig` pozwalają wyliczyć elapsed time

### Nawigacja
- `GameNavGraph` jako zagnieżdżony graf nawigacyjny z własnym `Scaffold` i `TopAppBar`
- `TopAppBar` z numerem tury oraz przyciskami back/forward zarządzany przez `GameViewModel`
- `AppViewModel` obserwuje tylko `hasActiveSession` na potrzeby `NavigationDrawer`
- Osobne Composable dla `DICE_SELECTION`, `ROBBER`, `TIMER` z `SharedViewModel` scopowanym do `GameNavGraph`