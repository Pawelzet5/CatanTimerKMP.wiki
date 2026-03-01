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
    val secondaryPlayerId: Long? = null,
    val redDice: Int? = null,
    val yellowDice: Int? = null,
    val eventDice: EventDiceType? = null,
    val durationMillis: Long = 0L
)
```
- Tura zapisywana do bazy natychmiast przy tworzeniu i nadpisywana przy każdej zmianie
- `id` nadawane przez bazę – `addTurn` zwraca `Result<Long, DataError.Local>`, koordynator natychmiast aktualizuje obiekt przez `copy(id = ...)`
- `number` liczony od zera – UI wyświetla `number + 1`
- `number % players.size` wyznacza indeks gracza głównego w `players`
- `eventDice` jest zawsze nullem gdy `GameExpansion.CITIES_AND_KNIGHTS` nie jest w `expansions`
- `secondaryPlayerId` jest nullem gdy `specialTurnRuleEnabled = false`; ustawiane przez `TurnFactory` jako `players[(playerIndex + 3) % players.size]`
- `durationMillis` sumuje czas obu graczy przy `specialTurnRule` – brak osobnego pola dla secondary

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
    val turnDurationMillis: Long,
    val expansions: Set<GameExpansion>,
    val specialTurnRuleEnabled: Boolean,
    val players: List<Player>
) {
    init {
        require(!specialTurnRuleEnabled || players.size >= 5) {
            "Special turn rule requires at least 5 players"
        }
    }

    val hasEventDice: Boolean
        get() = GameExpansion.CITIES_AND_KNIGHTS in expansions
}

enum class GameExpansion {
    SEAFARERS,
    CITIES_AND_KNIGHTS
}
```
- `GameMode` zastąpiony przez `Set<GameExpansion>` – tryby nie są wzajemnie wykluczające się
- `STANDARD` to domyślny stan gdy `expansions` jest puste – nie potrzebuje osobnego enuma
- Tryb bez timera nie jest przewidziany
- `specialTurnRuleEnabled` – mechanika 5-6 graczy: gracz główny rzuca kośćmi → timer gracza głównego → timer gracza `+3` → następna tura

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
    val latestTurn: Turn,
    val selectedTurn: Turn,
    val recentTurns: List<Turn> // max 3 poprzednie tury dostępne do nawigacji
) {
    val isActiveTurnSelected: Boolean
        get() = selectedTurn.id == latestTurn.id
}
```
- `selectedTurn` inicjalizowane jako ostatnia tura przy `startSession`, równe `latestTurn`
- `latestTurn` przechowuje bezpośrednią referencję do aktywnej tury – eliminuje potrzebę odpytywania bazy w `completeTurn` i `selectActiveTurn`
- `latestTurn` aktualizowane przy `startSession` (jako `currentTurn`) oraz przy `completeTurn` (jako `nextTurnWithId`)
- `isActiveTurnSelected` uproszczone do porównania `id` – nie wymaga już inferowania pozycji aktywnej tury przez `recentTurns`
- `recentTurns` jest listą tur poprzedzających `latestTurn`, nie kursora `selectedTurn` – przesuwa się wyłącznie przy `completeTurn`
- `totalTurnsPlayed` usunięte – redundantne, możliwe do wyliczenia gdy potrzebne

---

## TurnFactory
```kotlin
object TurnFactory {
    fun createFirst(config: GameConfig): Turn
    fun createNext(currentTurn: Turn, config: GameConfig): Turn
}
```
- Wydzielona logika tworzenia tur – `GameSessionCoordinator` używa `TurnFactory` zamiast inline'owej logiki
- `createFirst`: `number = 0`, `playerIndex = 0`, secondary = `players[(0 + 3) % players.size]` gdy `specialTurnRuleEnabled`
- `createNext`: `nextNumber = currentTurn.number + 1`, `playerIndex = nextNumber % players.size`, secondary = `players[(playerIndex + 3) % players.size]`

---

## Repozytoria

### TurnRepository
```kotlin
interface TurnRepository {
    suspend fun addTurn(turn: Turn): Result<Long, DataError.Local>
    suspend fun updateTurn(turn: Turn): EmptyResult<DataError.Local>
    suspend fun getLastTurn(gameId: Long): Result<Turn, DataError.Local>
    suspend fun getTurnsForGame(gameId: Long): Result<List<Turn>, DataError.Local>
}
```
- `addTurn` zwraca `Result<Long>` z nadanym przez bazę `id` – nie `EmptyResult`
- `getLastTurn` zwraca `NOT_FOUND` gdy brak tur – nie `Result<Turn?>`
- Kolejność tur gwarantowana przez `ORDER BY number ASC` w DAO
- `getLastTurn` nie jest już wywoływane przez `GameSessionCoordinator` w `completeTurn` ani `selectActiveTurn` – aktywna tura dostępna przez `session.latestTurn`

### GameRepository
```kotlin
interface GameRepository {
    suspend fun addGame(config: GameConfig): Result<Long, DataError.Local>
    suspend fun getGame(gameId: Long): Result<Game, DataError.Local>
    suspend fun getActiveGame(): Result<Game, DataError.Local>
    suspend fun getGames(): Result<List<Game>, DataError.Local>
    suspend fun saveGameAsFinished(gameId: Long): EmptyResult<DataError.Local>
}
```
- `getGame` zwraca `NOT_FOUND` gdy brak gry – nie `Result<Game?>`

---

## GameSessionCoordinator

```kotlin
class GameSessionCoordinator(
    private val gameRepository: GameRepository,
    private val turnRepository: TurnRepository
) {
    val currentSession: StateFlow<GameSession?>

    suspend fun startSession(gameId: Long): EmptyResult<DataError.Local>
    suspend fun finishSession(): EmptyResult<DataError.Local>
    suspend fun completeTurn(durationMillis: Long): Result<Unit, Error>
    fun selectTurn(turn: Turn)
    fun selectActiveTurn()
    suspend fun updateSelectedTurnDice(redDice: Int?, yellowDice: Int?, eventDice: EventDiceType?): EmptyResult<DataError.Local>
    suspend fun updateSelectedTurnDuration(durationMillis: Long): EmptyResult<DataError.Local>
}
```
- Singleton w Koin
- `startSession` czyści poprzedni stan przed inicjalizacją – obsługuje zarówno nową grę jak i wznowienie
- `PlayerRepository` usunięty z zależności – gracze dostępni przez `game.config.players`
- Nie jest interfejsem – testowany przez wstrzykiwanie fałszywych repozytoriów
- `selectTurn` nie zwraca Result – czysta operacja in-memory bez możliwości błędu; gdy sesja jest null operacja jest ignorowana z logiem diagnostycznym
- `selectActiveTurn` enkapsuluje powrót do aktywnej tury przez ustawienie `selectedTurn = latestTurn` – czysta operacja in-memory, nie może zwrócić błędu; ViewModel nie musi samodzielnie orkiestrować `getLastTurn` + `selectTurn`
- `completeTurn` zwraca `Result<Unit, Error>` i używa `IllegalOperationError` gdy `!isActiveTurnSelected` – UI powinno blokować przycisk "Dalej" na podstawie `isActiveTurnSelected`
- Współbieżne wywołania `updateSelectedTurnDice` i `updateSelectedTurnDuration` mogą prowadzić do utraty danych (clobber) – serializacja wywołań jest odpowiedzialnością ViewModelu, nie koordynatora

### IllegalOperationError
```kotlin
data object IllegalOperationError : Error
```
- `data object` zamiast interfejsu – umożliwia porównywanie przez `==` i użycie w `when`
- Używany przez `completeTurn` gdy wywoływane podczas przeglądania historii

---

## Testowanie

### DataPreparer (funkcje pomocnicze do testów)
- Prefix `make` – funkcje `makeTestPlayers`, `makeTestGame`, `makeTestGameConfig`, `makeTestTurn`, `makeTestTurns`
- Umieszczony w pakiecie domenowym obok testów

### FakeTurnRepository
- `addTurn` zwraca `Result<Long>` z auto-inkrementowanym `nextId`
- `addTurns(vararg turns)` do prepopulacji – przesuwa `nextId` powyżej największego `id` aby uniknąć kolizji
- `clear()` resetuje `nextId = 1L` oraz wszystkie flagi błędów
- Granularne flagi błędów: `shouldFailOnAdd`, `shouldFailOnUpdate`, `shouldFailOnGetLast`, `shouldFailOnGetAll`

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
- `TopAppBar` z numerem tury (`turn.number + 1`) oraz przyciskami back/forward zarządzany przez `GameViewModel`
- `AppViewModel` obserwuje tylko `hasActiveSession` na potrzeby `NavigationDrawer`
- Osobne Composable dla `DICE_SELECTION`, `ROBBER`, `TIMER` z `SharedViewModel` scopowanym do `GameNavGraph`