<html><head></head><body><h1>Data Layer – <code>catan_companion_feature</code></h1>
<h2>Overview</h2>
<p>The data layer implements the repository interfaces defined in <code>domain</code> and is responsible for all local persistence via Room. It maps between domain models and database entities, handles errors uniformly, and is wired together through Koin DI.</p>
<p>No domain model ever leaks into the data layer's internal classes. All mapping between entities and domain models is done in <code>Mappers.kt</code>.</p>
<hr>
<h2>Package Structure</h2>
<pre><code>data/
└── local/
    ├── CatanDatabase.kt          – Room database definition
    ├── converter/
    │   └── Converters.kt         – TypeConverters for Room
    ├── dao/
    │   ├── GameDao.kt
    │   ├── PlayerDao.kt
    │   └── TurnDao.kt
    ├── entity/
    │   ├── GameEntity.kt
    │   ├── GamePlayerCrossRefEntity.kt
    │   ├── GameWithPlayers.kt
    │   ├── PlayerEntity.kt
    │   └── TurnEntity.kt
    └── mapper/
        └── Mappers.kt

core/
└── data/
    └── RepositoryHelpers.kt      – tryLocalRead / tryLocalWrite

di/
└── CatanDataModule.kt            – Koin module
</code></pre>
<hr>
<h2>Database</h2>
<p><strong>Class:</strong> <code>CatanDatabase</code> (extends <code>RoomDatabase</code>)
<strong>File:</strong> <code>data/local/CatanDatabase.kt</code>
<strong>Version:</strong> 1</p>
<h3>Tables</h3>

Table | Entity | Description
-- | -- | --
players | PlayerEntity | Global player registry, reusable across games
games | GameEntity | Game instances with embedded config
game_player_cross_ref | GamePlayerCrossRefEntity | Many-to-many join between games and players
turns | TurnEntity | All turns for all games


<hr>
<h2>Dependency Injection</h2>
<p><strong>File:</strong> <code>di/CatanDataModule.kt</code></p>
<p>All bindings are <code>single</code> scope.</p>
<pre><code>CatanDatabase         → single
PlayerDao             → single (from CatanDatabase)
GameDao               → single (from CatanDatabase)
TurnDao               → single (from CatanDatabase)
PlayerRepository      → single → PlayerRepositoryImpl(playerDao)
GameRepository        → single → GameRepositoryImpl(gameDao, playerDao)
TurnRepository        → single → TurnRepositoryImpl(turnDao)
</code></pre>
<p>Register with <code>startKoin { modules(catanDataModule) }</code> in the application entry point.</p></body></html><html><head></head><body><h1>Data Layer – <code>catan_companion_feature</code></h1>
<h2>Overview</h2>
<p>The data layer implements the repository interfaces defined in <code>domain</code> and is responsible for all local persistence via Room. It maps between domain models and database entities, handles errors uniformly, and is wired together through Koin DI.</p>
<p>No domain model ever leaks into the data layer's internal classes. All mapping between entities and domain models is done in <code>Mappers.kt</code>.</p>
<hr>
<h2>Package Structure</h2>
<pre><code>data/
└── local/
    ├── CatanDatabase.kt          – Room database definition
    ├── converter/
    │   └── Converters.kt         – TypeConverters for Room
    ├── dao/
    │   ├── GameDao.kt
    │   ├── PlayerDao.kt
    │   └── TurnDao.kt
    ├── entity/
    │   ├── GameEntity.kt
    │   ├── GamePlayerCrossRefEntity.kt
    │   ├── GameWithPlayers.kt
    │   ├── PlayerEntity.kt
    │   └── TurnEntity.kt
    └── mapper/
        └── Mappers.kt

core/
└── data/
    └── RepositoryHelpers.kt      – tryLocalRead / tryLocalWrite

di/
└── CatanDataModule.kt            – Koin module
</code></pre>
<hr>
<h2>Database</h2>
<p><strong>Class:</strong> <code>CatanDatabase</code> (extends <code>RoomDatabase</code>)
<strong>File:</strong> <code>data/local/CatanDatabase.kt</code>
<strong>Version:</strong> 1</p>
<h3>Tables</h3>

Table | Entity | Description
-- | -- | --
players | PlayerEntity | Global player registry, reusable across games
games | GameEntity | Game instances with embedded config
game_player_cross_ref | GamePlayerCrossRefEntity | Many-to-many join between games and players
turns | TurnEntity | All turns for all games


<hr>
<h2>Dependency Injection</h2>
<p><strong>File:</strong> <code>di/CatanDataModule.kt</code></p>
<p>All bindings are <code>single</code> scope.</p>
<pre><code>CatanDatabase         → single
PlayerDao             → single (from CatanDatabase)
GameDao               → single (from CatanDatabase)
TurnDao               → single (from CatanDatabase)
PlayerRepository      → single → PlayerRepositoryImpl(playerDao)
GameRepository        → single → GameRepositoryImpl(gameDao, playerDao)
TurnRepository        → single → TurnRepositoryImpl(turnDao)
</code></pre>
<p>Register with <code>startKoin { modules(catanDataModule) }</code> in the application entry point.</p></body></html>