# ZType Spatial : document de conception (V1)

> Ce document décrit l'architecture de la V1. Il sera mis à jour à chaque fois que l'architecture évolue (V2, V3, V4).
> Version 1.1 (20/12/2026) : ajustée pendant la préparation du TP (signatures de `WorldRenderer.draw`, `EnemyFactory.create`, `ScoreSystem.registerKill`, ajout de `GameSession.entities`, `addEnemy` et `TargetingSystem.releaseIf`).
> Les diagrammes sont en Mermaid : ils s'affichent directement sur GitHub, et dans VS Code avec l'extension **Markdown Preview Mermaid Support**.

---

## Sommaire

1. [Comment fonctionne un jeu vidéo](#1-comment-fonctionne-un-jeu-vidéo)
2. [Les couches de l'application](#2-les-couches-de-lapplication)
3. [Arborescence des fichiers](#3-arborescence-des-fichiers)
4. [Diagrammes de classes UML](#4-diagrammes-de-classes-uml)
5. [Chaque classe et pourquoi elle existe](#5-chaque-classe-et-pourquoi-elle-existe)
6. [Comment tout s'enchaîne](#6-comment-tout-senchaîne)
7. [De Java à JavaScript : ce qui change](#7-de-java-à-javascript--ce-qui-change)
8. [Les design patterns : utiles ou pas ?](#8-les-design-patterns--utiles-ou-pas-)
9. [La règle d'extensibilité, vérifiée](#9-la-règle-dextensibilité-vérifiée)
10. [Le fichier de configuration](#10-le-fichier-de-configuration)
11. [Règles du jeu : précisions et cas limites](#11-règles-du-jeu--précisions-et-cas-limites)

---

## 1. Comment fonctionne un jeu vidéo

Ton jeu de Memory réagissait à des **événements** : un clic, et le code s'exécute. Rien ne bouge tant que le joueur ne fait rien.

Un jeu d'action est différent : les ennemis descendent même si tu ne touches à rien. Il faut donc une **boucle de jeu** qui tourne en permanence, environ 60 fois par seconde. À chaque tour (une *frame*, ou image), elle fait toujours les trois mêmes choses :

```
┌──────────────────────────────────────────────┐
│  1. Lire les entrées   (touches tapées)      │
│  2. Mettre à jour      (déplacer, collisions)│
│  3. Dessiner           (effacer + redessiner)│
└──────────────────────────────────────────────┘
          ↑                          │
          └──────── frame suivante ──┘
```

Deux idées clés à retenir dès maintenant :

- **Le canvas n'a pas de mémoire.** Ce n'est pas le DOM : on ne « déplace » pas un ennemi, on efface tout l'écran et on redessine tout, à chaque frame.
- **Le delta time (`dt`).** Un écran à 144 Hz fait 144 frames par seconde, un vieil ordinateur peut-être 30. Si un ennemi avance de 2 pixels par frame, il irait presque 5 fois plus vite sur le premier. La solution : on exprime toutes les vitesses **en pixels par seconde**, et à chaque frame on multiplie par le temps écoulé depuis la frame précédente : `y += speed * dt`. Résultat : même vitesse réelle partout.

---

## 2. Les couches de l'application

Tu as vu le développement en couches en Java (présentation, métier, accès aux données). Ici c'est la même idée, adaptée à un jeu. Chaque couche a un rôle, et **une couche n'a le droit de connaître que les couches situées en dessous d'elle**.

```mermaid
flowchart TD
    main["main.js<br/>(point d'entrée)"] --> core
    core["core<br/>boucle, machine à états, clavier, partie"] --> states
    states["states<br/>menu, en jeu, pause, game over"] --> systems
    states --> render
    systems["systems<br/>ciblage, collisions, score, apparition"] --> factories
    systems --> entities
    factories["factories<br/>fabrique d'ennemis"] --> entities
    render["render<br/>dessin sur le canvas"] -. lit seulement .-> entities
    entities["entities<br/>vaisseau, ennemis, projectiles, explosions"] --> data
    data["data<br/>configuration, mots, sauvegarde"]
    utils["utils<br/>fonctions mathématiques"]
```

| Couche | Rôle | Ne doit jamais… |
|---|---|---|
| **core** | Faire tourner le jeu : boucle, enchaînement des états, clavier, déroulement d'une partie | contenir des règles propres à un écran précis |
| **states** | Un écran du jeu = un état. Décide quoi faire d'une touche et quoi afficher | dessiner pixel par pixel (il délègue au render) |
| **entities** | Les objets du monde : position, vitesse, état | dessiner, ou connaître les autres entités qu'il ne cible pas |
| **factories** | Fabriquer des ennemis correctement initialisés | gérer leur cycle de vie |
| **systems** | Les règles du jeu qui concernent plusieurs entités (ciblage, collisions, score…) | dessiner |
| **render** | Transformer l'état du jeu en dessin | modifier l'état du jeu (lecture seule) |
| **data** | Constantes, liste de mots, sauvegarde du meilleur score | dépendre d'une autre couche |
| **utils** | Petites fonctions pures (distance, nombre aléatoire) | avoir un état |

**La règle d'or de ce projet : la logique ne dessine pas, le dessin ne décide pas.** Un `Enemy` sait où il est et quelles lettres ont été tapées, mais il ne sait pas à quoi il ressemble. Le `WorldRenderer` sait le dessiner, mais il ne le déplace jamais. Avantage concret : en V2, quand tu remplaceras les formes géométriques par de vraies images, tu ne toucheras **que** la couche render.

---

## 3. Arborescence des fichiers

Un fichier = une classe = une responsabilité. Le nom du fichier est le nom de la classe (comme en Java).

```
ztype-spatial/
├── index.html                  ← une seule page, avec un <canvas>
├── css/
│   └── style.css               ← centre le canvas, fond noir
├── docs/
│   ├── conception.md           ← ce document
│   ├── tp-enonce.md            ← (à venir) les missions
│   └── tp-correction.md        ← (à venir) les corrections
└── js/
    ├── main.js                 ← crée le Game et le démarre
    ├── core/
    │   ├── Game.js             ← chef d'orchestre
    │   ├── GameLoop.js         ← requestAnimationFrame + delta time
    │   ├── StateMachine.js     ← pile d'états (menu, jeu, pause…)
    │   ├── InputManager.js     ← écoute le clavier
    │   └── GameSession.js      ← une partie en cours
    ├── states/
    │   ├── State.js            ← classe de base (« abstraite »)
    │   ├── MenuState.js
    │   ├── PlayState.js
    │   ├── PauseState.js
    │   └── GameOverState.js
    ├── entities/
    │   ├── Entity.js           ← classe de base (« abstraite »)
    │   ├── Ship.js
    │   ├── Enemy.js
    │   ├── Bullet.js
    │   └── Explosion.js
    ├── factories/
    │   └── EnemyFactory.js
    ├── systems/
    │   ├── TargetingSystem.js  ← verrouillage + validation des lettres
    │   ├── CollisionSystem.js
    │   ├── ScoreSystem.js      ← points + précision
    │   ├── SpawnSystem.js      ← fait apparaître les ennemis
    │   └── WordPicker.js       ← choisit un mot dont la 1re lettre est libre
    ├── render/
    │   ├── Renderer.js         ← primitives : cercle, polygone, texte
    │   ├── WorldRenderer.js    ← dessine les entités
    │   ├── HudRenderer.js      ← score, vies
    │   ├── ScreenRenderer.js   ← menu, pause, game over
    │   └── Starfield.js        ← fond étoilé animé
    ├── data/
    │   ├── config.js           ← TOUTES les constantes
    │   ├── words.js            ← liste de mots
    │   └── HighScoreStorage.js ← localStorage
    └── utils/
        └── math.js             ← distance(), randomBetween()…
```

> ⚠️ **Modules ES et `file://`** : un fichier `index.html` qui charge `<script type="module">` ne fonctionne **pas** si tu l'ouvres en double-cliquant dessus (le navigateur bloque les modules en `file://`). Dans VS Code, installe l'extension **Live Server** et fais « Open with Live Server ». Sur GitHub Pages ou itch.io, ça marchera directement.

---

## 4. Diagrammes de classes UML

Le diagramme complet ferait plus de 25 classes sur une seule image, ce qui est illisible. Il est donc découpé en trois vues qui se recoupent : le **squelette** (core + states), la **partie** (session, entités, systèmes) et l'**affichage** (render).

### Légende

| Notation Mermaid | Signification UML | Exemple ici |
|---|---|---|
| `A <\|-- B` | B **hérite** de A (`extends`) | `Entity <\|-- Enemy` |
| `A *-- B` | **composition** : A crée et possède B, B meurt avec A | `GameSession *-- Ship` |
| `A o-- B` | **agrégation** : A contient des B, mais ne les crée pas forcément | `StateMachine o-- State` |
| `A --> B` | **association** : A garde une référence vers B | `Bullet --> Enemy` |
| `A ..> B` | **dépendance** : A utilise ou crée B, sans le garder | `EnemyFactory ..> Enemy` |
| `+` / `-` | public / privé (en JS : `#champ`) | `-stack` |
| `$` | statique (`static`) | |
| `*` après une méthode | méthode abstraite (à redéfinir) | `update(dt)*` |

### 4.1 Le squelette : core et states

```mermaid
classDiagram
    direction TB

    class Game {
        +renderer : Renderer
        +input : InputManager
        +states : StateMachine
        +highScores : HighScoreStorage
        -loop : GameLoop
        -starfield : Starfield
        +start() void
        -update(dt) void
        -render() void
    }

    class GameLoop {
        -lastTime : number
        -running : boolean
        -onUpdate : Function
        -onRender : Function
        +start() void
        +stop() void
        -tick(timestamp) void
    }

    class InputManager {
        -pendingKeys : string[]
        +consumeKeys() string[]
        -onKeyDown(event) void
    }

    class StateMachine {
        -stack : State[]
        +current : State
        +change(state) void
        +push(state) void
        +pop() void
        +handleKey(key) void
        +update(dt) void
        +render(renderer) void
    }

    class State {
        <<abstract>>
        +game : Game
        +enter() void
        +exit() void
        +handleKey(key)* void
        +update(dt) void
        +render(renderer)* void
    }

    class MenuState {
        -bestScore : number
        -screens : ScreenRenderer
    }

    class PlayState {
        -session : GameSession
        -worldRenderer : WorldRenderer
        -hud : HudRenderer
    }

    class PauseState {
        -screens : ScreenRenderer
    }

    class GameOverState {
        -result : GameResult
        -isNewRecord : boolean
        -screens : ScreenRenderer
    }

    Game *-- GameLoop
    Game *-- InputManager
    Game *-- StateMachine
    Game *-- Renderer
    Game *-- HighScoreStorage
    Game *-- Starfield
    StateMachine o-- "0..*" State : pile
    State --> Game
    State <|-- MenuState
    State <|-- PlayState
    State <|-- PauseState
    State <|-- GameOverState
    PlayState *-- GameSession
    MenuState ..> PlayState : crée (Entrée)
    PlayState ..> PauseState : empile (Échap)
    PlayState ..> GameOverState : remplace (plus de vies)
    PauseState ..> MenuState : remplace (quitter)
    GameOverState ..> PlayState : crée (rejouer)
    GameOverState ..> MenuState : remplace (menu)
```

> Les quatre états concrets redéfinissent `handleKey` et `render`, et selon les besoins `update` et `enter`. Pour garder le diagramme lisible, ces méthodes ne sont écrites que dans `State`.

### 4.2 La partie : session, entités, systèmes, fabrique

```mermaid
classDiagram
    direction TB

    class GameSession {
        +ship : Ship
        +enemies : Enemy[]
        +bullets : Bullet[]
        +explosions : Explosion[]
        +lives : number
        +score : ScoreSystem
        +targeting : TargetingSystem
        -spawner : SpawnSystem
        -collisions : CollisionSystem
        +handleLetter(letter) void
        +update(dt) void
        +destroyEnemy(enemy) void
        +enemyEscaped(enemy) void
        +entities : Entity[]
        +addEnemy(enemy) void
        +usedFirstLetters() Set
        +isOver() boolean
        +getResult() GameResult
        -fireBullet(enemy, isFinal) void
        -removeDeadEntities() void
    }

    class Entity {
        <<abstract>>
        +x : number
        +y : number
        +radius : number
        +alive : boolean
        +kind : string
        +update(dt)* void
        +destroy() void
    }

    class Ship {
        +angle : number
        +targetAngle : number
        +aimAt(target) void
        +update(dt) void
    }

    class Enemy {
        +word : string
        +typedCount : number
        +speed : number
        +targetX : number
        +targetY : number
        +firstLetter : string
        +typedPart : string
        +remainingPart : string
        +expectedLetter() string
        +typeLetter(letter) boolean
        +isWordComplete() boolean
        +update(dt) void
    }

    class Bullet {
        +target : Enemy
        +speed : number
        +isFinal : boolean
        +hasReachedTarget() boolean
        +update(dt) void
    }

    class Explosion {
        +particles : object[]
        +age : number
        +duration : number
        +progress : number
        +update(dt) void
    }

    class EnemyFactory {
        -wordPicker : WordPicker
        +create(type, excludedLetters, destination) Enemy
    }

    class WordPicker {
        -words : string[]
        +pick(excludedLetters) string
    }

    class TargetingSystem {
        -target : Enemy
        +current : Enemy
        +handleLetter(letter, enemies, ship) TypingResult
        +release() void
        +releaseIf(enemy) void
        -findCandidate(letter, enemies, ship) Enemy
    }

    class ScoreSystem {
        +points : number
        +hits : number
        +misses : number
        +kills : number
        +accuracy : number
        +registerHit() void
        +registerMiss() void
        +registerKill() void
    }

    class SpawnSystem {
        -timer : number
        -factory : EnemyFactory
        +update(dt, session) void
    }

    class CollisionSystem {
        +update(session) void
        -checkBullets(session) void
        -checkEnemies(session) void
        -touches(a, b) boolean
        -isBelowScreen(entity) boolean
    }

    Entity <|-- Ship
    Entity <|-- Enemy
    Entity <|-- Bullet
    Entity <|-- Explosion

    GameSession *-- Ship
    GameSession *-- "0..*" Enemy
    GameSession *-- "0..*" Bullet
    GameSession *-- "0..*" Explosion
    GameSession *-- ScoreSystem
    GameSession *-- TargetingSystem
    GameSession *-- SpawnSystem
    GameSession *-- CollisionSystem

    SpawnSystem *-- EnemyFactory
    EnemyFactory *-- WordPicker
    EnemyFactory ..> Enemy : crée
    TargetingSystem --> "0..1" Enemy : cible verrouillée
    Bullet --> Enemy : cible
    CollisionSystem ..> GameSession : signale
```

### 4.3 L'affichage : render

```mermaid
classDiagram
    direction TB

    class Renderer {
        -ctx : CanvasRenderingContext2D
        +width : number
        +height : number
        +clear() void
        +fillRect(x, y, w, h, color) void
        +fillCircle(x, y, radius, color) void
        +strokePolygon(points, color) void
        +drawText(text, x, y, style) void
        +measureText(text, font) number
        +withAlpha(alpha, drawFunction) void
    }

    class WorldRenderer {
        -drawers : Map~string, Function~
        +draw(renderer, entities, target) void
        -drawShip(renderer, ship) void
        -drawEnemy(renderer, enemy, isTarget) void
        -drawWord(renderer, enemy) void
        -drawBullet(renderer, bullet) void
        -drawExplosion(renderer, explosion) void
    }

    class HudRenderer {
        +draw(renderer, session) void
    }

    class ScreenRenderer {
        +drawMenu(renderer, bestScore) void
        +drawPauseOverlay(renderer) void
        +drawGameOver(renderer, result, isNewRecord) void
    }

    class Starfield {
        -stars : object[]
        +update(dt) void
        +draw(renderer) void
    }

    WorldRenderer ..> Renderer : utilise
    HudRenderer ..> Renderer : utilise
    ScreenRenderer ..> Renderer : utilise
    Starfield ..> Renderer : utilise
    WorldRenderer ..> Entity : lit
    HudRenderer ..> GameSession : lit
    PlayState *-- WorldRenderer
    PlayState *-- HudRenderer
    MenuState *-- ScreenRenderer
    PauseState *-- ScreenRenderer
    GameOverState *-- ScreenRenderer
```

### Objets de données (pas des classes)

Deux résultats circulent entre les classes. Ce ne sont pas des classes mais de simples objets figés avec `Object.freeze()`, l'équivalent JS le plus proche d'un **record** Java :

- `TypingResult` : `{ hit, enemy, completed }`, renvoyé par `TargetingSystem.handleLetter()`.
- `GameResult` : `{ score, accuracy, kills }`, renvoyé par `GameSession.getResult()` et affiché au game over.

---

## 5. Chaque classe et pourquoi elle existe

### Couche core

**`Game`** : le chef d'orchestre. Il crée les gros objets (canvas, `Renderer`, `InputManager`, `StateMachine`, `GameLoop`, `HighScoreStorage`, `Starfield`) et les relie entre eux. À chaque frame, il distribue les touches à l'état courant, puis demande la mise à jour et le dessin. Il ne contient **aucune règle du jeu** : il ne sait même pas ce qu'est un ennemi.
*Pourquoi ?* Il faut un endroit unique où tout est assemblé, pour que les autres classes reçoivent ce dont elles ont besoin au lieu d'aller le chercher (c'est de l'**injection de dépendances**, comme quand tu passes un DAO au constructeur d'un service).

**`GameLoop`** : la boucle `requestAnimationFrame`. Elle calcule `dt` (en secondes), le **plafonne** (si tu changes d'onglet, le navigateur met la boucle en pause, et au retour `dt` vaudrait 30 secondes : tous les ennemis se téléporteraient en bas), puis appelle deux fonctions qu'on lui a données : `onUpdate(dt)` et `onRender()`.
*Pourquoi une classe à part ?* Elle ne sait rien du jeu. Tu pourrais la réutiliser telle quelle dans un autre projet.

**`StateMachine`** : gère une **pile** d'états. `change()` remplace tout (menu → jeu), `push()` empile (jeu → pause), `pop()` dépile (pause → retour au jeu, exactement où on en était). Seul l'état du dessus reçoit les touches et est mis à jour, mais **tous** sont dessinés de bas en haut : c'est ce qui permet d'afficher le jeu figé derrière le voile de la pause.
*Pourquoi ?* Sans elle, on aurait un `if (state === "menu") … else if (state === "play") …` dans chaque méthode, qui grossirait à chaque nouvel écran.

**`InputManager`** : écoute `keydown` sur la fenêtre et range les touches dans une file d'attente. Le `Game` vide cette file au début de chaque frame (`consumeKeys()`).
*Pourquoi ne pas réagir directement dans l'écouteur ?* Parce que l'événement clavier peut arriver n'importe quand, même au milieu d'un dessin. En stockant les touches et en les traitant au début de la frame, toute la logique se déroule dans un ordre prévisible. Il filtre aussi les touches répétées (touche maintenue enfoncée) et ignore toutes les touches qui ne servent pas au jeu.

**`GameSession`** : une partie en cours. Elle possède le vaisseau, les listes d'ennemis, de projectiles et d'explosions, les vies et les systèmes. Son getter `entities` les rassemble dans un seul tableau, dans l'ordre de dessin. Elle fait le lien entre eux : quand le `CollisionSystem` détecte qu'un ennemi a atteint le vaisseau, il appelle `session.enemyEscaped(enemy)`, et c'est la session qui retire une vie, libère la cible et crée une explosion.
*Pourquoi ne pas tout mettre dans `PlayState` ?* `PlayState` gère l'**écran** (touche Échap, dessin), la session gère la **partie**. En V2, le hangar aura besoin d'accéder à la session (score, vies) sans rien savoir de l'écran de jeu. Et rejouer = créer une nouvelle `GameSession`, rien à réinitialiser à la main.

### Couche states

**`State`** (base « abstraite ») : définit le contrat commun à tous les écrans : `enter()`, `exit()`, `handleKey(key)`, `update(dt)`, `render(renderer)`. Elle garde une référence vers le `Game` pour pouvoir changer d'état (`this.game.states.change(...)`). `enter()`, `exit()` et `update(dt)` ne font rien par défaut (le menu et la pause n'ont rien à mettre à jour) ; `handleKey` et `render` lèvent une erreur si une classe fille oublie de les redéfinir.

**`MenuState`** : affiche le titre, le meilleur score et « Appuie sur Entrée ». Sur Entrée → `change(new PlayState(game))`.

**`PlayState`** : l'écran de jeu. Échap → `push(new PauseState(game))`. Une lettre → `session.handleLetter(letter)`. À chaque frame, met à jour la session et vérifie `session.isOver()` → `change(new GameOverState(game, session.getResult()))`.

**`PauseState`** : son `update()` ne fait rien, donc le jeu en dessous est figé. Dessine un voile semi-transparent avec « PAUSE ». Échap → `pop()`. Q → retour au menu.

**`GameOverState`** : à l'entrée, envoie le score à `HighScoreStorage` et retient s'il s'agit d'un nouveau record. Affiche score, précision, ennemis détruits. Entrée → rejouer, Échap → menu.

### Couche entities

**`Entity`** (base « abstraite ») : ce que tous les objets du monde ont en commun : une position (`x`, `y`), un rayon (pour les collisions), un drapeau `alive`, une méthode `update(dt)` à redéfinir, une méthode `destroy()` (qui passe `alive` à `false`) et une propriété `kind` (« ship », « enemy »…) qui sert au render pour savoir comment dessiner l'objet.
*Pourquoi `alive` plutôt que de supprimer tout de suite ?* Supprimer un élément d'un tableau pendant qu'on le parcourt provoque des bugs (des éléments sautés). On marque d'abord, et on nettoie tout d'un coup en fin de frame (`removeDeadEntities()`, avec `filter`).

**`Ship`** : ton vaisseau, fixe en bas au centre. Il a un `angle` et `aimAt(enemy)` le fait pivoter vers la cible. L'angle est une donnée (où pointe le vaisseau), le dessin du triangle est fait par le render.

**`Enemy`** : un mot, l'avancement de la frappe (`typedCount`) et une vitesse. Il descend vers la position du vaisseau. Ses méthodes répondent aux questions dont le ciblage a besoin : quelle est la prochaine lettre attendue ? (`expectedLetter()`), cette lettre est-elle la bonne ? (`typeLetter(letter)` renvoie `true` et avance si oui), le mot est-il terminé ? Les getters `typedPart` et `remainingPart` servent au render pour colorer différemment la partie déjà tapée.

**`Bullet`** : un projectile **à tête chercheuse** : à chaque frame, il se dirige vers la position actuelle de sa cible. `isFinal` indique que c'est la dernière lettre du mot : quand ce projectile touche, l'ennemi explose.

**`Explosion`** : un effet qui dure un temps limité (`duration`). Elle contient des particules (de simples objets `{ x, y, vx, vy }`) qu'elle déplace, et se détruit quand son âge dépasse sa durée. `progress` (de 0 à 1) permet au render de faire disparaître les particules en fondu.
*Une explosion, c'est de l'affichage, non ?* Le **dessin** des particules, oui. Mais leur position et leur durée de vie sont des données qui évoluent avec `dt` : c'est donc une entité, dessinée comme les autres par le render.

### Couche factories

**`EnemyFactory`** : `create(type, excludedLetters, destination)` demande un mot au `WordPicker`, choisit une position de départ aléatoire en haut de l'écran, une vitesse dans l'intervalle de la configuration, la destination (la position du vaisseau), puis instancie la bonne classe grâce à un **registre** : `const ENEMY_TYPES = { basic: Enemy }`. Renvoie `null` si aucun mot n'est disponible.
*Pourquoi une fabrique dès la V1, avec un seul type d'ennemi ?* Parce que la V3 est déjà prévue (rapide, scindeur, brouilleur). Avec le registre, ajouter `FastEnemy` = écrire la classe + **une ligne** dans `ENEMY_TYPES`. Le reste du jeu ne voit que `factory.create("fast", …)`.

### Couche systems

**`WordPicker`** : choisit au hasard un mot dont la première lettre n'est pas dans l'ensemble `excludedLetters` (un `Set`, l'équivalent du `HashSet` Java). C'est lui qui garantit la règle « deux ennemis ne commencent jamais par la même lettre ».

**`TargetingSystem`** : le cœur du gameplay. `handleLetter(letter, enemies, ship)` :
1. s'il n'y a pas de cible, cherche un ennemi vivant dont le mot commence par cette lettre (le plus proche du vaisseau s'il y en a plusieurs) et le verrouille ;
2. s'il y a une cible, vérifie que la lettre est celle attendue ;
3. renvoie un `TypingResult` : `{ hit, enemy, completed }`.

Il ne tire pas et ne compte pas les points : il **décide**, et la session agit. C'est de la logique pure, sans canvas ni DOM : c'est exactement ce qu'on testera avec Vitest.

**`ScoreSystem`** : compte les frappes justes (`hits`), les fautes (`misses`), les ennemis détruits (`kills`) et les points. Le getter `accuracy` calcule la précision (`hits / (hits + misses)`, en pourcentage, avec le cas 0 frappe géré).

**`SpawnSystem`** : un minuteur. Toutes les `SPAWN.INTERVAL` secondes, s'il y a moins de `SPAWN.MAX_ENEMIES` ennemis à l'écran, il demande un ennemi à la fabrique en lui passant les premières lettres déjà prises (`session.usedFirstLetters()`). En V2, il sera remplacé par un `WaveSystem` qui fera varier ces paramètres.

**`CollisionSystem`** : détecte deux situations : un projectile a atteint sa cible, un ennemi a atteint le bas de l'écran ou le vaisseau. Il **détecte et signale** (`session.destroyEnemy()`, `session.enemyEscaped()`), il ne retire pas de vie lui-même.
*Pourquoi cette séparation ?* Pour que les conséquences (vies, explosion, score, libération de la cible) soient écrites à un seul endroit. En V2, le bouclier interceptera `enemyEscaped()` sans toucher aux collisions.

### Couche render

**`Renderer`** : enveloppe le contexte 2D du canvas et offre des **primitives** simples : `clear()`, `fillCircle()`, `strokePolygon()`, `drawText()`… Les autres renderers n'appellent jamais `ctx` directement.
*Pourquoi ?* L'API du canvas est verbeuse (`beginPath`, `arc`, `fill`, `save`, `restore`…). La cacher derrière des méthodes courtes rend le reste lisible, et évite d'oublier un `restore()`.

**`WorldRenderer`** : `draw(renderer, entities, target)` dessine une liste d'entités (`session.entities`) et met en évidence la cible. Il ne connaît pas `GameSession` : on lui donne juste ce qu'il doit dessiner. Il contient une `Map` qui associe un `kind` à une méthode de dessin (`"enemy"` → `drawEnemy`). Il met en évidence l'ennemi verrouillé (couleur différente) et colore la partie déjà tapée du mot.
*Pourquoi une `Map` plutôt qu'un `switch` ?* Ajouter un type d'entité dessinée = une ligne dans la `Map`. Et si un nouvel ennemi (V3) garde `kind = "enemy"` mais a sa propre couleur ou forme dans la configuration, il n'y a même rien à toucher dans le render.

**`HudRenderer`** : le « tableau de bord » : score en haut à gauche, vies en haut à droite.

**`ScreenRenderer`** : les écrans pleins : menu, voile de pause, game over.

**`Starfield`** : un fond d'étoiles qui défilent, pour l'ambiance spatiale. Il a sa propre méthode `update(dt)` car les étoiles bougent, mais c'est un **décor** : il n'a aucun effet sur le jeu, d'où sa place dans render. Le `Game` le met à jour et le dessine derrière tous les états, pour qu'il défile aussi dans le menu.

### Couche data

**`config.js`** : toutes les constantes (taille du canvas, vitesses, couleurs, touches, points…). Voir la [section 10](#10-le-fichier-de-configuration).

**`words.js`** : un tableau de mots français, en minuscules, sans accents. Prévois-en au moins une centaine, avec des premières lettres variées (sinon le `WordPicker` sera vite à court).

**`HighScoreStorage`** : lit et écrit le meilleur score dans `localStorage`. `submit(score)` enregistre si c'est un record et renvoie `true` dans ce cas. Les appels à `localStorage` sont protégés par un `try/catch` : en navigation privée sur certains navigateurs, il peut lever une exception, et le jeu doit continuer à fonctionner sans sauvegarde.
*C'est l'équivalent de quoi en Java ?* D'un **DAO** : le reste du jeu ne sait pas où est stocké le score. Si demain tu le sauvegardes ailleurs, seule cette classe change.

### utils

**`math.js`** : des fonctions exportées une par une : `distance`, `angleBetween`, `randomBetween`, `randomInt`, `randomItem`, `pointAt` (un point à une distance et un angle donnés), `regularPolygon` (les sommets d'un hexagone) et `moveTowards` (avancer vers un point sans le dépasser, utilisé par les ennemis et les projectiles). Pas de classe : voir la [section 8](#8-les-design-patterns--utiles-ou-pas-).

---

## 6. Comment tout s'enchaîne

### Une frame

```mermaid
sequenceDiagram
    participant RAF as requestAnimationFrame
    participant L as GameLoop
    participant G as Game
    participant I as InputManager
    participant SM as StateMachine
    participant PS as PlayState
    participant S as GameSession

    RAF->>L: tick(timestamp)
    L->>L: dt = (timestamp - lastTime) / 1000, plafonné
    L->>G: onUpdate(dt)
    G->>I: consumeKeys()
    I-->>G: ["a", "s"]
    G->>SM: handleKey("a"), handleKey("s")
    G->>SM: update(dt)
    SM->>PS: update(dt)
    PS->>S: update(dt)
    Note over S: apparition, déplacements,<br/>collisions, nettoyage
    L->>G: onRender()
    G->>SM: render(renderer)
    SM->>PS: render(renderer)
    L->>RAF: requestAnimationFrame(tick)
```

### Une touche tapée

```mermaid
sequenceDiagram
    participant PS as PlayState
    participant S as GameSession
    participant T as TargetingSystem
    participant E as Enemy
    participant Sc as ScoreSystem

    PS->>S: handleLetter("p")
    S->>T: handleLetter("p", enemies, ship)
    alt aucune cible verrouillée
        T->>T: findCandidate("p") → ennemi « planete »
    end
    T->>E: typeLetter("p")
    E-->>T: true (typedCount passe à 1)
    T-->>S: { hit: true, enemy, completed: false }
    S->>Sc: registerHit()
    S->>S: fireBullet(enemy, false)
    Note over S: si completed = true, le projectile<br/>est « final » et la cible est libérée
    Note over S: si hit = false → registerMiss(), rien d'autre
```

---

## 7. De Java à JavaScript : ce qui change

| En Java | En JavaScript | Ce qu'on fera dans ce projet |
|---|---|---|
| `class`, `extends`, `super` | Existent, syntaxe très proche | Utilisés tels quels |
| Types déclarés (`int x`) | Pas de types : `x` peut contenir n'importe quoi | Commentaires **JSDoc** (`/** @param {number} dt */`) : VS Code s'en sert pour l'autocomplétion |
| Attributs déclarés en haut de la classe | Créés dans le constructeur avec `this.x = ...` (ou déclarés en haut, depuis ES2022) | Tout est initialisé dans le constructeur |
| `private` | `#champ` : vraiment privé, vérifié par le navigateur | `#` pour l'état interne (ex. `#stack`, `#pendingKeys`) |
| `protected` | **N'existe pas** | Convention : public, avec un commentaire « réservé aux classes filles » |
| Getters/setters `getX()` | Mots-clés `get` et `set` : `get accuracy() {…}` s'utilise comme un attribut : `score.accuracy` | Pour les valeurs calculées (`accuracy`, `remainingPart`) |
| `static` | Existe | Pour le registre des types d'ennemis si besoin |
| `final` | `const` pour une variable ; `Object.freeze()` pour un objet | Toute la configuration est figée |
| Surcharge (2 constructeurs) | **N'existe pas** : une seule méthode par nom, la dernière écrite gagne | Paramètres par défaut (`speed = 50`) ou un objet d'options (`{ x, y, word }`) |
| `abstract class` | **N'existe pas** | Dans le constructeur de la base : `if (new.target === Entity) throw new Error(...)`, et les méthodes « abstraites » lèvent une erreur |
| `interface` | **N'existe pas** | « Duck typing » : si un objet a une méthode `update`, on peut l'appeler. Le contrat est documenté dans la classe de base (`State`) |
| `enum` | **N'existe pas** | Objet figé : `export const ENTITY_KIND = Object.freeze({ SHIP: "ship", ENEMY: "enemy" })` |
| `ArrayList<T>` | `Array` (`push`, `filter`, `find`, `forEach`) | Listes d'entités |
| `HashMap<K, V>` | `Map` (ou un objet simple `{}`) | `Map` dans le `WorldRenderer` |
| `HashSet<T>` | `Set` | Premières lettres déjà prises |
| `package` + `import` | Modules ES : `export class X` / `import { X } from "./X.js"` | Un module par fichier. Attention : **l'extension `.js` est obligatoire** dans les imports |
| Exceptions | `try/catch/throw` identiques, mais pas de `throws` ni d'exceptions vérifiées | Autour de `localStorage` |
| Lambdas `x -> x * 2` | Fonctions fléchées `x => x * 2` | Dans `filter`, `find`… |
| `this` toujours l'objet courant | `this` dépend de **la façon dont la fonction est appelée** | Piège n° 1 avec `requestAnimationFrame` et `addEventListener` : on utilisera des fonctions fléchées pour garder le bon `this` (expliqué dans la mission concernée) |

---

## 8. Les design patterns : utiles ou pas ?

### Singleton : **non**

En Java, le Singleton garantit qu'une classe n'a qu'une seule instance (constructeur privé + `getInstance()`). En JavaScript, **un module ES est déjà unique** : il est exécuté une seule fois, même s'il est importé dans dix fichiers, et tout le monde reçoit le même objet. `config.js` est donc « naturellement singleton ».

Pour `Game` ou `InputManager`, on pourrait faire un Singleton… mais ce serait une mauvaise idée : n'importe quel fichier pourrait appeler `InputManager.getInstance()`, et on ne saurait plus qui dépend de quoi. On crée **une seule instance dans `main.js`** et on la **passe** à ceux qui en ont besoin. C'est plus simple, plus lisible, et testable (en test, on peut passer un faux clavier).

### Factory : **oui**, pour les ennemis

Justifiée parce que plusieurs types d'ennemis arrivent en V3 et que leur création demande plusieurs étapes (mot, position, vitesse). Pas justifiée pour `Bullet` ou `Explosion` : un simple `new Bullet(...)` dans la session suffit. Créer une fabrique pour chaque classe serait de la sur-ingénierie.

### Héritage depuis `Entity` : **oui, mais court**

Une seule profondeur : `Entity → Enemy`. En V3, `FastEnemy extends Enemy` ajoutera un niveau. On évite d'aller plus loin : quand l'héritage devient profond, une modification de la base casse tout en cascade.

### State (nouveau pour toi) : **oui**

C'est le pattern derrière `State` et `StateMachine` : chaque écran est un objet qui sait gérer ses propres touches et son propre affichage. Le `Game` ne fait que transmettre à l'état courant, sans jamais tester dans quel écran on est. C'est du **polymorphisme** pur, comme en Java : `this.current.update(dt)` appelle la bonne version selon l'objet.

### Classe ou simples fonctions ?

Une classe est utile quand il y a **un état à conserver** (une position, un compteur, une liste). Pour des calculs sans état comme `distance(a, b)`, de simples fonctions exportées suffisent : en Java tu aurais écrit une classe `MathUtils` avec des méthodes `static` parce que le langage t'y oblige, mais pas en JS.

---

## 9. La règle d'extensibilité, vérifiée

| Je veux ajouter… | Ce que je fais | Lignes modifiées ailleurs |
|---|---|---|
| Un type d'ennemi (V3) | `class FastEnemy extends Enemy` dans `entities/` | **1** : dans le registre `ENEMY_TYPES` de `EnemyFactory` |
| Un état (V2 : hangar) | `class HangarState extends State` dans `states/` | **1** : l'endroit qui y mène (dans `PlayState`, quand une vague est finie : `push(new HangarState(...))`) |
| Un type d'entité dessinée différemment | La classe + son `kind` | **1** : une entrée dans la `Map` du `WorldRenderer` (+ la méthode de dessin) |
| Une amélioration (V2) | Prévue pour la V2 : une classe de base `Upgrade` avec un registre, sur le modèle des ennemis. Le diagramme sera mis à jour à ce moment-là | Pas dans la V1 |
| Changer une vitesse, une couleur, un nombre de vies | Rien à coder | **1** : dans `config.js` |

---

## 10. Le fichier de configuration

Un seul fichier, découpé en objets thématiques figés. **Aucun nombre ni aucune couleur ne doit apparaître ailleurs dans le code** (sauf 0, 1 et 2 dans des calculs évidents, comme diviser par 2 pour trouver le centre).

```js
// Aperçu des sections de js/data/config.js (les valeurs s'ajustent en jouant)
export const CANVAS    = Object.freeze({ WIDTH: 800, HEIGHT: 600 });
export const LOOP      = Object.freeze({ MAX_DELTA: 0.1 });                 // secondes
export const PLAYER    = Object.freeze({ LIVES: 3 });
export const SHIP      = Object.freeze({ RADIUS: 18, BOTTOM_MARGIN: 50, TURN_SPEED: 10 });
export const ENEMY     = Object.freeze({ RADIUS: 14, SPEED_MIN: 25, SPEED_MAX: 50, SPAWN_Y: -20 }); // px/s
export const BULLET    = Object.freeze({ SPEED: 900, RADIUS: 3 });          // px/s
export const SPAWN     = Object.freeze({ FIRST_DELAY: 1, INTERVAL: 2, MAX_ENEMIES: 6, MARGIN_X: 80, ENEMY_TYPE: "basic" });
export const SCORE     = Object.freeze({ PER_LETTER: 10, PER_WORD: 50 });
export const EXPLOSION = Object.freeze({ DURATION: 0.6, PARTICLES: 16, SPEED_MIN: 60, SPEED_MAX: 180, PARTICLE_RADIUS: 2 });
export const STARFIELD = Object.freeze({ COUNT: 80, SPEED_MIN: 10, SPEED_MAX: 60, SIZE_MIN: 0.5, SIZE_MAX: 1.8 });
export const KEYS      = Object.freeze({ START: "Enter", PAUSE: "Escape", BACK: "Escape", QUIT: "q" });
export const STORAGE   = Object.freeze({ HIGH_SCORE_KEY: "ztype-spatial.highscore" });
export const COLORS    = Object.freeze({ /* fond, vaisseau, ennemi, cible, texte tapé… */ });
export const FONTS     = Object.freeze({ /* mots, HUD, titres, texte */ });
export const LAYOUT    = Object.freeze({ /* marges, interlignes, position des mots… */ });
export const SHAPES    = Object.freeze({ SHIP_WING_ANGLE: 2.5, ENEMY_SIDES: 6 });
export const ENTITY_KIND = Object.freeze({
  SHIP: "ship", ENEMY: "enemy", BULLET: "bullet", EXPLOSION: "explosion",
});
```

> 💡 La pause est sur **Échap** et pas sur « P » : « p » est une lettre que tu dois pouvoir taper dans un mot ! Pour la même raison, « Q » (quitter) ne fonctionne que dans l'écran de pause.

---

## 11. Règles du jeu : précisions et cas limites

En concevant, on tombe sur des cas que les règles ne disent pas. Voici les décisions prises (tu peux en discuter avant qu'on commence le TP) :

1. **« Le plus proche s'il y en a plusieurs » ne peut pas arriver en V1**, puisque deux ennemis ne commencent jamais par la même lettre. On écrit quand même ce choix dans `TargetingSystem` : le scindeur de la V3 créera des ennemis aux mots similaires, et le code sera déjà prêt. « Plus proche » = la plus petite distance au vaisseau.
2. **Mot terminé, projectile en vol** : dès que la dernière lettre est tapée, la cible est libérée (tu peux en verrouiller une autre tout de suite). L'ennemi reste à l'écran jusqu'à l'impact du dernier projectile, mais il ne peut plus être ciblé, et sa première lettre reste « prise » tant qu'il est présent.
3. **Une faute** compte dans la précision dans les deux cas : mauvaise lettre pour la cible verrouillée, ou lettre qui ne correspond à aucun ennemi quand rien n'est verrouillé.
4. **Ennemi verrouillé qui atteint le bas** : tu perds une vie et la cible est libérée.
5. **Touches prises en compte** : seulement `a` à `z` (une majuscule tapée par erreur avec Verr. Maj est convertie en minuscule). Les autres touches (chiffres, flèches…) sont ignorées et **ne comptent pas** comme des fautes.
6. **Plus aucun mot disponible** (toutes les premières lettres prises) : l'apparition est simplement reportée au prochain tour du minuteur.
7. **Points** : `SCORE.PER_LETTER` par lettre juste, plus `SCORE.PER_WORD` quand un ennemi explose. Les combos et multiplicateurs, c'est pour la V3 😉

---

### Et ensuite ?

La conception est validée : place au TP. Les missions sont dans [`tp-enonce.md`](tp-enonce.md), et leurs corrections dans [`tp-correction.md`](tp-correction.md).
