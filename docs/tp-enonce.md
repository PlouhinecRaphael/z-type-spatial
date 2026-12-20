# TP ZType Spatial : énoncé (V1)

> Ce TP te fait construire, mission après mission, la V1 du jeu décrite dans [`conception.md`](conception.md). Garde ce document de conception ouvert à côté : c'est ton plan.
> La correction de chaque mission est dans [`tp-correction.md`](tp-correction.md). Ne l'ouvre qu'après avoir essayé !

---

## Sommaire

- [Avant de commencer](#avant-de-commencer)
- [Carte des missions](#carte-des-missions)
- [Mission 1 : le projet et le premier dessin](#mission-1--le-projet-et-le-premier-dessin)
- [Mission 2 : la boucle de jeu](#mission-2--la-boucle-de-jeu)
- [Mission 3 : la classe Entity et le vaisseau](#mission-3--la-classe-entity-et-le-vaisseau)
- [Mission 4 : les ennemis et leurs mots](#mission-4--les-ennemis-et-leurs-mots)
- [Mission 5 : le clavier et les états du jeu](#mission-5--le-clavier-et-les-états-du-jeu)
- [Mission 6 : la partie et l'apparition des ennemis](#mission-6--la-partie-et-lapparition-des-ennemis)
- [Mission 7 : verrouiller une cible](#mission-7--verrouiller-une-cible)
- [Mission 8 : le tir lettre par lettre](#mission-8--le-tir-lettre-par-lettre)
- [Mission 9 : les explosions et le HUD](#mission-9--les-explosions-et-le-hud)
- [Mission 10 : les vies et le game over](#mission-10--les-vies-et-le-game-over)
- [Mission 11 : la pause](#mission-11--la-pause)
- [Mission 12 : le meilleur score](#mission-12--le-meilleur-score)
- [Mission 13 : le fond étoilé, la relecture et la publication](#mission-13--le-fond-étoilé-la-relecture-et-la-publication)

---

## Avant de commencer

### Comment utiliser ce TP

Chaque mission dure entre 30 minutes et 1 heure, et suit toujours le même plan :

1. **Objectif** et **ce que tu vas apprendre**.
2. **Notions nouvelles** : expliquées simplement, avec le lien vers Java quand il existe. Les petits exemples de code servent à montrer une syntaxe : ce ne sont **pas** des morceaux de la solution.
3. **Consignes** : les fichiers, classes et méthodes à créer. Les noms sont imposés, pour que ton code corresponde au diagramme UML et à la correction.
4. **Indices** : cachés et progressifs. Cherche au moins 10 minutes avant d'ouvrir le premier. Ouvre-les dans l'ordre.
5. **Vérifie que ça marche** : une liste de choses à tester. Ne passe pas à la mission suivante tant que tout n'est pas coché.
6. **Commit et push** : le message de commit à utiliser, puis `git push`. Ton jeu est en ligne sur GitHub Pages dès la mission 1, et chaque push met ta page à jour : tu peux montrer ta progression à tout moment.

Ton temps varie selon les semaines ? Pas de problème : une mission = une séance. Le commit de fin de mission te permet de reprendre exactement où tu en étais.

> 💬 Bloqué, ou envie que je relise ton code ? Envoie-le-moi : je te corrige en t'expliquant tes erreurs.

### Installer ton environnement

1. **VS Code**, avec ces extensions :
   - **Live Server** (Ritwick Dey) : indispensable, voir l'encadré ci-dessous ;
   - **Markdown Preview Mermaid Support** : pour voir les diagrammes UML de la conception ;
   - facultatif : **ESLint** et **Prettier**, qui signalent les erreurs et mettent en forme le code.
2. **Git**, que tu connais déjà, et un **compte GitHub** (gratuit) pour mettre ton jeu en ligne.
3. **Chrome ou Firefox** avec les outils de développement (F12). Tu vas beaucoup utiliser l'onglet **Console**.
4. **Node.js**, version LTS (22.12 ou plus), depuis nodejs.org : il sert à lancer les tests unitaires à partir de la mission 4.

> ⚠️ **Pourquoi Live Server ?** Ton jeu utilise des modules ES (`import` / `export`). Pour des raisons de sécurité, le navigateur refuse de charger des modules quand tu ouvres `index.html` en double-cliquant dessus (adresse en `file://`). Live Server lance un petit serveur local (adresse en `http://127.0.0.1:5500`) et recharge la page à chaque sauvegarde. Clic droit sur `index.html` → **Open with Live Server**.

### Les règles du code (rappel)

- Noms de classes, méthodes et variables **en anglais**, commentaires **en français**.
- **Un fichier par classe**, rangé dans sa couche (voir la section 3 de la conception).
- **Aucune valeur magique** : tout nombre, couleur ou touche va dans `js/data/config.js`. Les seules exceptions : 0, 1, 2 dans des calculs évidents (diviser par 2 pour trouver le centre).
- **La logique ne dessine pas, le dessin ne décide pas.**
- Des fonctions **courtes** : si une méthode dépasse 20 lignes, demande-toi si elle ne fait pas deux choses.
- Documente les paramètres avec **JSDoc** (`/** @param {number} dt temps écoulé en secondes */`) : JavaScript n'a pas de types, mais VS Code lit ces commentaires et t'aide à l'autocomplétion.

---

## Carte des missions

| # | Mission | Durée | Ce qui apparaît à l'écran |
|---|---|---|---|
| 1 | Le projet et le premier dessin | 1 h | Un triangle, un point et un titre, déjà en ligne |
| 2 | La boucle de jeu | 45 min | Une balle qui tombe, un compteur d'images par seconde |
| 3 | La classe Entity et le vaisseau | 1 h | Le vaisseau qui pivote |
| 4 | Les ennemis et leurs mots | 1 h 15 | Trois ennemis qui descendent avec leur mot, et tes premiers tests verts |
| 5 | Le clavier et les états du jeu | 1 h | Un menu, Entrée lance le jeu |
| 6 | La partie et l'apparition des ennemis | 1 h 15 | Des ennemis qui apparaissent régulièrement (+ tests du choix des mots) |
| 7 | Verrouiller une cible | 1 h 15 | La cible s'allume, les lettres tapées changent de couleur (+ tests du ciblage) |
| 8 | Le tir lettre par lettre | 45 min | Le vaisseau tire à chaque lettre |
| 9 | Les explosions et le HUD | 1 h | Explosions, score et vies affichés (+ tests du score) |
| 10 | Les vies et le game over | 1 h | Perte de vies, écran de fin |
| 11 | La pause | 30 min | Échap met le jeu en pause |
| 12 | Le meilleur score | 45 min | Record sauvegardé entre deux sessions |
| 13 | Le fond étoilé, la relecture et la publication | 1 h | Étoiles qui défilent, V1 publiée avec son README |

Les tests unitaires font partie du TP : dès qu'une classe de **logique pure** apparaît (sans canvas ni DOM), tu écris ses tests dans la même mission, comme tu le ferais avec JUnit. Ils arrivent aux missions 4 (`Enemy`), 6 (`WordPicker`), 7 (`TargetingSystem`) et 9 (`ScoreSystem`).

À partir de la mission 5, le jeu se lance toujours de la même façon. Avant, `main.js` est un **fichier de test temporaire** que tu réécris à chaque mission : c'est normal.

---

## Mission 1 : le projet et le premier dessin

⏱️ 1 heure

### Objectif

Créer le projet, afficher un canvas et y dessiner tes premières formes à travers une classe `Renderer`, puis mettre ta page en ligne sur GitHub Pages.

### Ce que tu vas apprendre

- Charger du JavaScript sous forme de **modules ES** (`import` / `export`).
- Dessiner sur un **canvas** : formes, couleurs, texte.
- Écrire ta première **classe JavaScript**, avec des champs privés et des getters.
- Remplacer la **surcharge** Java par des paramètres par défaut et un objet d'options.
- Publier un site statique sur **GitHub Pages**, mis à jour à chaque `git push`.

### Notions nouvelles

#### Les modules ES

C'est l'équivalent des `package` et `import` de Java. Chaque fichier est un module : ce qu'il ne `export` pas reste invisible pour les autres.

```js
// fichier geometry.js
export const PI_2 = Math.PI * 2;
export class Circle { /* ... */ }

// fichier main.js
import { Circle, PI_2 } from "./geometry.js"; // ⚠️ le ./ et le .js sont OBLIGATOIRES
```

Pour que le navigateur accepte les `import`, la balise doit être `<script type="module" src="...">`. Un module est automatiquement en **mode strict** : certaines erreurs silencieuses deviennent de vraies erreurs (tant mieux).

#### Le canvas

Un `<canvas>` est une zone de dessin, comme une feuille de papier. On dessine dessus avec un **contexte 2D** :

```js
const ctx = canvas.getContext("2d");
```

- **Le repère** : l'origine (0, 0) est en **haut à gauche**. `x` augmente vers la droite, et `y` augmente **vers le bas** (attention, c'est l'inverse des maths du lycée).
- **Taille interne et taille à l'écran** : `canvas.width` et `canvas.height` (en JS) fixent le nombre de pixels de la feuille. Le CSS ne fait que l'agrandir ou la réduire à l'écran. Si tu ne règles que le CSS, ton dessin sera flou.
- **Les formes** se dessinent en trois temps : on commence un chemin (`beginPath()`), on le décrit (`moveTo`, `lineTo`, `arc`...), puis on le remplit (`fill()`) ou on trace son contour (`stroke()`). La couleur se règle avant, avec `fillStyle` ou `strokeStyle`.
- **Les angles** sont en **radians** : un tour complet vaut `2 * Math.PI`.
- **Le texte** : `font` (syntaxe CSS, par exemple `"20px monospace"`), `textAlign` (`"left"`, `"center"`, `"right"`), `textBaseline` (`"top"`, `"middle"`...) puis `fillText(texte, x, y)`.

La documentation de référence est sur MDN : cherche « MDN CanvasRenderingContext2D ».

#### Les classes en JavaScript

La syntaxe ressemble beaucoup à Java, avec quelques différences :

```js
export class Player {
  #lives; // champ PRIVÉ : le # fait partie du nom (équivalent de private)

  constructor(name, lives) { // un seul constructeur, toujours nommé constructor
    this.name = name;        // champ public : créé en l'affectant. this est OBLIGATOIRE
    this.#lives = lives;
  }

  get lives() {              // getter : s'utilise SANS parenthèses → player.lives
    return this.#lives;
  }

  isAlive() {                // pas de type de retour, pas de mot-clé public
    return this.#lives > 0;
  }
}
```

- Pas de types : ni pour les champs, ni pour les paramètres, ni pour le retour.
- `this.` est obligatoire pour accéder à un champ, même à l'intérieur de la classe.
- Un `#champ` est vraiment privé : y accéder depuis l'extérieur provoque une erreur.

#### Pas de surcharge en JavaScript

En Java, tu peux écrire deux méthodes `drawText` avec des paramètres différents. En JavaScript, la deuxième **écrase** la première. Deux solutions :

```js
// 1. Les paramètres par défaut
function greet(name, greeting = "Bonjour") { /* ... */ }
greet("Raphaël");           // greeting vaut "Bonjour"

// 2. Un objet d'options, « déstructuré » directement dans les paramètres
function createButton(label, { color, size = 12, bold = false }) { /* ... */ }
createButton("OK", { color: "red", bold: true }); // size vaut 12
```

La deuxième forme est très pratique quand il y a beaucoup de paramètres facultatifs : l'appel se lit tout seul, et l'ordre n'a pas d'importance.

#### Des constantes figées

`const` empêche de **réaffecter** une variable, mais pas de modifier l'objet qu'elle contient. `Object.freeze(objet)` rend l'objet lui-même non modifiable : c'est le plus proche du `static final` de Java.

#### GitHub Pages

GitHub héberge gratuitement les sites **statiques** : des fichiers HTML, CSS et JS servis tels quels, sans serveur ni base de données. C'est exactement le cas de ton jeu. Une fois Pages activé, chaque `git push` sur la branche `main` met ton site à jour en une ou deux minutes. Ton jeu est donc en ligne dès aujourd'hui, et il grandit sous tes yeux mission après mission.

Deux pièges à connaître :

- **La casse compte en ligne.** Le serveur de GitHub fait la différence entre majuscules et minuscules : `import { Enemy } from "./enemy.js"` ne trouve pas `Enemy.js`. Windows ne fait pas cette différence, donc l'erreur n'apparaît qu'en ligne.
- **Jekyll.** Par défaut, GitHub fait passer tes fichiers dans Jekyll, un générateur de sites qui transforme les fichiers Markdown. Les `{{` des commentaires JSDoc présents dans les docs du TP peuvent le faire échouer, et ta page ne se met plus à jour. Un fichier vide nommé `.nojekyll` à la racine lui dit de servir tes fichiers sans y toucher.

### Consignes

1. Crée le dossier `ztype-spatial`, ouvre-le dans VS Code, fais un `git init` et crée l'arborescence de la section 3 de la conception (les dossiers suffisent pour l'instant). Range les trois fichiers Markdown dans `docs/`.
2. **`index.html`** : une page en français contenant un seul `<canvas id="game">` et un `<script type="module" src="js/main.js">`. Pense à lier `css/style.css`.
3. **`css/style.css`** : fond noir, marges à zéro, canvas centré horizontalement et verticalement (flexbox), et qui se réduit sans se déformer si la fenêtre est petite (`max-width`, `max-height`, `aspect-ratio`).
4. **`js/data/config.js`** : exporte quatre objets figés :
   - `CANVAS` : `WIDTH` (800) et `HEIGHT` (600) ;
   - `COLORS` : toutes les couleurs du jeu (fond, vaisseau, ennemi, ennemi ciblé, mot, partie tapée, fond du mot, projectile, explosion, étoile, titre, texte, texte grisé, voile de pause, record). Choisis tes couleurs, ou reprends celles de la correction ;
   - `FONTS` : `WORD`, `HUD`, `TITLE`, `TEXT` (en `monospace`) ;
   - `LAYOUT` : `LINE_WIDTH` (épaisseur des contours), `HUD_MARGIN`, `LINE_HEIGHT`, `WORD_OFFSET_Y`, `WORD_PADDING`, `WORD_HEIGHT`. Ils serviront plus tard ; mets des valeurs raisonnables (2, 20, 40, 28, 4, 20).
5. **`js/render/Renderer.js`** : la classe `Renderer`.
   - `constructor(canvas)` : règle la taille interne du canvas à partir de `CANVAS`, et garde le contexte 2D dans un champ privé `#ctx`.
   - Getters `width` et `height`.
   - `clear(color)` : remplit tout l'écran.
   - `fillRect(x, y, width, height, color)`.
   - `fillCircle(x, y, radius, color)`.
   - `strokePolygon(points, color, lineWidth = LAYOUT.LINE_WIDTH)` : `points` est un tableau d'objets `{ x, y }`. Le polygone est fermé.
   - `drawText(text, x, y, { font, color, align = "left", baseline = "middle" })`.
   - `measureText(text, font)` : renvoie la largeur en pixels du texte (servira en mission 4).
   - `withAlpha(alpha, drawFunction)` : exécute `drawFunction` avec une transparence `alpha` (de 0 à 1), sans que cette transparence ne touche les dessins suivants (servira en mission 9).
6. **`js/main.js`** (test temporaire) : crée un `Renderer` et dessine le fond, un triangle en bas au centre (le futur vaisseau), un petit cercle et le titre « ZTYPE SPATIAL » centré. Calcule les positions à partir de `renderer.width` et `renderer.height`.
7. **Mise en ligne** sur GitHub Pages, une fois que tout marche avec Live Server :
   1. crée un fichier vide `.nojekyll` à la racine du projet ;
   2. sur GitHub, crée un dépôt **public** (Pages est gratuit pour les dépôts publics), **sans** README ni `.gitignore` : ton dépôt local a déjà son historique ;
   3. fais ton commit, puis relie ton dépôt local à GitHub et pousse (les commandes sont dans la partie Commit plus bas) ;
   4. sur GitHub : **Settings** → **Pages** → **Source : Deploy from a branch** → branche `main`, dossier `/ (root)` → **Save** ;
   5. après une ou deux minutes, ta page est en ligne à l'adresse `https://<ton-pseudo>.github.io/<nom-du-depot>/`. Mets-la dans tes favoris.

### Indices

<details>
<summary>Indice 1 : par où commencer ?</summary>

Commence par `index.html` et un `main.js` qui ne fait qu'un `console.log("ça marche")`. Lance Live Server et vérifie que le message apparaît dans la console. Ensuite seulement, écris `config.js`, puis le `Renderer` méthode par méthode, en testant chacune dans `main.js`.

</details>

<details>
<summary>Indice 2 : le cercle et le polygone</summary>

- Cercle : `beginPath()`, puis `arc(x, y, rayon, angleDeDébut, angleDeFin)` avec un angle de fin de `Math.PI * 2`, puis `fill()`.
- Polygone : `beginPath()`, `moveTo` sur le premier point, `lineTo` sur chacun des suivants (`points.slice(1)` donne le tableau sans le premier élément), `closePath()` pour revenir au départ, puis `stroke()`.
- Pense à régler `fillStyle`, `strokeStyle` et `lineWidth` **avant** `fill()` ou `stroke()`.

</details>

<details>
<summary>Indice 3 : withAlpha et measureText</summary>

- `ctx.save()` mémorise tous les réglages du contexte, `ctx.restore()` les remet tels qu'ils étaient. Entre les deux, règle `ctx.globalAlpha = alpha` et appelle `drawFunction()`.
- `ctx.measureText(texte)` renvoie un objet qui a une propriété `width`. Attention : la mesure dépend de la police, donc règle `ctx.font` juste avant.
- Pour le triangle de `main.js`, les trois sommets peuvent être : (centreX, bas − 3 × taille), (centreX − taille, bas − taille), (centreX + taille, bas − taille).

</details>

<details>
<summary>Indice 4 : ma page GitHub est vide ou affiche une erreur 404</summary>

- Attends deux minutes, puis recharge avec Ctrl + F5. L'onglet **Actions** du dépôt montre où en est la publication : une coche verte veut dire que c'est en ligne.
- `index.html` doit être à la **racine** du dépôt, pas dans un sous-dossier.
- Une page noire avec une erreur 404 sur un fichier `.js` dans la console ? Vérifie la casse des noms de fichiers dans tes `import`.
- La publication échoue (croix rouge dans **Actions**) ? Vérifie que le fichier `.nojekyll` est bien à la racine, et qu'il a été poussé.

</details>

### Vérifie que ça marche

- [ ] La page affiche un rectangle sombre centré, avec un triangle, un cercle et le titre.
- [ ] Quand tu réduis la fenêtre, le canvas rétrécit sans se déformer ni devenir flou.
- [ ] La console (F12) n'affiche aucune erreur.
- [ ] Expérience : retire le `.js` d'un `import` et regarde l'erreur dans la console. Remets-le.
- [ ] Expérience : dans la console, essaie de modifier `CANVAS.WIDTH`. Que se passe-t-il ? (Pour ça, il faut l'importer : tape `const { CANVAS } = await import("./js/data/config.js")`.)
- [ ] Ton dessin s'affiche aussi à ton adresse GitHub Pages, sans erreur dans la console.

### Commit

```bash
git add .
git commit -m "feat: canvas et Renderer avec les primitives de dessin"
# Première fois seulement : relier ton dépôt local à GitHub
git remote add origin https://github.com/<ton-pseudo>/<nom-du-depot>.git
git branch -M main
git push -u origin main
```

À partir de maintenant, un simple `git push` en fin de mission suffit (le `-u` a mémorisé la destination).

---

## Mission 2 : la boucle de jeu

⏱️ 45 minutes

### Objectif

Créer la `GameLoop` : une boucle qui tourne à chaque image et fournit le **delta time**. Elle fera tourner tout le jeu.

### Ce que tu vas apprendre

- Utiliser `requestAnimationFrame`.
- Calculer et plafonner le **delta time** (relis la section 1 de la conception).
- Passer des **fonctions en paramètre** (callbacks).
- Éviter le piège n° 1 de JavaScript : la perte de `this`.

### Notions nouvelles

#### requestAnimationFrame

`requestAnimationFrame(maFonction)` demande au navigateur d'appeler `maFonction` **une fois**, juste avant d'afficher la prochaine image (en général 60 fois par seconde, parfois 120 ou 144 selon l'écran). Pour une boucle, la fonction se redemande elle-même à la fin :

```js
function tick(timestamp) {
  // ... travail de l'image ...
  requestAnimationFrame(tick); // « rappelle-moi à la prochaine image »
}
requestAnimationFrame(tick);
```

Le navigateur passe à `tick` un `timestamp` : l'heure actuelle en **millisecondes**. La différence avec le `timestamp` précédent donne le temps écoulé. `performance.now()` donne la même horloge, pour initialiser la première valeur.

Avantage par rapport à `setInterval` : quand l'onglet est caché, le navigateur met la boucle en pause et économise la batterie.

#### Le delta time, en pratique

- Convertis le temps écoulé en **secondes** (divise par 1000) : toutes les vitesses du jeu seront en pixels **par seconde**.
- **Plafonne-le** : si l'onglet a été caché 30 secondes, `dt` vaudrait 30 au retour et tout se téléporterait. Avec `Math.min(dt, LOOP.MAX_DELTA)`, la pire image ne compte que pour 0,1 s.
- Ne le laisse jamais devenir négatif (`Math.max(0, ...)`) : le tout premier `timestamp` peut être légèrement antérieur à `performance.now()`.

#### Les fonctions sont des valeurs

En Java, pour passer « du code » à une méthode, tu utilises une interface fonctionnelle (`Runnable`, `Consumer<Double>`) et une lambda. En JavaScript, une fonction est une valeur comme une autre : on peut la ranger dans une variable, un champ, ou la passer en paramètre.

```js
class Timer {
  #onFinish;
  constructor(onFinish) { this.#onFinish = onFinish; } // on reçoit une fonction
  finish() { this.#onFinish(); }                       // on l'appelle
}
new Timer(() => console.log("Terminé !"));
```

#### Le piège du `this`

En Java, `this` désigne toujours l'objet courant. En JavaScript, dans une méthode classique, `this` dépend de **la façon dont la fonction est appelée**. Quand c'est le navigateur qui appelle ta méthode (via `requestAnimationFrame` ou `addEventListener`), `this` vaut `undefined`, et `this.#running` plante.

La solution : une **fonction fléchée**. Elle n'a pas son propre `this` : elle garde celui de l'endroit où elle a été écrite. On peut la ranger dans un champ (même privé) :

```js
class Clock {
  #seconds = 0;
  #tick = () => {          // fonction fléchée dans un champ privé
    this.#seconds++;       // this reste bien l'objet Clock
  };
  start() { setInterval(this.#tick, 1000); }
}
```

### Consignes

1. Dans `config.js`, ajoute `LOOP` avec `MAX_DELTA: 0.1`.
2. **`js/core/GameLoop.js`** : la classe `GameLoop`.
   - `constructor(onUpdate, onRender)` : deux fonctions. `onUpdate` recevra `dt` en secondes.
   - Champs privés : `#onUpdate`, `#onRender`, `#lastTime`, `#running`.
   - `start()` : ne fait rien si la boucle tourne déjà. Sinon, mémorise l'heure et demande la première image.
   - `stop()` : arrête la boucle à la prochaine image.
   - `#tick` : une fonction fléchée dans un champ privé. Elle calcule `dt`, appelle `onUpdate(dt)` puis `onRender()`, et redemande une image.
   - La constante `1000` (millisecondes par seconde) n'est pas une donnée de jeu : une constante locale nommée `MS_PER_SECOND` en haut du fichier suffit.
3. **`js/main.js`** (test temporaire) : une balle tombe à `TEST_SPEED` = 100 pixels par seconde et revient en haut quand elle sort de l'écran. Affiche en haut à gauche le nombre d'images par seconde (`1 / dt`, arrondi).

### Indices

<details>
<summary>Indice 1 : la structure du test</summary>

Dans `main.js`, il te faut un objet `ball = { x, y }`, une fonction `update(dt)` qui modifie `ball.y`, une fonction `render()` qui efface et redessine, puis `new GameLoop(update, render).start()`. Pour afficher les FPS, garde la dernière valeur de `dt` dans une variable.

</details>

<details>
<summary>Indice 2 : le calcul de dt</summary>

Dans `#tick(timestamp)` : `(timestamp - this.#lastTime) / MS_PER_SECOND` donne le temps écoulé en secondes. Encadre-le avec `Math.max(0, ...)` puis `Math.min(..., LOOP.MAX_DELTA)`. N'oublie pas de mettre à jour `this.#lastTime = timestamp` **avant** la prochaine image.

</details>

<details>
<summary>Indice 3 : « this is undefined » ?</summary>

Si la console affiche « Cannot read private member from an object whose class did not declare it » ou « this is undefined », c'est que `#tick` est une méthode classique (`#tick(timestamp) { ... }`). Transforme-la en champ : `#tick = (timestamp) => { ... };` (avec un point-virgule à la fin, car c'est une affectation). Et passe-la sans parenthèses : `requestAnimationFrame(this.#tick)`.

</details>

### Vérifie que ça marche

- [ ] La balle met environ **6 secondes** à traverser l'écran (600 pixels à 100 px/s). Chronomètre !
- [ ] Le compteur affiche à peu près la fréquence de ton écran (60, 120, 144...).
- [ ] Ralentis artificiellement le navigateur : F12 → onglet **Performance** → roue dentée → **CPU : 6x slowdown**. Les FPS baissent, mais la balle met **toujours 6 secondes**. C'est tout l'intérêt du delta time.
- [ ] Change d'onglet pendant 10 secondes puis reviens : la balle ne s'est pas téléportée.
- [ ] Après le `git push`, ta page GitHub Pages montre la balle qui tombe.

### Commit

```bash
git add .
git commit -m "feat: boucle de jeu avec requestAnimationFrame et delta time"
git push  # ta page en ligne se met à jour
```

---

## Mission 3 : la classe Entity et le vaisseau

⏱️ 1 heure

### Objectif

Créer la classe de base `Entity`, le vaisseau `Ship` et le `WorldRenderer` qui le dessine. Le vaisseau pivote vers un point.

### Ce que tu vas apprendre

- L'héritage en JavaScript (`extends`, `super`) et comment simuler une **classe abstraite**.
- Simuler un **enum**.
- Écrire un module de **fonctions** plutôt qu'une classe utilitaire.
- Utiliser une `Map` pour éviter les `switch`.
- Séparer concrètement la logique (le vaisseau) et l'affichage (son dessin).

### Notions nouvelles

#### Héritage

Comme en Java : `class Dog extends Animal`, et `super(...)` appelle le constructeur parent. Il doit être appelé **avant** tout usage de `this` dans le constructeur.

#### Pas de mot-clé `abstract`

JavaScript ne connaît ni `abstract` ni `interface`. On simule :

- **une classe non instanciable** grâce à `new.target`, qui contient la classe réellement utilisée avec `new` :

  ```js
  class Shape {
    constructor() {
      if (new.target === Shape) {
        throw new TypeError("Shape est abstraite");
      }
    }
  }
  new Shape();        // ❌ erreur
  class Square extends Shape {}
  new Square();       // ✅ new.target vaut Square
  ```

- **une méthode abstraite** : la méthode de la classe de base lève une erreur. Si une classe fille oublie de la redéfinir, l'erreur apparaît au premier appel, avec un message clair. `this.constructor.name` donne le nom de la classe réelle, pratique pour le message.

Il n'y a pas de `@Override` non plus : redéfinir une méthode, c'est simplement écrire une méthode du même nom dans la classe fille.

#### Les « enums »

Pas d'`enum` en JavaScript. On utilise un objet figé dont les valeurs sont des chaînes :

```js
export const DIRECTION = Object.freeze({ UP: "up", DOWN: "down" });
if (move === DIRECTION.UP) { /* ... */ } // jamais "up" écrit en dur
```

#### Un module de fonctions

En Java, `Math.max()` est une méthode `static` d'une classe, parce que tout doit être dans une classe. En JavaScript, si des fonctions n'ont **aucun état** à garder, un module qui exporte des fonctions suffit. Pas besoin de classe.

#### Un peu de trigonométrie (promis, c'est tout)

- `Math.atan2(dy, dx)` donne l'**angle** de la direction qui va d'un point à un autre (avec `dy = arrivée.y − départ.y`, et `dx` pareil).
- Inversement, le point situé à une distance `r` dans la direction `angle` est : `x + Math.cos(angle) * r`, `y + Math.sin(angle) * r`.
- Comme `y` va vers le bas, « vers le haut » correspond à l'angle `-Math.PI / 2`.

#### La Map

`Map` est l'équivalent de `HashMap`. Elle peut contenir des fonctions comme valeurs :

```js
const sounds = new Map([
  ["dog", () => "Ouaf"],
  ["cat", () => "Miaou"],
]);
sounds.get("cat")(); // "Miaou"
```

C'est une alternative au `switch` : pour ajouter un cas, on ajoute une ligne, sans toucher au code qui fait le `get`.

### Consignes

1. Dans `config.js`, ajoute :
   - `SHIP` : `RADIUS` (18), `BOTTOM_MARGIN` (50, distance entre le vaisseau et le bas), `TURN_SPEED` (10) ;
   - `SHAPES` : `SHIP_WING_ANGLE` (2.5 radians, l'angle entre le nez et chaque aile), `ENEMY_SIDES` (6) ;
   - `ENTITY_KIND` : `SHIP`, `ENEMY`, `BULLET`, `EXPLOSION`, avec des chaînes en minuscules comme valeurs.
2. **`js/utils/math.js`** : exporte ces fonctions (un « point » est n'importe quel objet qui a `x` et `y`). Certaines ne serviront que plus tard, mais elles vont ensemble :
   - `distance(a, b)` (cherche `Math.hypot`) ;
   - `angleBetween(from, to)` ;
   - `randomBetween(min, max)` : décimal, min inclus, max exclu ;
   - `randomInt(min, max)` : entier, les deux inclus ;
   - `randomItem(array)` ;
   - `pointAt(center, angle, radius)` : renvoie un nouveau point `{ x, y }` ;
   - `regularPolygon(center, radius, sides)` : renvoie le tableau des sommets ;
   - `moveTowards(from, to, maxStep)` : renvoie la nouvelle position d'un objet qui avance de `maxStep` pixels vers `to`, **sans la dépasser**. Elle ne modifie pas `from`.
3. **`js/entities/Entity.js`** : la classe « abstraite » `Entity`.
   - `constructor(x, y, radius)` : refuse d'être instanciée directement. Initialise `x`, `y`, `radius` et `alive = true`.
   - Getter `kind` : « abstrait ».
   - `update(dt)` : « abstraite ».
   - `destroy()` : passe `alive` à `false`.
4. **`js/entities/Ship.js`** : `Ship extends Entity`.
   - `constructor(x, y)` : rayon `SHIP.RADIUS`, `angle` et `targetAngle` qui pointent vers le haut.
   - `kind` renvoie `ENTITY_KIND.SHIP`.
   - `aimAt(target)` : met à jour `targetAngle` vers la cible.
   - `update(dt)` : fait tourner `angle` **progressivement** vers `targetAngle`. À chaque image, il comble une fraction de l'écart égale à `TURN_SPEED * dt`, jamais plus de 100 %.
5. **`js/render/WorldRenderer.js`** : la classe `WorldRenderer`.
   - Champ privé `#drawers` : une `Map` qui associe `ENTITY_KIND.SHIP` à une fonction de dessin.
   - `draw(renderer, entities, target)` : pour chaque entité, trouve la bonne fonction dans la `Map` et l'appelle. Si aucune ne correspond, lève une erreur explicite. `target` servira en mission 4 (l'ennemi verrouillé) : pour l'instant, transmets-le simplement.
   - `#drawShip(renderer, ship)` : un triangle (nez + deux ailes) orienté selon `ship.angle`.
6. **`js/main.js`** (test temporaire) : le vaisseau est en bas au centre. À chaque image, il vise un point qui se balance de gauche à droite en haut de l'écran (`Math.sin(temps) * 300` autour du centre). Ajoute aussi un `try/catch` qui vérifie que `new Entity(0, 0, 0)` lève bien une erreur.

### Indices

<details>
<summary>Indice 1 : l'ordre de travail</summary>

Écris `math.js` d'abord et teste chaque fonction dans la console (`const m = await import("./js/utils/math.js")`, puis `m.distance({x:0,y:0}, {x:3,y:4})` doit donner 5). Puis `Entity`, puis `Ship`, puis le `WorldRenderer`. Le `main.js` en dernier.

</details>

<details>
<summary>Indice 2 : regularPolygon et moveTowards</summary>

- `regularPolygon` : un tour complet (2π) divisé par le nombre de côtés donne l'angle entre deux sommets. Une boucle `for` de 0 à `sides` avec `pointAt(center, i * step, radius)` fait le reste.
- `moveTowards` : calcule la distance restante. Si elle est inférieure ou égale à `maxStep`, renvoie directement la destination. Sinon, la direction « de longueur 1 » est `(to.x − from.x) / dist` (et pareil pour y) : multiplie-la par `maxStep` et ajoute-la à `from`.

</details>

<details>
<summary>Indice 3 : le triangle et la Map</summary>

- Le nez est `pointAt(ship, ship.angle, ship.radius)`. Les ailes sont aux angles `ship.angle + SHAPES.SHIP_WING_ANGLE` et `ship.angle - SHAPES.SHIP_WING_ANGLE`, à la même distance.
- La Map se déclare directement comme champ : `#drawers = new Map([[ENTITY_KIND.SHIP, (renderer, ship) => this.#drawShip(renderer, ship)]]);`. La fonction fléchée est indispensable pour garder `this`.
- Rotation : `const ratio = Math.min(1, SHIP.TURN_SPEED * dt); this.angle += (this.targetAngle - this.angle) * ratio;`

</details>

### Vérifie que ça marche

- [ ] Le vaisseau (un triangle) pointe vers le haut et pivote doucement de gauche à droite.
- [ ] La console affiche que `Entity` est bien abstraite.
- [ ] Expérience : commente le getter `kind` dans `Ship`. Quelle erreur obtiens-tu ? Est-elle claire ? Remets-le.
- [ ] Le fichier `Ship.js` ne contient **aucun** appel au `Renderer` : le vaisseau ne sait pas se dessiner.

### Commit

```bash
git add .
git commit -m "feat: classe Entity, vaisseau et WorldRenderer"
git push
```

---

## Mission 4 : les ennemis et leurs mots

⏱️ 1 heure 15

### Objectif

Créer la classe `Enemy` : un mot, une progression de frappe, un déplacement vers le vaisseau. Le `WorldRenderer` apprend à le dessiner avec son mot, la partie déjà tapée étant colorée.

### Ce que tu vas apprendre

- Écrire un constructeur qui reçoit un **objet d'options**.
- Utiliser des **getters** pour les valeurs calculées.
- Manipuler des chaînes (`slice`, accès par index).
- Étendre le `WorldRenderer` en ajoutant **une ligne** dans la `Map`.
- Installer **Vitest** avec npm et écrire tes premiers **tests unitaires**, en faisant le lien avec JUnit.

### Notions nouvelles

#### Le constructeur à objet d'options

Six paramètres positionnels, c'est illisible : `new Enemy(120, -20, "lune", 40, 400, 550)`. Avec un objet déstructuré, l'appel se lit tout seul :

```js
constructor({ x, y, word, speed }) { /* ... */ }
new Enemy({ word: "lune", x: 120, y: -20, speed: 40 });
```

#### Les chaînes de caractères

- `word[0]` : première lettre. `word[i]` vaut `undefined` si `i` est trop grand (pas d'exception comme en Java).
- `word.slice(debut, fin)` : sous-chaîne (comme `substring` en Java). `word.slice(3)` va jusqu'à la fin.
- `for (const letter of word)` parcourt les lettres une à une.

#### Les getters pour les valeurs calculées

Plutôt que de stocker la partie tapée **et** la partie restante (et risquer qu'elles ne soient plus cohérentes), on ne stocke que `typedCount` et on **calcule** le reste à la demande avec des getters. Une seule source de vérité.

#### Node.js et npm

Les tests ne tournent pas dans le navigateur mais dans **Node.js**, qui exécute du JavaScript dans le terminal. **npm** est son gestionnaire de paquets (l'équivalent de Maven ou Gradle) : il lit `package.json` (l'équivalent du `pom.xml`) et installe les dépendances dans `node_modules/`. Vitest demande Node.js 22.12 ou plus : vérifie avec `node --version`.

#### Vitest et JUnit

| JUnit 5 | Vitest |
|---|---|
| une classe `EnemyTest` | un fichier `Enemy.test.js` |
| `@Test void typeLetter()` | `it("avance quand on tape la bonne lettre", () => { ... })` |
| `@DisplayName` / classe de test | `describe("Enemy", () => { ... })` regroupe les tests |
| `@BeforeEach` | `beforeEach(() => { ... })` |
| `assertEquals(3, x)` | `expect(x).toBe(3)` |
| `assertSame(a, b)` | `expect(b).toBe(a)` (même référence) |
| `assertEquals` sur deux objets avec `equals` | `expect(b).toEqual(a)` (même contenu) |
| `assertTrue(x)` / `assertNull(x)` | `expect(x).toBe(true)` / `expect(x).toBeNull()` |
| `assertEquals(1.0, x, 0.001)` | `expect(x).toBeCloseTo(1.0)` |
| `assertThrows(...)` | `expect(() => ...).toThrow()` |

#### Pourquoi c'est possible

`Enemy` (et bientôt `WordPicker`, `TargetingSystem` et `ScoreSystem`) n'utilise **ni le canvas, ni le DOM, ni le clavier**. On peut donc les importer dans Node.js et les tester seuls. Si la logique et l'affichage étaient mélangés, il faudrait simuler un navigateur entier. C'est la récompense de la règle « la logique ne dessine pas ».

### Consignes

1. Dans `config.js`, ajoute `ENEMY` : `RADIUS` (14), `SPEED_MIN` (25), `SPEED_MAX` (50), en pixels par seconde, et `SPAWN_Y` (−20 : juste au-dessus de l'écran).
2. **`js/data/words.js`** : exporte `WORDS`, un tableau figé d'au moins 100 mots français, en minuscules, sans accents, sur le thème de l'espace. Varie au maximum les premières lettres : pense à des mots en q, w, x, y, z !
3. **`js/entities/Enemy.js`** : `Enemy extends Entity`.
   - `constructor({ x, y, word, speed, targetX, targetY })` : `targetX` et `targetY` sont le point vers lequel l'ennemi descend (la position du vaisseau). Initialise `typedCount` à 0.
   - `kind` renvoie `ENTITY_KIND.ENEMY`.
   - Getters `firstLetter`, `typedPart`, `remainingPart`.
   - `expectedLetter()` : la prochaine lettre à taper.
   - `isWordComplete()`.
   - `typeLetter(letter)` : si c'est la bonne lettre (et que le mot n'est pas fini), avance et renvoie `true`. Sinon renvoie `false` sans rien changer.
   - `update(dt)` : avance vers la cible à la vitesse `speed`, grâce à `moveTowards`.
4. **`js/render/WorldRenderer.js`** : ajoute l'entrée `ENTITY_KIND.ENEMY` dans la `Map`, et deux méthodes :
   - `#drawEnemy(renderer, enemy, isTarget)` : un hexagone (`regularPolygon`), d'une couleur différente si c'est la cible (`enemy === target`) ;
   - `#drawWord(renderer, enemy)` : le mot centré sous l'ennemi (à `LAYOUT.WORD_OFFSET_Y`), sur un petit rectangle sombre. La partie tapée est en `COLORS.WORD_TYPED`, le reste en `COLORS.WORD`.
5. **`js/main.js`** (test temporaire) : trois ennemis répartis sur la largeur, avec des mots de premières lettres différentes, descendent vers le vaisseau. Pour tester l'affichage, mets à la main `typedCount = 2` sur le premier, et passe-le comme `target` au `WorldRenderer`.
6. **Tes premiers tests** :
   1. à la racine du projet : `npm init -y`, puis `npm install --save-dev vitest`. Dans `package.json`, ajoute `"type": "module"` et deux scripts : `"test": "vitest"` (mode surveillance) et `"test:run": "vitest run"` (une seule exécution) ;
   2. ajoute `node_modules/` dans un fichier `.gitignore` : ce dossier se réinstalle avec `npm install`, il ne doit pas partir sur GitHub ;
   3. crée **`tests/Enemy.test.js`**, avec un test `it(...)` par scénario : la première lettre attendue ; une bonne lettre fait avancer ; une mauvaise lettre ne fait rien ; le mot terminé n'accepte plus de lettre ; l'ennemi parcourt la même distance avec une image d'une seconde qu'avec soixante images de 1/60 de seconde (le delta time !) ;
   4. lance `npm test` et laisse ce terminal ouvert : à chaque sauvegarde, les tests sont relancés.

### Indices

<details>
<summary>Indice 1 : typeLetter</summary>

Deux cas renvoient `false` : le mot est déjà complet, ou la lettre n'est pas `expectedLetter()`. Dans tous les autres cas, on incrémente `typedCount` et on renvoie `true`. Écris d'abord le `if` qui sort de la méthode (« garde »), puis le cas normal.

</details>

<details>
<summary>Indice 2 : centrer le mot avec deux couleurs</summary>

`fillText` ne sait écrire qu'une seule couleur à la fois. Écris donc deux textes à la suite :
1. mesure la largeur du mot entier (`measureText`) pour trouver le bord gauche : `left = enemy.x - largeur / 2` ;
2. écris `typedPart` à partir de `left`, aligné à gauche ;
3. écris `remainingPart` à partir de `left + largeur de typedPart`.

C'est pour ça que la police est en `monospace` : toutes les lettres ont la même largeur, et le mot ne « saute » pas quand les couleurs changent.

</details>

<details>
<summary>Indice 3 : la ligne dans la Map</summary>

La fonction de dessin reçoit `(renderer, entity, target)`. Pour l'ennemi : `[ENTITY_KIND.ENEMY, (renderer, enemy, target) => this.#drawEnemy(renderer, enemy, enemy === target)]`. Et `update(dt)` de l'ennemi tient en trois lignes : `const next = moveTowards(this, { x: this.targetX, y: this.targetY }, this.speed * dt);` puis on recopie `next.x` et `next.y`.

</details>

<details>
<summary>Indice 4 : le squelette d'un fichier de test</summary>

```js
import { describe, it, expect } from "vitest";
import { MaClasse } from "../js/chemin/MaClasse.js";

describe("MaClasse", () => {
  it("fait ce qu'elle doit faire", () => {
    // Arrange (préparer), Act (agir), Assert (vérifier) : comme en JUnit
  });
});
```

</details>

<details>
<summary>Indice 5 : vérifier qu'un test peut échouer</summary>

Un test qui ne peut pas échouer ne sert à rien. Pour chaque fichier, casse volontairement le code (par exemple, oublie le `typedCount++` de `typeLetter`), vérifie que le test passe au rouge, puis répare.

</details>

### Vérifie que ça marche

- [ ] Trois hexagones descendent vers le vaisseau et s'arrêtent dessus.
- [ ] Le premier est d'une autre couleur, et ses deux premières lettres sont colorées.
- [ ] Les mots restent lisibles et bien centrés sous leur ennemi.
- [ ] Dans la console : crée un ennemi avec le mot `"ion"`, appelle `typeLetter("x")` (→ `false`), puis `"i"`, `"o"`, `"n"` (→ `true`), et vérifie `isWordComplete()`.
- [ ] `npm run test:run` affiche 5 tests verts.
- [ ] Casser volontairement `typeLetter` fait échouer au moins un test.
- [ ] `node_modules/` n'apparaît pas dans `git status`.

### Commit

Deux commits : un pour la fonctionnalité, un pour les tests.

```bash
git add js
git commit -m "feat: ennemis avec un mot, dessinés en hexagone"
git add .
git commit -m "test: installation de Vitest et tests de Enemy"
git push
```

---

## Mission 5 : le clavier et les états du jeu

⏱️ 1 heure

### Objectif

Mettre en place l'ossature définitive : le `Game`, la machine à états, la gestion du clavier, un menu et un écran de jeu provisoire. À partir d'ici, `main.js` ne changera plus.

### Ce que tu vas apprendre

- Le pattern **State** et une machine à états à base de **pile**.
- Écouter le clavier proprement, avec une **file d'attente** de touches.
- Quelques outils modernes de JavaScript : `?.`, `??`, `at(-1)`, `Set`, les expressions régulières.
- Les **imports circulaires** entre modules.

### Notions nouvelles

#### Le pattern State

Sans lui, chaque méthode du jeu ressemble à ça :

```js
if (screen === "menu") { /* ... */ } else if (screen === "play") { /* ... */ } else if ...
```

Et chaque nouvel écran (le hangar en V2) oblige à modifier tous ces `if`. Avec le pattern State, **chaque écran est un objet** qui sait gérer ses touches et son affichage. Le `Game` se contente d'appeler `etatCourant.update(dt)` : c'est du **polymorphisme**, exactement comme en Java quand tu appelles une méthode sur une référence de type parent.

#### La pile d'états

Relis la description de `StateMachine` dans la conception (section 5). L'idée clé : `push` pose un état **par-dessus** sans détruire celui du dessous. C'est ce qui permettra à la pause (mission 11) de revenir exactement où on en était.

#### Le clavier

```js
window.addEventListener("keydown", (event) => {
  event.key;     // "a", "A", "Enter", "Escape", "ArrowUp", "1"...
  event.repeat;  // true si la touche est maintenue enfoncée
  event.ctrlKey; // true si Ctrl est enfoncé (aussi altKey, metaKey)
  event.preventDefault(); // empêche l'action par défaut du navigateur
});
```

Pourquoi une **file d'attente** plutôt que réagir tout de suite ? L'événement peut arriver n'importe quand, même pendant le dessin. En rangeant les touches et en les traitant au début de chaque image, toute la logique se déroule dans la boucle, dans un ordre prévisible.

#### Les expressions régulières

Comme `Pattern` en Java, mais avec une syntaxe littérale : `/^[a-z]$/` signifie « exactement un caractère, entre a et z ». `regex.test(texte)` renvoie `true` ou `false`.

#### Petits outils modernes

```js
const last = array.at(-1);          // dernier élément (undefined si vide)
const value = maybe ?? "défaut";    // « ou alors » : si maybe vaut null ou undefined
state?.exit();                      // n'appelle exit() que si state existe
const letters = new Set(["a", "b"]); letters.has("a"); // HashSet
```

#### Les champs initialisés dans une classe fille

Une classe fille peut déclarer des champs avec une valeur, sans écrire de constructeur. Ils sont initialisés juste après le `super(...)` implicite :

```js
class MenuState extends State {
  #title = "Menu"; // pas besoin de constructeur : celui de State est utilisé
}
```

#### Les imports circulaires

`MenuState` importe `PlayState` (pour lancer le jeu), et plus tard `PlayState` importera `GameOverState`, qui importera `MenuState`... C'est un **cycle**. Les modules ES le gèrent, **à condition** de n'utiliser les classes importées qu'à l'intérieur des méthodes (au moment où le joueur appuie sur une touche), et jamais au chargement du fichier. C'est notre cas.

### Consignes

1. Dans `config.js`, ajoute `KEYS` : `START` (`"Enter"`), `PAUSE` (`"Escape"`), `BACK` (`"Escape"`), `QUIT` (`"q"`).
2. **`js/core/InputManager.js`** :
   - une fonction exportée `isLetter(key)` : `true` si `key` est une lettre de a à z ;
   - une fonction non exportée `normalizeKey(key)` : renvoie la touche telle quelle si c'est une touche spéciale de `KEYS` (`"Enter"`, `"Escape"`), la lettre **en minuscule** si c'est une lettre, et `null` sinon ;
   - la classe `InputManager` : un champ privé `#pendingKeys`, un écouteur `keydown` installé dans le constructeur, et `consumeKeys()` qui renvoie les touches en attente **et vide la file**. L'écouteur ignore les répétitions et les combinaisons avec Ctrl, Alt ou Cmd, et appelle `preventDefault()` sur les touches retenues.
3. **`js/states/State.js`** : la classe « abstraite » `State`.
   - `constructor(game)` : refuse d'être instanciée directement, garde `game` dans un champ public (pas de `protected` en JS : un commentaire suffit).
   - `enter()`, `exit()` et `update(dt)` : ne font rien par défaut.
   - `handleKey(key)` et `render(renderer)` : « abstraites ».
4. **`js/core/StateMachine.js`** : la classe `StateMachine`, avec une pile privée `#stack`.
   - Getter `current` : l'état du dessus, ou `null`.
   - `change(state)` : vide la pile (en appelant `exit()` sur chaque état), puis empile `state`.
   - `push(state)` : empile et appelle `enter()`.
   - `pop()` : dépile et appelle `exit()`.
   - `handleKey(key)` et `update(dt)` : transmises **seulement** à l'état du dessus.
   - `render(renderer)` : dessine **tous** les états, du bas vers le haut.
5. **`js/core/Game.js`** : la classe `Game`.
   - `constructor(canvas)` : crée et garde en champs publics `renderer`, `input` et `states`, et en champ privé `#loop` une `GameLoop` qui appelle `#update` et `#render`.
   - `start()` : passe à l'état `MenuState`, puis démarre la boucle.
   - `#update(dt)` : envoie chaque touche en attente à la machine à états, puis la met à jour.
   - `#render()` : efface l'écran, puis demande à la machine à états de dessiner.
6. **`js/render/ScreenRenderer.js`** : la classe `ScreenRenderer`.
   - `drawMenu(renderer, bestScore)` : titre, phrase d'accroche, « Appuie sur Entrée pour jouer », meilleur score, aide.
   - `#drawCenteredLines(renderer, lines)` : `lines` est un tableau de `{ text, font, color }`. Les lignes sont centrées horizontalement, espacées de `LAYOUT.LINE_HEIGHT`, et le bloc entier est centré verticalement. `drawMenu` (et plus tard les autres écrans) ne fait qu'appeler cette méthode avec ses lignes.
7. **`js/states/MenuState.js`** : `MenuState extends State`. Un `ScreenRenderer` et un `#bestScore` à 0 (il sera branché en mission 12). Sur `KEYS.START`, remplace l'état par un `PlayState`.
8. **`js/states/PlayState.js`** (version provisoire) : un vaisseau et un `WorldRenderer`. `handleKey` affiche la touche dans la console, `update` met à jour le vaisseau, `render` le dessine.
9. **`js/main.js`** (version définitive) : trois lignes. Récupère le canvas, crée le `Game`, démarre-le.

### Indices

<details>
<summary>Indice 1 : l'ordre de travail</summary>

`InputManager` d'abord : teste-le seul dans un `main.js` provisoire avec un `setInterval` qui affiche `consumeKeys()` toutes les secondes. Puis `State` et `StateMachine`, puis `ScreenRenderer` et `MenuState`, puis `PlayState`, puis `Game`, et enfin le `main.js` définitif.

</details>

<details>
<summary>Indice 2 : normalizeKey et la liste des touches spéciales</summary>

Pour connaître les touches spéciales sans les réécrire : `Object.values(KEYS)` donne `["Enter", "Escape", "Escape", "q"]`. Garde celles dont la longueur est supérieure à 1, et range-les dans un `Set`. Ensuite : si la touche est dans ce `Set`, renvoie-la. Sinon, passe-la en minuscules et renvoie-la seulement si `isLetter` est vrai.

⚠️ Ne passe pas tout en minuscules d'entrée : `"Enter".toLowerCase()` donne `"enter"`, qui ne correspondrait plus à `KEYS.START`.

</details>

<details>
<summary>Indice 3 : consumeKeys et l'écouteur</summary>

- `consumeKeys()` : garde une référence vers le tableau actuel, remplace `this.#pendingKeys` par un tableau vide, et renvoie l'ancien.
- L'écouteur doit être une **fonction fléchée dans un champ privé** (`#onKeyDown = (event) => { ... };`), pour la même raison que `#tick` en mission 2.
- Dans `Game`, la boucle reçoit deux fonctions fléchées : `new GameLoop((dt) => this.#update(dt), () => this.#render())`.

</details>

### Vérifie que ça marche

- [ ] Le menu s'affiche, centré.
- [ ] Entrée → le vaisseau apparaît seul à l'écran.
- [ ] En jeu, taper « a » affiche `a` dans la console, et Maj + A aussi (en minuscule).
- [ ] Les chiffres, les flèches, Tab ne s'affichent pas.
- [ ] Maintenir une lettre enfoncée ne l'affiche qu'une fois.
- [ ] Ctrl + R recharge toujours la page (tu n'as pas bloqué les raccourcis).
- [ ] Expérience : dans `MenuState`, commente la méthode `render`. Quelle erreur obtiens-tu ? Remets-la.

### Commit

```bash
git add .
git commit -m "feat: machine à états, clavier, menu et écran de jeu"
git push
```

---

## Mission 6 : la partie et l'apparition des ennemis

⏱️ 1 heure 15

### Objectif

Créer `GameSession` (la partie en cours) et la chaîne qui fait apparaître les ennemis : `SpawnSystem` → `EnemyFactory` → `WordPicker`. Les ennemis arrivent régulièrement, avec des premières lettres toutes différentes.

### Ce que tu vas apprendre

- La **composition** : une partie *possède* son vaisseau, ses ennemis et ses systèmes.
- L'**injection de dépendances** : un objet reçoit ses outils dans son constructeur au lieu de les créer lui-même.
- Le pattern **Factory** avec un **registre**.
- Faire un **minuteur** avec le delta time.
- Tester une classe à qui l'on **injecte** ses données (une fausse liste de mots).

### Notions nouvelles

#### La Factory, version JavaScript

Relis les sections 5 (couche factories) et 8 (patterns) de la conception. Ce qui change par rapport à Java : en JavaScript, **une classe est une valeur**. On peut la ranger dans un objet et faire `new` dessus :

```js
const ANIMALS = Object.freeze({ dog: Dog, cat: Cat }); // nom → classe
const AnimalClass = ANIMALS["cat"];
const pet = new AnimalClass("Félix");                  // crée un Cat
```

Ajouter un animal = une ligne dans le registre. Pas de `switch`, pas de `if`.

#### L'injection de dépendances

```js
// ❌ le service fabrique lui-même son outil : impossible à remplacer
class Service { constructor() { this.dao = new UserDao(); } }
// ✅ on lui donne son outil : en test, on peut lui passer un faux
class Service { constructor(dao) { this.dao = dao; } }
```

C'est ce que tu fais déjà en Java quand tu passes un DAO à un service. Ici : la fabrique reçoit le `WordPicker`, et le système d'apparition reçoit la fabrique.

#### Un minuteur avec dt

Pas de `setTimeout` dans un jeu : il continuerait pendant la pause ! On décompte nous-mêmes le temps dans `update(dt)` :

```js
this.timer -= dt;
if (this.timer <= 0) {
  this.timer = DELAI; // on relance
  // ... action ...
}
```

#### Créer et nettoyer des tableaux

```js
const all = [first, ...others];                  // ... « déplie » un tableau dans un autre
const alive = list.filter((item) => item.alive); // nouveau tableau, sans les morts
const letters = list.map((item) => item.name[0]); // nouveau tableau, transformé
```

### Consignes

1. Dans `config.js`, ajoute :
   - `PLAYER` : `LIVES` (3) ;
   - `SPAWN` : `FIRST_DELAY` (1 s), `INTERVAL` (2 s), `MAX_ENEMIES` (6), `MARGIN_X` (80, pour ne pas apparaître collé aux bords), `ENEMY_TYPE` (`"basic"`).
2. **`js/systems/WordPicker.js`** : `constructor(words)` et `pick(excludedLetters)`. `excludedLetters` est un `Set` de premières lettres. La méthode renvoie un mot au hasard dont la première lettre n'est pas exclue, ou `null` s'il n'y en a aucun.
3. **`js/factories/EnemyFactory.js`** :
   - en haut du fichier, le registre figé `ENEMY_TYPES` avec une seule entrée : `basic` → `Enemy` ;
   - `constructor(wordPicker)` ;
   - `create(type, excludedLetters, destination)` : lève une erreur si le type est inconnu, renvoie `null` si aucun mot n'est disponible. Sinon, crée l'ennemi : position x au hasard entre les marges, y à `ENEMY.SPAWN_Y`, vitesse au hasard entre `SPEED_MIN` et `SPEED_MAX`, et destination = `destination`.
4. **`js/systems/SpawnSystem.js`** : `constructor(factory)` et `update(dt, session)`. Toutes les `SPAWN.INTERVAL` secondes (la première fois après `FIRST_DELAY`), s'il y a moins de `MAX_ENEMIES` ennemis, demande un ennemi à la fabrique et l'ajoute à la session.
5. **`js/core/GameSession.js`** :
   - `constructor()` : crée le vaisseau (en bas au centre), un tableau `enemies` vide, `lives` et un `#spawner` (en lui injectant une fabrique, elle-même construite avec un `WordPicker` qui reçoit `WORDS`) ;
   - getter `entities` : le vaisseau suivi des ennemis, dans un seul tableau ;
   - `addEnemy(enemy)` ;
   - `usedFirstLetters()` : un `Set` des premières lettres des ennemis vivants ;
   - `update(dt)` : fait travailler le spawner, met à jour toutes les entités, puis appelle `#removeDeadEntities()`.
6. **`js/states/PlayState.js`** : remplace le vaisseau par une `GameSession`. `update` met à jour la session, `render` dessine `session.entities`. `handleKey` continue d'afficher les touches dans la console.
7. **Tests** : crée **`tests/WordPicker.test.js`**, un test par scénario : `pick` ne renvoie jamais un mot dont la première lettre est exclue (répète 50 fois, c'est aléatoire) ; `pick` renvoie `null` si toutes les lettres sont prises ; la vraie liste `WORDS` ne contient que des mots de a à z.

### Indices

<details>
<summary>Indice 1 : qui appelle qui ?</summary>

À chaque image : `PlayState.update(dt)` → `session.update(dt)` → `spawner.update(dt, session)` → (si c'est l'heure) `factory.create(...)` → `wordPicker.pick(...)`. Puis la session ajoute l'ennemi renvoyé. Dessine ce schéma sur papier avant de coder, et compare-le au diagramme 4.2 de la conception.

</details>

<details>
<summary>Indice 2 : pick et create</summary>

- `pick` : `filter` sur les mots pour garder ceux dont `word[0]` n'est pas dans le `Set` (`excludedLetters.has(...)`), puis `randomItem` sur le résultat... sauf s'il est vide.
- `create` : `const EnemyClass = ENEMY_TYPES[type];` puis `if (EnemyClass === undefined) throw new Error(...)`. Ensuite `new EnemyClass({ ... })`, avec `targetX: destination.x` et `targetY: destination.y`.

</details>

<details>
<summary>Indice 3 : l'assemblage dans la session</summary>

Une seule ligne crée toute la chaîne : `this.#spawner = new SpawnSystem(new EnemyFactory(new WordPicker(WORDS)));`. Dans le spawner, la destination passée à la fabrique est simplement `session.ship` (il a bien un `x` et un `y`). Et `usedFirstLetters()` : `new Set(this.enemies.filter(...).map((enemy) => enemy.firstLetter))`.

</details>

<details>
<summary>Indice : tester avec une fausse liste</summary>

`WordPicker` reçoit sa liste dans son constructeur : en test, donne-lui une liste minuscule que tu maîtrises, par exemple `["lune", "laser", "mars"]`. Si `"l"` est exclue, le seul résultat possible est `"mars"`. C'est l'intérêt de l'injection de dépendances : pas besoin de la vraie liste pour tester la règle.

</details>

### Vérifie que ça marche

- [ ] Après 1 seconde, un premier ennemi apparaît en haut, puis un nouveau toutes les 2 secondes, jusqu'à 6.
- [ ] À aucun moment deux ennemis ne commencent par la même lettre.
- [ ] Les ennemis convergent vers le vaisseau et s'y entassent : **c'est normal**, on gérera ça en mission 10.
- [ ] Retour au menu impossible pour l'instant : c'est normal aussi (recharge la page).
- [ ] Expérience : dans `config.js`, mets `MAX_ENEMIES: 30`. Vérifie qu'il n'y a jamais deux premières lettres identiques. Combien d'ennemis au maximum ? Pourquoi ? Remets 6.
- [ ] `npm run test:run` : 8 tests verts (Enemy et WordPicker).

### Commit

```bash
git add js
git commit -m "feat: GameSession, fabrique d'ennemis et apparition"
git add tests
git commit -m "test: tests de WordPicker"
git push
```

---

## Mission 7 : verrouiller une cible

⏱️ 1 heure 15

### Objectif

Coder le cœur du gameplay : taper une lettre verrouille l'ennemi correspondant, les lettres suivantes ne visent que lui, et on compte les fautes.

### Ce que tu vas apprendre

- Séparer **décider** (le `TargetingSystem`) et **agir** (la `GameSession`).
- Renvoyer un résultat **immuable**, comme un record Java.
- Utiliser `reduce` pour trouver le meilleur élément d'une liste.
- Tester la règle la plus importante du jeu, et comparer des **références** d'objets dans un test (`toBe`).

### Notions nouvelles

#### Décider et agir

Le `TargetingSystem` répond à une seule question : « que donne cette lettre ? ». Il ne tire pas, ne compte pas les points, ne dessine rien. Il renvoie un résultat, et c'est la session qui agit en conséquence. Pourquoi tant de prudence ? Parce qu'une classe qui ne fait que décider, sans canvas ni DOM, se **teste** très facilement : tu écriras ses tests dans cette mission.

#### Un résultat immuable

Pour renvoyer plusieurs valeurs, Java te ferait créer un `record TypingResult(boolean hit, Enemy enemy, boolean completed)`. En JavaScript, un simple objet figé fait l'affaire :

```js
return Object.freeze({ hit: true, enemy, completed: false });
// { enemy } est un raccourci pour { enemy: enemy }
```

#### reduce

`reduce` parcourt une liste en gardant un « accumulateur ». Pour trouver le plus petit élément selon un critère :

```js
const youngest = people.reduce((best, person) =>
  person.age < best.age ? person : best,
);
```

### Consignes

1. Dans `config.js`, ajoute `SCORE` : `PER_LETTER` (10) et `PER_WORD` (50).
2. **`js/systems/TargetingSystem.js`** :
   - une fonction non exportée `createResult(hit, enemy, completed)` qui renvoie un objet figé ;
   - un champ privé `#target` (null au départ) et un getter `current` ;
   - `handleLetter(letter, enemies, origin)` :
     1. sans cible, cherche-en une avec `#findCandidate` ;
     2. toujours sans cible → résultat « raté » ;
     3. sinon, tape la lettre sur la cible ; si le mot est terminé, libère la cible ;
     4. renvoie le résultat ;
   - `release()` et `releaseIf(enemy)` (ne libère que si c'est bien cet ennemi) ;
   - `#findCandidate(letter, enemies, origin)` : parmi les ennemis **vivants**, **pas encore entamés**, dont le mot commence par la lettre, renvoie le plus proche de `origin` (ou `null`).
3. **`js/systems/ScoreSystem.js`** : champs `points`, `hits`, `misses`, `kills` ; méthodes `registerHit()` (+ points par lettre), `registerMiss()`, `registerKill()` (+ points par mot, servira en mission 8) ; getter `accuracy` : pourcentage entier de frappes justes (100 s'il n'y a eu aucune frappe).
4. **`js/core/GameSession.js`** : ajoute `score` et `targeting` (publics, car le render et le HUD en auront besoin), et la méthode `handleLetter(letter)` :
   - lettre ratée → `registerMiss()` et c'est tout ;
   - lettre juste → `registerHit()`, et le vaisseau vise l'ennemi ;
   - **provisoire** : si le mot est terminé, détruis l'ennemi directement (en mission 8, ce seront les projectiles) ;
   - **provisoire** : affiche les points et la précision dans la console.
5. **`js/states/PlayState.js`** : les lettres (`isLetter`) sont envoyées à `session.handleLetter`. Le `render` passe la cible verrouillée (`session.targeting.current`) au `WorldRenderer`.
6. **Tests** : crée **`tests/TargetingSystem.test.js`**, un test par scénario : verrouiller l'ennemi qui commence par la lettre ; une lettre sans ennemi correspondant donne `hit: false` ; une fausse lettre ne change pas de cible ; la cible est libérée quand le mot est terminé ; le plus proche du vaisseau est choisi ; un ennemi détruit est ignoré.

### Indices

<details>
<summary>Indice 1 : le déroulé de handleLetter</summary>

Écris les quatre étapes en commentaires d'abord, puis le code sous chaque commentaire. La méthode tient en une quinzaine de lignes. Le plus important : le résultat doit être calculé **avant** de libérer la cible, sinon tu perds la référence vers l'ennemi.

</details>

<details>
<summary>Indice 2 : pourquoi « pas encore entamé » ?</summary>

Imagine : tu verrouilles « lune », tu tapes « lu », puis la cible est libérée (l'ennemi atteint le vaisseau, par exemple). L'ennemi suivant qui commence par « l » doit démarrer à zéro. Condition du filtre : `enemy.alive && enemy.typedCount === 0 && enemy.firstLetter === letter`.

</details>

<details>
<summary>Indice 3 : accuracy</summary>

`total = hits + misses`. Si `total === 0`, renvoie 100. Sinon, `Math.round((hits / total) * 100)`. Le `100` n'est pas une valeur de jeu : une constante locale `PERCENT` en haut du fichier suffit.

</details>

<details>
<summary>Indice : fabriquer des ennemis de test</summary>

Écris en haut du fichier une petite fonction `createEnemy(word, y = 0)` qui renvoie un `new Enemy({ ... })` avec des valeurs fixes. Pour le test « le plus proche », crée deux ennemis qui commencent par la même lettre à des `y` différents : c'est impossible dans le jeu, mais le `TargetingSystem` doit quand même savoir choisir. Pour vérifier que la cible est **cet** ennemi-là, utilise `toBe` (même référence, comme `assertSame`).

</details>

### Vérifie que ça marche

- [ ] Taper la première lettre d'un ennemi l'allume et colore cette lettre.
- [ ] Les lettres justes suivantes se colorent une à une. À la dernière, l'ennemi disparaît et tu peux en viser un autre.
- [ ] Une fausse lettre pendant un verrouillage ne change pas de cible, mais la précision baisse.
- [ ] Une lettre qui ne correspond à aucun ennemi (sans cible) fait baisser la précision.
- [ ] Le vaisseau pivote vers sa cible.
- [ ] Le `TargetingSystem` n'importe rien d'autre que `math.js` : pas de render, pas de config.
- [ ] `npm run test:run` : 14 tests verts.

### Commit

```bash
git add js
git commit -m "feat: verrouillage de cible et validation des lettres"
git add tests
git commit -m "test: tests du TargetingSystem"
git push
```

---

## Mission 8 : le tir lettre par lettre

⏱️ 45 minutes

### Objectif

Chaque lettre juste fait partir un projectile à tête chercheuse. Le dernier projectile d'un mot détruit l'ennemi en le touchant.

### Ce que tu vas apprendre

- Programmer un projectile qui **suit** sa cible.
- Détecter une collision entre deux **cercles**.
- Séparer **détecter** (le `CollisionSystem`) et **réagir** (la `GameSession`).
- Constater l'extensibilité du `WorldRenderer` : une ligne pour un nouveau type d'entité.

### Notions nouvelles

#### Collision entre deux cercles

Deux cercles se touchent si la distance entre leurs centres est inférieure ou égale à la somme de leurs rayons. C'est la collision la plus simple qui existe, et elle suffit pour la V1.

#### L'ennemi « en sursis »

Quand tu tapes la dernière lettre, le mot est complet et la cible est libérée **tout de suite** (tu peux enchaîner sur un autre ennemi), mais l'ennemi ne disparaît que quand le dernier projectile le touche. Pendant ce court instant, il est encore à l'écran, entièrement coloré, et ne peut plus être ciblé (relis la section 11 de la conception, point 2).

### Consignes

1. Dans `config.js`, ajoute `BULLET` : `SPEED` (900 px/s) et `RADIUS` (3).
2. **`js/entities/Bullet.js`** : `Bullet extends Entity`.
   - `constructor(x, y, target, isFinal)` ;
   - `kind` → `ENTITY_KIND.BULLET` ;
   - `hasReachedTarget()` : le projectile est à l'intérieur du cercle de sa cible ;
   - `update(dt)` : si la cible n'est plus vivante, le projectile se détruit. Sinon, il avance vers la position **actuelle** de la cible.
3. **`js/systems/CollisionSystem.js`** : `update(session)` appelle `#checkBullets(session)`. Pour chaque projectile vivant qui a atteint sa cible : on le détruit, et s'il est final, on le **signale** à la session avec `session.destroyEnemy(bullet.target)`.
4. **`js/core/GameSession.js`** :
   - ajoute le tableau `bullets` (inclus dans `entities`) et le champ privé `#collisions` ;
   - `handleLetter` : retire le code provisoire de la mission 7 et remplace-le par `#fireBullet(enemy, isFinal)`, qui crée un projectile au niveau du vaisseau ;
   - `update` : appelle le système de collisions **après** les déplacements et **avant** le ménage ;
   - `destroyEnemy(enemy)` : si l'ennemi est encore vivant, le détruit, compte le « kill », et libère la cible si c'était elle ;
   - le ménage retire aussi les projectiles morts.
5. **`js/render/WorldRenderer.js`** : une ligne dans la `Map` et une méthode `#drawBullet`.

### Indices

<details>
<summary>Indice 1 : à quoi ressemble Bullet ?</summary>

C'est presque un `Enemy` sans mot : un `update` avec `moveTowards`, sauf que la destination est `this.target` (qui bouge à chaque image) au lieu d'un point fixe.

</details>

<details>
<summary>Indice 2 : pourquoi `if (!enemy.alive) return` dans destroyEnemy ?</summary>

Plusieurs choses pourraient signaler la mort du même ennemi pendant une même image. Sans cette « garde », tu compterais le kill deux fois. Une méthode qui supporte d'être appelée plusieurs fois sans effet supplémentaire est dite **idempotente** : c'est une bonne habitude.

</details>

<details>
<summary>Indice 3 : l'ordre dans update</summary>

`spawner` → `update` de chaque entité → `collisions` → `#removeDeadEntities()`. Si tu nettoies avant les collisions, un projectile pourrait viser un ennemi déjà retiré de la liste.

</details>

### Vérifie que ça marche

- [ ] Chaque lettre juste fait partir un point jaune du vaisseau vers la cible.
- [ ] Le projectile suit l'ennemi même s'il bouge.
- [ ] L'ennemi disparaît quand le **dernier** projectile le touche, pas avant.
- [ ] Tu peux commencer à taper le mot suivant pendant que le dernier projectile est encore en vol.
- [ ] Expérience : mets `BULLET.SPEED` à 100. Le comportement reste-t-il correct ? Remets 900.

### Commit

```bash
git add .
git commit -m "feat: tir lettre par lettre avec projectiles à tête chercheuse"
git push
```

---

## Mission 9 : les explosions et le HUD

⏱️ 1 heure

### Objectif

Faire exploser les ennemis détruits en particules, et afficher le score et les vies.

### Ce que tu vas apprendre

- Créer un petit **système de particules**.
- Gérer une durée de vie et une **progression** de 0 à 1.
- Utiliser la transparence (`withAlpha` de la mission 1).
- Les **gabarits de chaînes** et la copie d'objets avec `...`.
- Écrire des tests qui restent justes quand on rééquilibre le jeu (valeurs tirées de la config).

### Notions nouvelles

#### Une explosion est une entité

Elle n'a aucun effet sur le jeu, alors pourquoi pas dans le render ? Parce que ses particules ont une position et une vitesse qui évoluent avec `dt`, et qu'elle doit disparaître au bout d'un certain temps : ce sont des **données**. Le render ne fait que les dessiner (relis la conception, section 5, couche entities).

#### Créer un tableau de n éléments

```js
const squares = Array.from({ length: 5 }, (_, index) => index * index); // [0, 1, 4, 9, 16]
```

#### Gabarits de chaînes et copie d'objets

```js
const text = `Score : ${points}`;                // comme String.format, en plus lisible
const bold = { ...style, font: "bold 20px" };    // copie de style, avec font remplacé
```

### Consignes

1. Dans `config.js`, ajoute `EXPLOSION` : `DURATION` (0,6 s), `PARTICLES` (16), `SPEED_MIN` (60), `SPEED_MAX` (180), `PARTICLE_RADIUS` (2).
2. **`js/entities/Explosion.js`** : `Explosion extends Entity` (rayon 0).
   - `constructor(x, y)` : `age` à 0, `duration`, et `particles` : un tableau de `EXPLOSION.PARTICLES` particules créées par `#createParticle()` ;
   - `#createParticle()` : renvoie `{ x, y, vx, vy }`, partant du centre, dans une direction au hasard, à une vitesse au hasard ;
   - getter `progress` : de 0 à 1 ;
   - `update(dt)` : vieillit, déplace les particules, se détruit quand la durée est écoulée.
3. **`js/core/GameSession.js`** : un tableau `explosions` (dessiné en dernier, donc à la fin de `entities`, et nettoyé comme les autres). `destroyEnemy` crée une explosion à la position de l'ennemi.
4. **`js/render/WorldRenderer.js`** : une ligne dans la `Map` et `#drawExplosion` : les particules s'effacent en fondu (opacité `1 - progress`).
5. **`js/render/HudRenderer.js`** : `draw(renderer, session)` affiche « Score : … » en haut à gauche et « Vies : … » en haut à droite, avec `LAYOUT.HUD_MARGIN`.
6. **`js/states/PlayState.js`** : dessine le HUD **après** le monde, pour qu'il soit par-dessus.
7. **Tests** : le score est maintenant affiché, vérifions qu'il est juste. Crée **`tests/ScoreSystem.test.js`**, un test par scénario : départ à zéro avec 100 % de précision ; points par lettre et par ennemi (calculés avec `SCORE` de la config, pas en dur) ; précision arrondie (2 justes sur 3 = 67 %) ; une faute ne rapporte rien.

### Indices

<details>
<summary>Indice 1 : une particule</summary>

Angle au hasard entre 0 et 2π, vitesse au hasard entre `SPEED_MIN` et `SPEED_MAX`. Alors `vx = Math.cos(angle) * speed` et `vy = Math.sin(angle) * speed`. À chaque image : `particle.x += particle.vx * dt`.

</details>

<details>
<summary>Indice 2 : appeler une méthode privée dans le constructeur</summary>

C'est possible, à condition que ce soit **après** `super(...)` : `this.particles = Array.from({ length: EXPLOSION.PARTICLES }, () => this.#createParticle());`. La particule part de `this.x` et `this.y`, qui sont déjà initialisés par `super`.

</details>

<details>
<summary>Indice 3 : aligner à droite</summary>

Pour les vies, la position x est `renderer.width - LAYOUT.HUD_MARGIN` avec `align: "right"`. Avec `baseline: "top"`, le texte s'accroche sous la marge au lieu d'être coupé en deux.

</details>

### Vérifie que ça marche

- [ ] Un ennemi détruit éclate en particules qui s'effacent en un peu plus d'une demi-seconde.
- [ ] Le score augmente de 10 par lettre juste et de 50 par ennemi détruit.
- [ ] « Vies : 3 » est affiché en haut à droite.
- [ ] Les explosions ne bloquent pas le ciblage d'un nouvel ennemi.
- [ ] Le HUD reste lisible même quand un ennemi passe dessous.
- [ ] `npm run test:run` : 4 fichiers et 18 tests verts.

### Commit

```bash
git add js
git commit -m "feat: explosions et affichage du score et des vies"
git add tests
git commit -m "test: tests du ScoreSystem"
git push
```

---

## Mission 10 : les vies et le game over

⏱️ 1 heure

### Objectif

Un ennemi qui atteint le vaisseau ou le bas de l'écran coûte une vie. À zéro vie, la partie s'arrête sur un écran de fin avec les statistiques.

### Ce que tu vas apprendre

- Transmettre des **données** d'un état à l'autre (le résultat de la partie).
- Écrire un constructeur dans une classe fille, avec `super`.
- Penser aux **cas limites** (relis la section 11 de la conception).

### Notions nouvelles

#### Passer des données au nouvel état

L'écran de fin a besoin du score. Plutôt que de lui donner toute la session, on lui passe un **résumé figé** : `{ score, accuracy, kills }`. Il ne pourra rien modifier par erreur, et il ne dépend pas de `GameSession`.

#### Un constructeur dans une classe fille

```js
class GameOverState extends State {
  constructor(game, result) {
    super(game);        // obligatoire, et AVANT toute utilisation de this
    this.result = result;
  }
}
```

#### Rejouer

Rejouer, c'est créer un **nouveau** `PlayState`, donc une **nouvelle** `GameSession`, avec un score à 0 et toutes ses vies. Il n'y a rien à « réinitialiser » à la main : c'est un des avantages d'avoir regroupé la partie dans un seul objet.

### Consignes

1. **`js/systems/CollisionSystem.js`** : `update` appelle aussi `#checkEnemies(session)`. Pour chaque ennemi vivant qui touche le vaisseau (`#touches(a, b)`) ou qui est passé sous l'écran (`#isBelowScreen(entity)`), il appelle `session.enemyEscaped(enemy)`.
2. **`js/core/GameSession.js`** :
   - `enemyEscaped(enemy)` : détruit l'ennemi, crée une explosion, retire une vie, libère la cible si c'était lui ;
   - `isOver()` : plus de vies ;
   - `getResult()` : un objet figé `{ score, accuracy, kills }`.
3. **`js/render/ScreenRenderer.js`** : `drawGameOver(renderer, result, isNewRecord)` affiche « GAME OVER », le score, la précision, les ennemis détruits, « Nouveau record ! » si `isNewRecord`, et l'aide « Entrée : rejouer · Échap : menu ». Réutilise `#drawCenteredLines`.
4. **`js/states/GameOverState.js`** : `constructor(game, result)`, un `#isNewRecord` à `false` (branché en mission 12). Entrée → nouveau `PlayState`, Échap (`KEYS.BACK`) → `MenuState`.
5. **`js/states/PlayState.js`** : après la mise à jour de la session, si la partie est finie, **remplace** l'état par un `GameOverState` avec le résultat.

### Indices

<details>
<summary>Indice 1 : le bas de l'écran</summary>

Un ennemi est entièrement sorti quand le **haut** de son cercle a dépassé le bas : `entity.y - entity.radius > CANVAS.HEIGHT`. En pratique, nos ennemis visent le vaisseau et le touchent avant, mais la règle du jeu le prévoit : on la code.

</details>

<details>
<summary>Indice 2 : pourquoi le CollisionSystem ne retire-t-il pas la vie lui-même ?</summary>

Parce que les conséquences (vie, explosion, cible libérée) doivent être écrites à **un seul endroit**. En V2, le bouclier modifiera `enemyEscaped` (« si le bouclier est actif, pas de perte de vie ») sans toucher aux collisions.

</details>

<details>
<summary>Indice 3 : la transition</summary>

Dans `PlayState.update(dt)` : `if (this.#session.isOver()) { this.game.states.change(new GameOverState(this.game, this.#session.getResult())); }`. C'est `change` et pas `push` : on ne reviendra jamais à cette partie.

</details>

### Vérifie que ça marche

- [ ] Laisse un ennemi atteindre le vaisseau : il explose et les vies passent à 2.
- [ ] Si c'était ta cible, tu peux immédiatement en viser une autre.
- [ ] À 0 vie, l'écran de fin affiche le score, la précision et les ennemis détruits.
- [ ] Entrée relance une partie neuve (score 0, 3 vies). Échap ramène au menu.
- [ ] Vérifie la précision : 10 lettres justes et 5 fautes doivent donner 67 %.

### Commit

```bash
git add .
git commit -m "feat: perte de vies et écran de game over"
git push
```

---

## Mission 11 : la pause

⏱️ 30 minutes

### Objectif

Échap met le jeu en pause, Échap le reprend, Q ramène au menu. Le jeu reste visible, figé, sous un voile sombre.

### Ce que tu vas apprendre

- Profiter de la **pile** d'états : `push` et `pop`.
- Constater qu'un nouvel état ne demande presque aucune modification ailleurs.

### Notions nouvelles

Aucune nouvelle syntaxe : cette mission est la récompense de l'architecture de la mission 5. Rappelle-toi :

- seul l'état du **dessus** est mis à jour → `PlayState` n'est plus mis à jour, le jeu est figé ;
- **tous** les états sont dessinés de bas en haut → on voit le jeu, puis le voile de pause par-dessus.

Pourquoi Échap et pas P ? Parce que « p » est une lettre que tu dois pouvoir taper dans « planete » !

### Consignes

1. **`js/render/ScreenRenderer.js`** : `drawPauseOverlay(renderer)` : un rectangle `COLORS.OVERLAY` sur tout l'écran, puis « PAUSE » et « Échap : reprendre · Q : quitter ».
2. **`js/states/PauseState.js`** : Échap → `pop()`. Q → `change(new MenuState(...))`. `render` dessine le voile. Pas besoin de `update` : celle de `State` ne fait rien.
3. **`js/states/PlayState.js`** : Échap → `push(new PauseState(this.game))`.

### Indices

<details>
<summary>Indice 1 : combien de lignes ?</summary>

`PauseState` fait une vingtaine de lignes avec les commentaires. Dans `PlayState`, l'ajout tient en 4 lignes au début de `handleKey`. Si tu écris beaucoup plus, c'est que tu refais un travail déjà fait par la `StateMachine`.

</details>

<details>
<summary>Indice 2 : le « return »</summary>

Dans `PlayState.handleKey`, après avoir empilé la pause, fais un `return` : la touche Échap ne doit pas être traitée comme une lettre.

</details>

### Vérifie que ça marche

- [ ] Échap pendant la partie : le jeu se fige sous un voile sombre, « PAUSE » s'affiche.
- [ ] Les lettres tapées pendant la pause n'ont aucun effet (ni tir, ni faute comptée).
- [ ] Échap à nouveau : la partie reprend exactement où elle était (mêmes ennemis, même cible, même score).
- [ ] Une longue pause ne fait pas avancer les ennemis.
- [ ] Q pendant la pause ramène au menu. Q pendant la partie est une lettre normale.

### Commit

```bash
git add .
git commit -m "feat: pause avec Échap"
git push
```

---

## Mission 12 : le meilleur score

⏱️ 45 minutes

### Objectif

Sauvegarder le meilleur score dans le navigateur, l'afficher au menu et féliciter le joueur quand il bat son record.

### Ce que tu vas apprendre

- Utiliser **`localStorage`**.
- Gérer les erreurs avec **`try/catch`**, comme en Java.
- Écrire l'équivalent d'un **DAO**.
- Comprendre pourquoi on **injecte** une instance au lieu de faire un Singleton.

### Notions nouvelles

#### localStorage

Un petit espace de stockage par site, qui survit à la fermeture du navigateur.

```js
localStorage.setItem("cle", "valeur"); // ⚠️ ne stocke QUE des chaînes
localStorage.getItem("cle");           // "valeur", ou null si la clé n'existe pas
```

Pour relire un nombre : `Number.parseInt(texte, 10)`. Si le texte n'est pas un nombre (ou vaut `null`), le résultat est `NaN`, que l'on teste avec `Number.isNaN(valeur)`.

#### try/catch

Même syntaxe qu'en Java, mais sans `throws` ni exceptions vérifiées : n'importe quelle fonction peut lever n'importe quelle erreur. `localStorage` peut en lever (navigation privée sur certains navigateurs, stockage plein). Dans ce cas, le jeu doit continuer sans sauvegarde : on capture, on affiche un `console.warn`, et on renvoie une valeur par défaut.

#### Singleton ou injection ?

Relis la section 8 de la conception. Le `Game` crée **une seule** instance de `HighScoreStorage` et la rend accessible par `this.game.highScores`. Les états la reçoivent donc à travers le `game` qu'on leur a passé. Personne n'a besoin d'un `getInstance()`.

#### enter() : réagir à l'arrivée dans un état

`enter()` est appelée par la `StateMachine` quand l'état arrive sur la pile. C'est le bon endroit pour charger le meilleur score (menu) ou enregistrer le résultat (game over) : une seule fois, et pas à chaque image.

### Consignes

1. Dans `config.js`, ajoute `STORAGE` : `HIGH_SCORE_KEY` (par exemple `"ztype-spatial.highscore"`).
2. **`js/data/HighScoreStorage.js`** :
   - `constructor(key = STORAGE.HIGH_SCORE_KEY)` : la clé est un paramètre par défaut (pratique pour les tests) ;
   - `load()` : le meilleur score, ou 0 (absent, illisible ou erreur) ;
   - `submit(score)` : si le score bat le record, l'enregistre et renvoie `true`, sinon renvoie `false` ;
   - `#save(score)` : l'écriture, protégée par un `try/catch`.
3. **`js/core/Game.js`** : crée `this.highScores`.
4. **`js/states/MenuState.js`** : `enter()` charge le meilleur score.
5. **`js/states/GameOverState.js`** : `enter()` soumet le score et retient si c'est un record.

### Indices

<details>
<summary>Indice 1 : load en trois lignes</summary>

Dans le `try` : lis la valeur, convertis-la avec `parseInt`, renvoie 0 si c'est `NaN`. Dans le `catch` : un `console.warn` et `return 0`. `parseInt(null, 10)` donne `NaN` : le cas « pas encore de record » est donc géré sans `if` supplémentaire.

</details>

<details>
<summary>Indice 2 : où appeler submit ?</summary>

Dans `GameOverState.enter()`, pas dans `render()` (appelée 60 fois par seconde) ni dans `PlayState` (qui n'a pas à savoir qu'une sauvegarde existe).

</details>

### Vérifie que ça marche

- [ ] Au tout premier lancement, le menu affiche « Meilleur score : 0 ».
- [ ] Après une partie, « Nouveau record ! » s'affiche, et le menu montre le nouveau record.
- [ ] Recharge la page : le record est toujours là.
- [ ] Une partie moins bonne n'affiche pas « Nouveau record ! » et ne change rien.
- [ ] F12 → onglet **Application** (Chrome) ou **Stockage** (Firefox) → Local Storage : tu vois ta clé. Remplace sa valeur par `abc`, recharge : le menu affiche 0 sans planter.

### Commit

```bash
git add .
git commit -m "feat: sauvegarde du meilleur score avec localStorage"
git push
```

---

## Mission 13 : le fond étoilé, la relecture et la publication

⏱️ 1 heure

### Objectif

Ajouter un fond étoilé animé, relire tout ton code avec une grille de qualité, puis publier officiellement la V1 : README, version en ligne vérifiée et étiquette `v1.0.0`.

### Ce que tu vas apprendre

- Recycler des objets plutôt que d'en créer sans cesse.
- Relire ton propre code comme un relecteur.
- Préparer un projet pour le montrer : README et version étiquetée.

### Notions nouvelles

#### Recycler

Une étoile qui sort par le bas n'est pas supprimée : on la replace en haut avec de nouvelles valeurs. `Object.assign(cible, source)` recopie toutes les propriétés de `source` dans `cible` : pratique pour « réinitialiser » un objet existant.

#### Un décor dans le render

Le fond étoilé bouge (il a un `update(dt)`), mais il n'a **aucun** effet sur le jeu : il est donc rangé dans `render`. Il appartient au `Game` et non à un état, pour défiler aussi dans le menu et derrière l'écran de fin.

### Consignes

1. Dans `config.js`, ajoute `STARFIELD` : `COUNT` (80), `SPEED_MIN` (10), `SPEED_MAX` (60), `SIZE_MIN` (0,5), `SIZE_MAX` (1,8).
2. **`js/render/Starfield.js`** : `constructor()` crée les étoiles réparties sur toute la hauteur ; `update(dt)` les fait descendre et recycle celles qui sortent ; `draw(renderer)` les dessine ; `#createStar(y)` crée une étoile (x, vitesse et taille au hasard).
3. **`js/core/Game.js`** : un champ privé `#starfield`, mis à jour dans `#update` et dessiné dans `#render` juste après l'effacement, **avant** les états.
4. **Relecture** : passe chaque fichier à la grille suivante, et corrige ce qui doit l'être.
   - [ ] Aucun nombre (sauf 0, 1, 2) ni aucune couleur en dehors de `config.js`. Astuce : recherche dans VS Code (Ctrl + Maj + F) avec l'expression régulière `\b\d{2,}\b` dans le dossier `js`.
   - [ ] Aucune entité ni aucun système n'importe un fichier de `render`.
   - [ ] Aucune méthode de plus de 20 lignes.
   - [ ] Chaque classe et chaque méthode publique a un commentaire en français.
   - [ ] Plus aucun `console.log` de test.
   - [ ] `npm run test:run` : les 18 tests passent toujours.
   - [ ] Les noms sont en anglais et parlants.
5. **README.md** à la racine : le pitch, comment jouer (touches), comment lancer le projet en local (Live Server), et une capture d'écran.
6. **Publication** : ton jeu est en ligne depuis la mission 1. Pousse tes derniers commits, puis ouvre ton adresse GitHub Pages dans une fenêtre de navigation privée (pour éviter le cache) et vérifie que c'est bien la V1 complète. Ajoute ce lien en haut du README.
7. Marque la fin de la V1 avec une étiquette Git : `git tag v1.0.0` puis `git push --tags`.

### Indices

<details>
<summary>Indice 1 : des étoiles à des profondeurs différentes</summary>

Les étoiles lentes et petites paraissent lointaines, les rapides et grosses paraissent proches. Tirer vitesse et taille au hasard suffit à donner cette impression de profondeur.

</details>

<details>
<summary>Indice 2 : le chemin des fichiers sur GitHub Pages</summary>

Si le jeu fonctionne avec Live Server mais pas en ligne, vérifie la **casse** des imports : GitHub Pages fait la différence entre `Enemy.js` et `enemy.js`, Windows non.

</details>

### Vérifie que ça marche

- [ ] Les étoiles défilent dans le menu, en jeu, et derrière l'écran de fin.
- [ ] La grille de relecture est entièrement cochée.
- [ ] Le jeu fonctionne à l'adresse GitHub Pages, sans erreur dans la console.
- [ ] Fais tester ton jeu à quelqu'un sans lui expliquer les touches : le menu suffit-il ?

### Commit

```bash
git add .
git commit -m "feat: fond étoilé animé"
git add README.md
git commit -m "docs: README avec les règles et le lien du jeu"
git tag v1.0.0
git push && git push --tags
```

🎉 **La V1 est terminée !** Avant de penser à la V2, joue quelques parties et note ce qui te gêne : on s'en servira pour équilibrer les vagues.

---

## Et après ?

Quand la V1 est terminée, publiée et testée, on attaque la V2 : les vagues et le hangar. Avant de coder, on mettra à jour le diagramme UML ensemble. Et si une idée de fonctionnalité te vient en cours de route, note-la dans un fichier `docs/idees.md` : on la gardera pour la bonne version.
