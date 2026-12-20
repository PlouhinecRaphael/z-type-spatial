# TP ZType Spatial : correction (V1)

> ⚠️ Ne lis la correction d'une mission qu'**après** avoir essayé de la faire. Comparer ton code au mien est bien plus utile que de recopier.
> Ma solution n'est pas la seule possible : si ton code est différent mais respecte les consignes et passe les vérifications, il est probablement correct. Envoie-le-moi si tu as un doute.

Chaque mission donne :

- les **points clés** de la solution et les erreurs fréquentes ;
- le **code complet** de chaque fichier créé ou modifié. Pour `config.js`, seules les **sections ajoutées** sont montrées : elles s'ajoutent à celles des missions précédentes.

Le code de chaque mission a été testé dans le navigateur. Les tests Vitest, écrits aux missions 4, 6, 7 et 9, ont été lancés sur le code de leur mission : ils passent tous.

---

## Sommaire

- [Mission 1 : Le projet et le premier dessin](#mission-1--le-projet-et-le-premier-dessin)
- [Mission 2 : La boucle de jeu](#mission-2--la-boucle-de-jeu)
- [Mission 3 : La classe Entity et le vaisseau](#mission-3--la-classe-entity-et-le-vaisseau)
- [Mission 4 : Les ennemis et leurs mots](#mission-4--les-ennemis-et-leurs-mots)
- [Mission 5 : Le clavier et les états du jeu](#mission-5--le-clavier-et-les-états-du-jeu)
- [Mission 6 : La partie et l'apparition des ennemis](#mission-6--la-partie-et-lapparition-des-ennemis)
- [Mission 7 : Verrouiller une cible](#mission-7--verrouiller-une-cible)
- [Mission 8 : Le tir lettre par lettre](#mission-8--le-tir-lettre-par-lettre)
- [Mission 9 : Les explosions et le HUD](#mission-9--les-explosions-et-le-hud)
- [Mission 10 : Les vies et le game over](#mission-10--les-vies-et-le-game-over)
- [Mission 11 : La pause](#mission-11--la-pause)
- [Mission 12 : Le meilleur score](#mission-12--le-meilleur-score)
- [Mission 13 : Le fond étoilé, la relecture et la publication](#mission-13--le-fond-étoilé-la-relecture-et-la-publication)

---

## Mission 1 : Le projet et le premier dessin

### Points clés

- **`#ctx` est privé** : aucune autre classe ne touche au contexte du canvas. Si un jour tu passes à une autre technique de dessin (WebGL, images), seul `Renderer` change.
- **`canvas.width` et `canvas.height` sont réglés en JS**, pas en CSS. Le CSS ne fait qu'agrandir ou réduire l'image à l'écran (`max-width`, `aspect-ratio`) : le dessin reste net.
- **`drawText` reçoit un objet d'options** avec des valeurs par défaut : c'est la réponse JavaScript à la surcharge. Les appels restent lisibles : `drawText("Score", 20, 20, { font, color, align: "right" })`.
- **Erreur fréquente** : oublier `beginPath()`. Sans lui, chaque nouveau cercle est ajouté au chemin précédent, et `fill()` redessine tous les cercles depuis le début.
- **Erreur fréquente** : écrire `import { Renderer } from "./render/Renderer"` sans `.js`. Le navigateur cherche alors un fichier qui n'existe pas (erreur 404 dans la console).
- **GitHub Pages dès la mission 1** : le jeu n'est que des fichiers statiques (HTML, CSS, JS), GitHub les sert tels quels. Chaque `git push` met la page à jour en une ou deux minutes.
- **`.nojekyll`** : sans ce fichier vide, GitHub fait passer le dépôt dans Jekyll, qui peut échouer sur les `{{` des commentaires JSDoc présents dans les docs du TP. Avec lui, les fichiers sont servis sans transformation.
- **Erreur fréquente en ligne** : un `import` dont la casse ne correspond pas au fichier (`./render/renderer.js` au lieu de `Renderer.js`). Ça marche sous Windows avec Live Server, mais pas sur GitHub Pages.

### Fichiers

#### `js/data/config.js` (nouveau)

```js
/**
 * Configuration centrale du jeu.
 *
 * Toutes les « valeurs magiques » (tailles, vitesses, couleurs, touches...)
 * sont rangées ici. Pour équilibrer le jeu, on ne touche qu'à ce fichier.
 *
 * Object.freeze() rend chaque objet non modifiable : c'est l'équivalent
 * d'une constante « final » en Java. Une tentative de modification
 * est simplement ignorée (ou lève une erreur en mode strict, ce qui est
 * le cas dans les modules ES).
 */

/** Taille interne du canvas, en pixels. */
export const CANVAS = Object.freeze({
  WIDTH: 800,
  HEIGHT: 600,
});

/** Couleurs. */
export const COLORS = Object.freeze({
  BACKGROUND: "#05060f",
  SHIP: "#4fc3f7",
  ENEMY: "#ef5350",
  ENEMY_TARGETED: "#ffca28",
  WORD: "#ffffff",
  WORD_TYPED: "#ffca28",
  WORD_BACKGROUND: "rgba(0, 0, 0, 0.6)",
  BULLET: "#ffca28",
  EXPLOSION: "#ff7043",
  STAR: "#ffffff",
  TITLE: "#4fc3f7",
  TEXT: "#ffffff",
  TEXT_DIM: "#9e9e9e",
  OVERLAY: "rgba(0, 0, 0, 0.6)",
  RECORD: "#ffca28",
});

/** Polices (syntaxe CSS). monospace : toutes les lettres ont la même largeur. */
export const FONTS = Object.freeze({
  WORD: "16px monospace",
  HUD: "18px monospace",
  TITLE: "bold 48px monospace",
  TEXT: "20px monospace",
});

/** Mise en page (positions et espacements de l'affichage). */
export const LAYOUT = Object.freeze({
  LINE_WIDTH: 2, // épaisseur des contours
  HUD_MARGIN: 20,
  LINE_HEIGHT: 40, // espacement des lignes des écrans de menu
  WORD_OFFSET_Y: 28, // distance entre un ennemi et son mot
  WORD_PADDING: 4, // marge autour du mot
  WORD_HEIGHT: 20, // hauteur du fond derrière le mot
});
```

#### `index.html` (nouveau)

```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ZType Spatial</title>
  <link rel="stylesheet" href="css/style.css">
</head>
<body>
  <!-- Le seul élément de la page : toute l'image du jeu est dessinée dedans -->
  <canvas id="game"></canvas>

  <!-- type="module" : active import/export. Ne marche pas en file:// (utilise Live Server) -->
  <script type="module" src="js/main.js"></script>
</body>
</html>
```

#### `css/style.css` (nouveau)

```css
/* La page entière sert de cadre noir autour du canvas */
html,
body {
  margin: 0;
  height: 100%;
  background: #000;
}

body {
  /* Flexbox : centre le canvas horizontalement et verticalement */
  display: flex;
  align-items: center;
  justify-content: center;
}

canvas {
  /* Le canvas garde sa taille interne (800 x 600, fixée en JS),
     mais il est agrandi ou réduit à l'écran sans être déformé */
  max-width: 100%;
  max-height: 100%;
  aspect-ratio: 4 / 3;
  border: 1px solid #1a237e;
}
```

#### `js/render/Renderer.js` (nouveau)

```js
import { CANVAS, LAYOUT } from "../data/config.js";

/**
 * Enveloppe le contexte 2D du canvas et offre des méthodes de dessin simples
 * (les « primitives »). Les autres classes de dessin passent toutes par ici :
 * aucune autre classe ne touche directement au contexte.
 */
export class Renderer {
  // Champ privé : le # le rend inaccessible hors de la classe (comme private en Java).
  #ctx;

  /** @param {HTMLCanvasElement} canvas */
  constructor(canvas) {
    // Taille interne du canvas (à ne pas confondre avec sa taille CSS à l'écran)
    canvas.width = CANVAS.WIDTH;
    canvas.height = CANVAS.HEIGHT;
    this.#ctx = canvas.getContext("2d");
  }

  /** Getters : s'utilisent comme des attributs (renderer.width, sans parenthèses). */
  get width() {
    return CANVAS.WIDTH;
  }

  get height() {
    return CANVAS.HEIGHT;
  }

  /** Efface tout l'écran en le remplissant d'une couleur. */
  clear(color) {
    this.fillRect(0, 0, this.width, this.height, color);
  }

  fillRect(x, y, width, height, color) {
    this.#ctx.fillStyle = color;
    this.#ctx.fillRect(x, y, width, height);
  }

  fillCircle(x, y, radius, color) {
    const ctx = this.#ctx;
    ctx.beginPath(); // commence une nouvelle forme
    ctx.arc(x, y, radius, 0, Math.PI * 2); // cercle complet : de 0 à 2π radians
    ctx.fillStyle = color;
    ctx.fill();
  }

  /**
   * Trace le contour d'un polygone fermé.
   * @param {{x: number, y: number}[]} points les sommets, dans l'ordre
   */
  strokePolygon(points, color, lineWidth = LAYOUT.LINE_WIDTH) {
    if (points.length < 2) {
      return;
    }
    const ctx = this.#ctx;
    ctx.beginPath();
    ctx.moveTo(points[0].x, points[0].y); // on pose le crayon sur le 1er sommet
    for (const point of points.slice(1)) {
      ctx.lineTo(point.x, point.y); // on trace jusqu'au sommet suivant
    }
    ctx.closePath(); // on revient au premier sommet
    ctx.strokeStyle = color;
    ctx.lineWidth = lineWidth;
    ctx.stroke();
  }

  /**
   * Écrit un texte.
   * Un objet d'options remplace la surcharge de méthode, qui n'existe pas en JS :
   * align et baseline ont des valeurs par défaut.
   */
  drawText(text, x, y, { font, color, align = "left", baseline = "middle" }) {
    const ctx = this.#ctx;
    ctx.font = font;
    ctx.fillStyle = color;
    ctx.textAlign = align;
    ctx.textBaseline = baseline;
    ctx.fillText(text, x, y);
  }

  /** Largeur en pixels d'un texte écrit avec une police donnée. */
  measureText(text, font) {
    this.#ctx.font = font;
    return this.#ctx.measureText(text).width;
  }

  /**
   * Exécute des dessins avec une transparence (0 = invisible, 1 = opaque).
   * save() et restore() garantissent que la transparence ne « déborde » pas
   * sur les dessins suivants.
   */
  withAlpha(alpha, drawFunction) {
    this.#ctx.save();
    this.#ctx.globalAlpha = alpha;
    drawFunction();
    this.#ctx.restore();
  }
}
```

#### `js/main.js` (nouveau, test temporaire)

```js
// Mission 1 : fichier de test temporaire (il sera remplacé en mission 5).
// On vérifie que le Renderer sait dessiner chacune de ses primitives.
import { Renderer } from "./render/Renderer.js";
import { COLORS, FONTS } from "./data/config.js";

const canvas = document.querySelector("#game");
const renderer = new Renderer(canvas);

// Les positions sont calculées à partir de la taille du canvas :
// pas de coordonnées « magiques » écrites en dur.
const centerX = renderer.width / 2;
const centerY = renderer.height / 2;
const size = 20;

renderer.clear(COLORS.BACKGROUND);

// Un triangle (le futur vaisseau), en bas au centre
renderer.strokePolygon(
  [
    { x: centerX, y: renderer.height - 3 * size },
    { x: centerX - size, y: renderer.height - size },
    { x: centerX + size, y: renderer.height - size },
  ],
  COLORS.SHIP,
);

// Un cercle (un futur projectile)
renderer.fillCircle(centerX, centerY + 4 * size, size / 4, COLORS.BULLET);

// Un titre centré
renderer.drawText("ZTYPE SPATIAL", centerX, centerY, {
  font: FONTS.TITLE,
  color: COLORS.TITLE,
  align: "center",
});
```

#### `.nojekyll` (nouveau)

Un fichier **vide**, à la racine du projet. Il n'a pas de contenu : sa seule présence suffit.

### Commit

```bash
git add .
git commit -m "feat: canvas et Renderer avec les primitives de dessin"
# Première fois seulement : relier ton dépôt local à GitHub
git remote add origin https://github.com/<ton-pseudo>/<nom-du-depot>.git
git branch -M main
git push -u origin main
```

Puis sur GitHub : **Settings** → **Pages** → **Source : Deploy from a branch** → `main`, `/ (root)` → **Save**. Le jeu est en ligne à `https://<ton-pseudo>.github.io/<nom-du-depot>/`.

---

## Mission 2 : La boucle de jeu

### Points clés

- **Le delta time est plafonné et jamais négatif** : `Math.max(0, ...)` puis `Math.min(..., LOOP.MAX_DELTA)`.
- **`#tick` est une fonction fléchée rangée dans un champ privé.** C'est le point le plus important de la mission : avec une méthode classique, `requestAnimationFrame(this.#tick)` appellerait la fonction sans objet, et `this` vaudrait `undefined`.
- **`GameLoop` ne sait rien du jeu** : elle appelle deux fonctions reçues en paramètre. Tu pourrais la copier dans n'importe quel autre projet.
- `TEST_SPEED` et `TEST_RADIUS` sont dans `main.js` et pas dans la config : ce sont des valeurs de **test**, qui disparaîtront avec ce fichier en mission 5.
- **Erreur fréquente** : appeler `requestAnimationFrame(this.#tick())` avec des parenthèses. Ça exécute `#tick` immédiatement et passe son résultat (`undefined`) au navigateur.

### Fichiers

#### `js/data/config.js` (sections ajoutées)

```js
/** Boucle de jeu. */
export const LOOP = Object.freeze({
  // Delta time maximum, en secondes. Évite les « téléportations »
  // quand on revient sur l'onglet après une longue pause.
  MAX_DELTA: 0.1,
});
```

#### `js/core/GameLoop.js` (nouveau)

```js
import { LOOP } from "../data/config.js";

const MS_PER_SECOND = 1000;

/**
 * La boucle de jeu. Elle ne sait rien du jeu lui-même : à chaque image,
 * elle calcule le temps écoulé (delta time) et appelle les deux fonctions
 * qu'on lui a données à la construction.
 */
export class GameLoop {
  #onUpdate;
  #onRender;
  #lastTime = 0;
  #running = false;

  /**
   * @param {(dt: number) => void} onUpdate appelée avec dt en secondes
   * @param {() => void} onRender appelée après chaque mise à jour
   */
  constructor(onUpdate, onRender) {
    this.#onUpdate = onUpdate;
    this.#onRender = onRender;
  }

  start() {
    if (this.#running) {
      return; // déjà démarrée : on ne lance pas une deuxième boucle
    }
    this.#running = true;
    this.#lastTime = performance.now();
    requestAnimationFrame(this.#tick);
  }

  stop() {
    this.#running = false;
  }

  /**
   * Un tour de boucle. C'est une fonction fléchée rangée dans un champ privé :
   * une fonction fléchée garde le « this » de la classe, même quand c'est
   * requestAnimationFrame qui l'appelle. Avec une méthode classique,
   * « this » serait undefined ici.
   *
   * @param {number} timestamp instant actuel en millisecondes, fourni par le navigateur
   */
  #tick = (timestamp) => {
    if (!this.#running) {
      return;
    }
    // Temps écoulé depuis l'image précédente, en secondes,
    // jamais négatif et plafonné à MAX_DELTA.
    const elapsed = Math.max(0, (timestamp - this.#lastTime) / MS_PER_SECOND);
    const dt = Math.min(elapsed, LOOP.MAX_DELTA);
    this.#lastTime = timestamp;

    this.#onUpdate(dt);
    this.#onRender();

    // On demande au navigateur de rappeler #tick à la prochaine image.
    requestAnimationFrame(this.#tick);
  };
}
```

#### `js/main.js` (modifié, test temporaire)

```js
// Mission 2 : test temporaire de la boucle de jeu (remplacé en mission 5).
// Un cercle tombe à vitesse constante et l'écran affiche le nombre d'images par seconde.
import { Renderer } from "./render/Renderer.js";
import { GameLoop } from "./core/GameLoop.js";
import { COLORS, FONTS, LAYOUT } from "./data/config.js";

const TEST_SPEED = 100; // pixels par seconde (valeur de test, d'où sa place ici)
const TEST_RADIUS = 10;

const renderer = new Renderer(document.querySelector("#game"));

// L'état du test : une position et la dernière valeur de dt
const ball = { x: renderer.width / 2, y: 0 };
let lastDt = 0;

function update(dt) {
  lastDt = dt;
  ball.y += TEST_SPEED * dt; // vitesse × temps = distance
  if (ball.y > renderer.height) {
    ball.y = 0; // on recommence en haut
  }
}

function render() {
  renderer.clear(COLORS.BACKGROUND);
  renderer.fillCircle(ball.x, ball.y, TEST_RADIUS, COLORS.BULLET);
  const fps = lastDt > 0 ? Math.round(1 / lastDt) : 0;
  renderer.drawText(`FPS : ${fps}`, LAYOUT.HUD_MARGIN, LAYOUT.HUD_MARGIN, {
    font: FONTS.HUD,
    color: COLORS.TEXT,
  });
}

const loop = new GameLoop(update, render);
loop.start();
```

### Commit

```bash
git add .
git commit -m "feat: boucle de jeu avec requestAnimationFrame et delta time"
git push
```

---

## Mission 3 : La classe Entity et le vaisseau

### Points clés

- **`new.target === Entity`** bloque l'instanciation directe, mais pas celle des classes filles : c'est notre « abstract ».
- **`kind` et `update` lèvent une erreur avec le nom de la classe** (`this.constructor.name`) : si tu oublies de les redéfinir dans une nouvelle entité, le message te dit exactement laquelle.
- **`math.js` exporte des fonctions, pas une classe** : elles n'ont aucun état. `moveTowards` est une fonction **pure** : elle renvoie un nouveau point sans modifier celui qu'on lui donne, ce qui la rend facile à tester.
- **Le vaisseau ne se dessine pas.** `Ship` stocke `angle` (une donnée : où pointe le canon), et c'est `WorldRenderer` qui en fait un triangle.
- **La `Map` du `WorldRenderer`** contient des fonctions fléchées, indispensables pour que `this.#drawShip` fonctionne.
- `draw` lève une erreur si un type n'a pas de dessin : mieux vaut une erreur claire qu'une entité invisible dont on ne comprend pas l'absence.

### Fichiers

#### `js/data/config.js` (sections ajoutées)

```js
/** Vaisseau du joueur. */
export const SHIP = Object.freeze({
  RADIUS: 18,
  BOTTOM_MARGIN: 50, // distance entre le vaisseau et le bas de l'écran
  TURN_SPEED: 10, // vitesse de rotation vers la cible (plus grand = plus rapide)
});

/** Formes géométriques (en attendant les vraies images). */
export const SHAPES = Object.freeze({
  SHIP_WING_ANGLE: 2.5, // angle (radians) entre le nez et chaque aile
  ENEMY_SIDES: 6, // les ennemis sont des hexagones
});

/**
 * « Enum » des types d'entités. JavaScript n'a pas d'enum :
 * un objet figé avec des chaînes fait le même travail.
 */
export const ENTITY_KIND = Object.freeze({
  SHIP: "ship",
  ENEMY: "enemy",
  BULLET: "bullet",
  EXPLOSION: "explosion",
});
```

#### `js/utils/math.js` (nouveau)

```js
/**
 * Petites fonctions mathématiques réutilisables.
 *
 * Pas de classe ici : ces fonctions n'ont aucun état à conserver.
 * En Java, on aurait écrit une classe MathUtils avec des méthodes static ;
 * en JavaScript, un module qui exporte des fonctions suffit.
 *
 * Un « point » est n'importe quel objet qui a des propriétés x et y
 * (une entité, ou un simple { x: 10, y: 20 }).
 */

/** Distance entre deux points (théorème de Pythagore). */
export function distance(a, b) {
  return Math.hypot(b.x - a.x, b.y - a.y);
}

/** Angle (en radians) de la direction qui va de « from » vers « to ». */
export function angleBetween(from, to) {
  return Math.atan2(to.y - from.y, to.x - from.x);
}

/** Nombre décimal aléatoire entre min (inclus) et max (exclu). */
export function randomBetween(min, max) {
  return min + Math.random() * (max - min);
}

/** Nombre entier aléatoire entre min et max (tous les deux inclus). */
export function randomInt(min, max) {
  return Math.floor(randomBetween(min, max + 1));
}

/** Élément aléatoire d'un tableau. */
export function randomItem(array) {
  return array[randomInt(0, array.length - 1)];
}

/** Point situé à « radius » pixels de « center », dans la direction « angle ». */
export function pointAt(center, angle, radius) {
  return {
    x: center.x + Math.cos(angle) * radius,
    y: center.y + Math.sin(angle) * radius,
  };
}

/** Sommets d'un polygone régulier (hexagone, etc.) centré sur « center ». */
export function regularPolygon(center, radius, sides) {
  const points = [];
  const step = (Math.PI * 2) / sides;
  for (let i = 0; i < sides; i++) {
    points.push(pointAt(center, i * step, radius));
  }
  return points;
}

/**
 * Calcule la nouvelle position d'un objet qui avance de « maxStep » pixels
 * vers la destination, sans la dépasser.
 * Renvoie un nouveau point : la fonction ne modifie rien (fonction « pure »).
 */
export function moveTowards(from, to, maxStep) {
  const dist = distance(from, to);
  if (dist <= maxStep) {
    return { x: to.x, y: to.y }; // on est arrivé
  }
  // On divise par la distance pour obtenir une direction de longueur 1,
  // puis on la multiplie par le pas.
  return {
    x: from.x + ((to.x - from.x) / dist) * maxStep,
    y: from.y + ((to.y - from.y) / dist) * maxStep,
  };
}
```

#### `js/entities/Entity.js` (nouveau)

```js
/**
 * Classe de base de tous les objets du monde (vaisseau, ennemis, projectiles...).
 *
 * Elle est « abstraite » : JavaScript n'a pas de mot-clé abstract, alors on
 * empêche à la main de l'instancier directement, et les méthodes que les
 * classes filles doivent redéfinir lèvent une erreur.
 *
 * Une entité ne sait PAS se dessiner : c'est le rôle de la couche render.
 */
export class Entity {
  /**
   * @param {number} x position horizontale du centre, en pixels
   * @param {number} y position verticale du centre, en pixels
   * @param {number} radius rayon, utilisé pour les collisions
   */
  constructor(x, y, radius) {
    // new.target contient la classe réellement instanciée avec « new ».
    // Si c'est Entity elle-même, on refuse.
    if (new.target === Entity) {
      throw new TypeError("Entity est abstraite : instancie une classe fille.");
    }
    this.x = x;
    this.y = y;
    this.radius = radius;
    // Au lieu de supprimer une entité en plein parcours de tableau,
    // on la marque comme morte, et on fait le ménage en fin d'image.
    this.alive = true;
  }

  /**
   * Type de l'entité (une valeur de ENTITY_KIND). Le render s'en sert
   * pour choisir comment la dessiner. « Abstrait » : à redéfinir.
   * @returns {string}
   */
  get kind() {
    throw new Error(`${this.constructor.name} doit redéfinir le getter kind.`);
  }

  /**
   * Met à jour l'entité. « Abstrait » : à redéfinir.
   * @param {number} dt temps écoulé depuis l'image précédente, en secondes
   */
  update(dt) {
    throw new Error(`${this.constructor.name} doit redéfinir update(dt).`);
  }

  /** Marque l'entité comme détruite : elle sera retirée en fin d'image. */
  destroy() {
    this.alive = false;
  }
}
```

#### `js/entities/Ship.js` (nouveau)

```js
import { Entity } from "./Entity.js";
import { ENTITY_KIND, SHIP } from "../data/config.js";
import { angleBetween } from "../utils/math.js";

/** Angle de départ : le vaisseau pointe vers le haut (-90°, soit -π/2 radians). */
const UP = -Math.PI / 2;

/**
 * Le vaisseau du joueur. Il reste immobile en bas de l'écran
 * et pivote vers l'ennemi qu'il vise.
 */
export class Ship extends Entity {
  constructor(x, y) {
    super(x, y, SHIP.RADIUS); // appelle le constructeur d'Entity, comme en Java
    this.angle = UP; // direction actuelle du nez du vaisseau
    this.targetAngle = UP; // direction vers laquelle il est en train de tourner
  }

  get kind() {
    return ENTITY_KIND.SHIP;
  }

  /** Demande au vaisseau de pivoter vers une cible (tout objet avec x et y). */
  aimAt(target) {
    this.targetAngle = angleBetween(this, target);
  }

  /** Rotation progressive : à chaque image, on comble une partie de l'écart. */
  update(dt) {
    const gap = this.targetAngle - this.angle;
    const ratio = Math.min(1, SHIP.TURN_SPEED * dt); // jamais plus de 100 % de l'écart
    this.angle += gap * ratio;
  }
}
```

#### `js/render/WorldRenderer.js` (nouveau)

```js
import { COLORS, ENTITY_KIND, SHAPES } from "../data/config.js";
import { pointAt } from "../utils/math.js";

/**
 * Dessine les entités du monde. Il les LIT mais ne les modifie jamais.
 *
 * Une Map associe chaque type d'entité (kind) à sa méthode de dessin :
 * pour dessiner un nouveau type d'entité, on ajoute une ligne dans la Map
 * et une méthode, sans toucher à draw().
 */
export class WorldRenderer {
  #drawers = new Map([
    [ENTITY_KIND.SHIP, (renderer, ship) => this.#drawShip(renderer, ship)],
  ]);

  /**
   * @param {import("./Renderer.js").Renderer} renderer
   * @param {import("../entities/Entity.js").Entity[]} entities
   * @param {object | null} target l'ennemi verrouillé, mis en évidence
   */
  draw(renderer, entities, target) {
    for (const entity of entities) {
      const drawer = this.#drawers.get(entity.kind);
      if (drawer === undefined) {
        throw new Error(`Aucun dessin prévu pour le type « ${entity.kind} ».`);
      }
      drawer(renderer, entity, target);
    }
  }

  /** Un triangle dont le nez pointe dans la direction de ship.angle. */
  #drawShip(renderer, ship) {
    const nose = pointAt(ship, ship.angle, ship.radius);
    const leftWing = pointAt(ship, ship.angle + SHAPES.SHIP_WING_ANGLE, ship.radius);
    const rightWing = pointAt(ship, ship.angle - SHAPES.SHIP_WING_ANGLE, ship.radius);
    renderer.strokePolygon([nose, leftWing, rightWing], COLORS.SHIP);
  }
}
```

#### `js/main.js` (modifié, test temporaire)

```js
// Mission 3 : test temporaire (remplacé en mission 5).
// Le vaisseau suit du regard un point qui se balance de gauche à droite.
import { Renderer } from "./render/Renderer.js";
import { WorldRenderer } from "./render/WorldRenderer.js";
import { GameLoop } from "./core/GameLoop.js";
import { Ship } from "./entities/Ship.js";
import { Entity } from "./entities/Entity.js";
import { CANVAS, COLORS, SHIP } from "./data/config.js";

const SWING = 300; // amplitude du balancement, en pixels (valeur de test)

const renderer = new Renderer(document.querySelector("#game"));
const world = new WorldRenderer();
const ship = new Ship(CANVAS.WIDTH / 2, CANVAS.HEIGHT - SHIP.BOTTOM_MARGIN);
let time = 0;

// Vérifie que la classe abstraite refuse d'être instanciée
try {
  new Entity(0, 0, 0);
} catch (error) {
  console.log("OK, Entity est bien abstraite :", error.message);
}

function update(dt) {
  time += dt;
  ship.aimAt({ x: CANVAS.WIDTH / 2 + Math.sin(time) * SWING, y: 0 });
  ship.update(dt);
}

function render() {
  renderer.clear(COLORS.BACKGROUND);
  world.draw(renderer, [ship], null);
}

new GameLoop(update, render).start();
```

### Commit

```bash
git add .
git commit -m "feat: classe Entity, vaisseau et WorldRenderer"
git push
```

---

## Mission 4 : Les ennemis et leurs mots

### Points clés

- **Une seule source de vérité** : l'ennemi ne stocke que `typedCount`. `typedPart` et `remainingPart` sont recalculés à la demande par des getters : ils ne peuvent jamais être incohérents.
- **`typeLetter` commence par une « garde »** (`if (...) return false;`) : le cas normal n'est pas noyé dans des `if/else` imbriqués.
- **Le mot est écrit en deux morceaux**, de deux couleurs, à partir du même bord gauche. La police `monospace` évite que le mot bouge quand les couleurs changent.
- **Ajouter le dessin de l'ennemi n'a demandé qu'une ligne dans la `Map`** (et les méthodes de dessin) : `draw()` n'a pas changé. C'est la règle d'extensibilité en action.
- Dans le test, `typedCount = 2` est écrit à la main : c'est acceptable dans un fichier de test, jamais dans le jeu.
- **On ne teste que la logique pure** : `Enemy` aujourd'hui, puis `WordPicker`, `TargetingSystem` et `ScoreSystem`. Aucun de ces fichiers n'utilise le canvas ou le DOM, donc Node.js peut les charger tels quels. C'est la preuve concrète que la séparation logique / affichage valait le coup.
- **`"type": "module"` dans `package.json`** permet à Node.js de lire les `import` / `export`, comme le navigateur.
- **`beforeEach`** recrée un objet neuf avant chaque test : les tests sont indépendants les uns des autres, comme avec `@BeforeEach` en JUnit.
- **Le test du delta time** compare une image d'une seconde et soixante images de 1/60 s : il vérifie l'exigence « même vitesse quel que soit le nombre d'images par seconde ». `toBeCloseTo` tolère les petites erreurs d'arrondi des nombres décimaux.

### Fichiers

#### `js/data/config.js` (sections ajoutées)

```js
/** Ennemis. Les vitesses sont en pixels par seconde. */
export const ENEMY = Object.freeze({
  RADIUS: 14,
  SPEED_MIN: 25,
  SPEED_MAX: 50,
  SPAWN_Y: -20, // les ennemis apparaissent juste au-dessus de l'écran
});
```

#### `js/data/words.js` (nouveau)

```js
/**
 * Liste des mots du jeu : en français, en minuscules, sans accents
 * ni caractères spéciaux (on ne peut taper que de a à z).
 *
 * Les premières lettres sont variées : comme deux ennemis à l'écran
 * ne peuvent pas commencer par la même lettre, plus il y a de lettres
 * différentes, plus il peut y avoir d'ennemis en même temps.
 */
export const WORDS = Object.freeze([
  // a
  "astre", "asteroide", "alien", "antenne", "atome", "aurore", "abri", "amarrage",
  // b
  "bouclier", "balise", "base", "bombe", "boussole", "bulle",
  // c
  "comete", "cratere", "cosmos", "capsule", "canon", "cible", "combat",
  // d
  "drone", "danger", "debris", "distance", "duel", "dune",
  // e
  "etoile", "eclipse", "espace", "equipage", "energie", "epave",
  // f
  "fusee", "flotte", "faisceau", "foudre", "fuite", "frontiere",
  // g
  "galaxie", "gravite", "glace", "geante", "gaz", "garde",
  // h
  "hangar", "horizon", "hublot", "halo", "heros",
  // i
  "invasion", "ion", "impact", "infini", "interstellaire",
  // j
  "jupiter", "jet", "jauge", "jumelles",
  // k
  "kilometre", "kerosene", "krypton",
  // l
  "lune", "laser", "lumiere", "lanceur", "lointain",
  // m
  "mars", "meteore", "mission", "module", "missile", "mercure",
  // n
  "nebuleuse", "neptune", "navette", "noyau", "nova",
  // o
  "ovni", "oxygene", "onde", "obscur", "ombre",
  // p
  "planete", "pilote", "plasma", "pulsar", "propulseur", "poussiere",
  // q
  "quasar", "quartier", "quete",
  // r
  "radar", "robot", "rayon", "reacteur", "rocher", "retour",
  // s
  "soleil", "saturne", "sonde", "station", "signal", "silence", "satellite",
  // t
  "terre", "tempete", "torpille", "trou", "titan", "tir",
  // u
  "univers", "uranus", "urgence", "unite",
  // v
  "venus", "vaisseau", "vide", "vitesse", "vortex", "vague",
  // w
  "wagon", "watt", "western",
  // x
  "xenon", "xylophone",
  // y
  "yeux", "yoyo", "yacht",
  // z
  "zenith", "zone", "zero", "zodiaque",
]);
```

#### `js/entities/Enemy.js` (nouveau)

```js
import { Entity } from "./Entity.js";
import { ENEMY, ENTITY_KIND } from "../data/config.js";
import { moveTowards } from "../utils/math.js";

/**
 * Un ennemi : il porte un mot et descend vers le vaisseau.
 * Il sait quelles lettres ont déjà été tapées, mais pas comment il est dessiné.
 */
export class Enemy extends Entity {
  /**
   * Un seul paramètre « objet d'options » plutôt que six paramètres :
   * l'appel est plus lisible (new Enemy({ word: "lune", ... })) et l'ordre
   * n'a pas d'importance. C'est aussi une alternative à la surcharge.
   *
   * @param {{x: number, y: number, word: string, speed: number,
   *          targetX: number, targetY: number}} options
   */
  constructor({ x, y, word, speed, targetX, targetY }) {
    super(x, y, ENEMY.RADIUS);
    this.word = word;
    this.speed = speed; // pixels par seconde
    this.targetX = targetX; // point vers lequel l'ennemi descend
    this.targetY = targetY;
    this.typedCount = 0; // nombre de lettres déjà tapées
  }

  get kind() {
    return ENTITY_KIND.ENEMY;
  }

  get firstLetter() {
    return this.word[0];
  }

  /** Partie du mot déjà tapée (ex. "pla" pour "planete" après 3 lettres). */
  get typedPart() {
    return this.word.slice(0, this.typedCount);
  }

  /** Partie du mot qui reste à taper (ex. "nete"). */
  get remainingPart() {
    return this.word.slice(this.typedCount);
  }

  /** Prochaine lettre attendue (undefined si le mot est terminé). */
  expectedLetter() {
    return this.word[this.typedCount];
  }

  isWordComplete() {
    return this.typedCount >= this.word.length;
  }

  /**
   * Essaie de taper une lettre sur ce mot.
   * @returns {boolean} true si c'était la bonne lettre (le mot avance)
   */
  typeLetter(letter) {
    if (this.isWordComplete() || letter !== this.expectedLetter()) {
      return false;
    }
    this.typedCount++;
    return true;
  }

  /** Avance vers la cible à vitesse constante, quel que soit le nombre d'images par seconde. */
  update(dt) {
    const target = { x: this.targetX, y: this.targetY };
    const next = moveTowards(this, target, this.speed * dt);
    this.x = next.x;
    this.y = next.y;
  }
}
```

#### `js/render/WorldRenderer.js` (modifié)

```js
import { COLORS, ENTITY_KIND, FONTS, LAYOUT, SHAPES } from "../data/config.js";
import { pointAt, regularPolygon } from "../utils/math.js";

/**
 * Dessine les entités du monde. Il les LIT mais ne les modifie jamais.
 *
 * Une Map associe chaque type d'entité (kind) à sa méthode de dessin :
 * pour dessiner un nouveau type d'entité, on ajoute une ligne dans la Map
 * et une méthode, sans toucher à draw().
 */
export class WorldRenderer {
  #drawers = new Map([
    [ENTITY_KIND.SHIP, (renderer, ship) => this.#drawShip(renderer, ship)],
    [ENTITY_KIND.ENEMY, (renderer, enemy, target) => this.#drawEnemy(renderer, enemy, enemy === target)],
  ]);

  /**
   * @param {import("./Renderer.js").Renderer} renderer
   * @param {import("../entities/Entity.js").Entity[]} entities
   * @param {object | null} target l'ennemi verrouillé, mis en évidence
   */
  draw(renderer, entities, target) {
    for (const entity of entities) {
      const drawer = this.#drawers.get(entity.kind);
      if (drawer === undefined) {
        throw new Error(`Aucun dessin prévu pour le type « ${entity.kind} ».`);
      }
      drawer(renderer, entity, target);
    }
  }

  /** Un triangle dont le nez pointe dans la direction de ship.angle. */
  #drawShip(renderer, ship) {
    const nose = pointAt(ship, ship.angle, ship.radius);
    const leftWing = pointAt(ship, ship.angle + SHAPES.SHIP_WING_ANGLE, ship.radius);
    const rightWing = pointAt(ship, ship.angle - SHAPES.SHIP_WING_ANGLE, ship.radius);
    renderer.strokePolygon([nose, leftWing, rightWing], COLORS.SHIP);
  }

  /** Un hexagone, puis son mot en dessous. */
  #drawEnemy(renderer, enemy, isTarget) {
    const color = isTarget ? COLORS.ENEMY_TARGETED : COLORS.ENEMY;
    renderer.strokePolygon(regularPolygon(enemy, enemy.radius, SHAPES.ENEMY_SIDES), color);
    this.#drawWord(renderer, enemy);
  }

  /** Le mot, centré sous l'ennemi : la partie tapée en couleur, le reste en blanc. */
  #drawWord(renderer, enemy) {
    const font = FONTS.WORD;
    const width = renderer.measureText(enemy.word, font);
    const left = enemy.x - width / 2;
    const y = enemy.y + LAYOUT.WORD_OFFSET_Y;
    const padding = LAYOUT.WORD_PADDING;

    // Fond sombre pour que le mot reste lisible
    renderer.fillRect(
      left - padding,
      y - LAYOUT.WORD_HEIGHT / 2,
      width + padding * 2,
      LAYOUT.WORD_HEIGHT,
      COLORS.WORD_BACKGROUND,
    );
    renderer.drawText(enemy.typedPart, left, y, { font, color: COLORS.WORD_TYPED });
    const typedWidth = renderer.measureText(enemy.typedPart, font);
    renderer.drawText(enemy.remainingPart, left + typedWidth, y, { font, color: COLORS.WORD });
  }
}
```

#### `js/main.js` (modifié, test temporaire)

```js
// Mission 4 : test temporaire (remplacé en mission 5).
// Trois ennemis descendent vers le vaisseau. Le premier est « verrouillé »
// et ses deux premières lettres sont marquées comme tapées.
import { Renderer } from "./render/Renderer.js";
import { WorldRenderer } from "./render/WorldRenderer.js";
import { GameLoop } from "./core/GameLoop.js";
import { Ship } from "./entities/Ship.js";
import { Enemy } from "./entities/Enemy.js";
import { WORDS } from "./data/words.js";
import { CANVAS, COLORS, ENEMY, SHIP } from "./data/config.js";

const renderer = new Renderer(document.querySelector("#game"));
const world = new WorldRenderer();
const ship = new Ship(CANVAS.WIDTH / 2, CANVAS.HEIGHT - SHIP.BOTTOM_MARGIN);

// Trois ennemis répartis sur la largeur. On prend un mot tous les 10 dans la liste
// pour avoir trois premières lettres différentes.
const enemies = [1, 2, 3].map(
  (slot, index) =>
    new Enemy({
      x: (CANVAS.WIDTH / 4) * slot,
      y: ENEMY.SPAWN_Y,
      word: WORDS[index * 10],
      speed: ENEMY.SPEED_MAX,
      targetX: ship.x,
      targetY: ship.y,
    }),
);
enemies[0].typedCount = 2; // test : les 2 premières lettres doivent apparaître en jaune

function update(dt) {
  for (const enemy of enemies) {
    enemy.update(dt);
  }
}

function render() {
  renderer.clear(COLORS.BACKGROUND);
  world.draw(renderer, [ship, ...enemies], enemies[0]);
}

new GameLoop(update, render).start();
```

#### `package.json` (nouveau)

```json
{
  "name": "ztype-spatial",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "scripts": {
    "test": "vitest",
    "test:run": "vitest run"
  },
  "devDependencies": {
    "vitest": "^5.1.2"
  }
}
```

> La version de Vitest peut être plus récente au moment où tu fais le TP : `npm install --save-dev vitest` installe la dernière. Vitest 5 demande Node.js 22.12 ou plus.

#### `.gitignore` (nouveau)

```
node_modules/
```

#### `tests/Enemy.test.js` (nouveau)

```js
import { describe, it, expect, beforeEach } from "vitest";
import { Enemy } from "../js/entities/Enemy.js";

// Petite fonction utilitaire pour créer un ennemi de test
function createEnemy(word) {
  return new Enemy({ x: 0, y: 0, word, speed: 10, targetX: 0, targetY: 100 });
}

describe("Enemy", () => {
  let enemy;

  // Équivalent de @BeforeEach en JUnit : exécuté avant chaque test
  beforeEach(() => {
    enemy = createEnemy("lune");
  });

  it("attend la première lettre au départ", () => {
    expect(enemy.expectedLetter()).toBe("l");
    expect(enemy.typedPart).toBe("");
    expect(enemy.remainingPart).toBe("lune");
  });

  it("avance quand on tape la bonne lettre", () => {
    expect(enemy.typeLetter("l")).toBe(true);
    expect(enemy.typedPart).toBe("l");
    expect(enemy.remainingPart).toBe("une");
  });

  it("refuse une mauvaise lettre sans avancer", () => {
    expect(enemy.typeLetter("x")).toBe(false);
    expect(enemy.typedCount).toBe(0);
  });

  it("sait quand le mot est terminé", () => {
    for (const letter of "lune") {
      enemy.typeLetter(letter);
    }
    expect(enemy.isWordComplete()).toBe(true);
    expect(enemy.typeLetter("e")).toBe(false); // plus rien à taper
  });

  it("se déplace à la même vitesse quel que soit le découpage du temps", () => {
    const fast = createEnemy("a");
    const slow = createEnemy("b");
    fast.update(1); // une seule grosse image d'une seconde
    for (let i = 0; i < 60; i++) {
      slow.update(1 / 60); // soixante petites images
    }
    expect(slow.y).toBeCloseTo(fast.y); // toBeCloseTo : tolère les erreurs d'arrondi
  });
});
```

### Commit

```bash
git add js
git commit -m "feat: ennemis avec un mot, dessinés en hexagone"
git add .
git commit -m "test: installation de Vitest et tests de Enemy"
git push
```

`npm run test:run` doit afficher 5 tests verts.

---

## Mission 5 : Le clavier et les états du jeu

### Points clés

- **`main.js` est définitif** : trois lignes. Tout le reste est assemblé par `Game`.
- **`InputManager` ne décide rien** : il filtre et range. Qui fait quoi avec la touche, c'est l'affaire de l'état courant.
- **`normalizeKey` teste les touches spéciales avant de passer en minuscules**, sinon `"Enter"` deviendrait `"enter"`.
- **`StateMachine.render` dessine toute la pile**, mais `handleKey` et `update` ne vont qu'au dessus. Tu ne le vois pas encore, mais c'est ce qui rendra la pause triviale en mission 11.
- **`State.update` ne fait rien par défaut** : le menu et la pause n'ont rien à mettre à jour, inutile de les forcer à écrire une méthode vide. En revanche, `handleKey` et `render` sont obligatoires.
- **Les champs des états sont initialisés directement** (`#screens = new ScreenRenderer();`) : pas besoin de réécrire le constructeur.
- **Erreur fréquente** : ne pas filtrer `event.repeat`. Maintenir une touche enfoncée taperait alors la même lettre 30 fois par seconde.

### Fichiers

#### `js/data/config.js` (sections ajoutées)

```js
/** Touches spéciales (valeurs de event.key). */
export const KEYS = Object.freeze({
  START: "Enter",
  PAUSE: "Escape", // pas "p" : c'est une lettre des mots !
  BACK: "Escape",
  QUIT: "q", // seulement dans l'écran de pause
});
```

#### `js/core/InputManager.js` (nouveau)

```js
import { KEYS } from "../data/config.js";

const LETTER_PATTERN = /^[a-z]$/; // expression régulière : une seule lettre de a à z

// Touches spéciales acceptées : celles de KEYS qui ne sont pas une lettre ("Enter", "Escape")
const SPECIAL_KEYS = new Set(Object.values(KEYS).filter((key) => key.length > 1));

/** true si la touche (déjà normalisée) est une lettre de a à z. */
export function isLetter(key) {
  return LETTER_PATTERN.test(key);
}

/**
 * Transforme event.key en touche utilisable par le jeu, ou null si on l'ignore.
 * Les majuscules (Verr. Maj) deviennent des minuscules.
 */
function normalizeKey(key) {
  if (SPECIAL_KEYS.has(key)) {
    return key;
  }
  const lower = key.toLowerCase();
  return isLetter(lower) ? lower : null;
}

/**
 * Écoute le clavier et range les touches dans une file d'attente.
 * Le jeu vide cette file au début de chaque image (consumeKeys) :
 * ainsi, toute la logique se déroule dans la boucle, dans un ordre prévisible.
 */
export class InputManager {
  #pendingKeys = [];

  constructor() {
    window.addEventListener("keydown", this.#onKeyDown);
  }

  /** Renvoie les touches tapées depuis le dernier appel, et vide la file. */
  consumeKeys() {
    const keys = this.#pendingKeys;
    this.#pendingKeys = [];
    return keys;
  }

  /** Fonction fléchée : « this » reste l'InputManager quand le navigateur l'appelle. */
  #onKeyDown = (event) => {
    // Touche maintenue enfoncée, ou raccourci (Ctrl+R...) : on ignore
    if (event.repeat || event.ctrlKey || event.metaKey || event.altKey) {
      return;
    }
    const key = normalizeKey(event.key);
    if (key === null) {
      return;
    }
    event.preventDefault(); // évite les comportements du navigateur (recherche rapide...)
    this.#pendingKeys.push(key);
  };
}
```

#### `js/core/StateMachine.js` (nouveau)

```js
/**
 * Gère les états du jeu (menu, en jeu, pause, game over) sous forme de PILE.
 *
 * - change(state) : remplace toute la pile (menu → jeu)
 * - push(state)   : empile par-dessus (jeu → pause)
 * - pop()         : retire l'état du dessus (pause → retour au jeu)
 *
 * Seul l'état du dessus reçoit les touches et est mis à jour,
 * mais TOUS sont dessinés, de bas en haut : la pause s'affiche
 * par-dessus le jeu figé.
 */
export class StateMachine {
  #stack = [];

  /** L'état du dessus de la pile (null si la pile est vide). */
  get current() {
    // at(-1) : dernier élément du tableau. ?? : valeur de repli si undefined.
    return this.#stack.at(-1) ?? null;
  }

  change(state) {
    while (this.#stack.length > 0) {
      this.#stack.pop().exit();
    }
    this.push(state);
  }

  push(state) {
    this.#stack.push(state);
    state.enter();
  }

  pop() {
    const state = this.#stack.pop();
    // ?. : n'appelle exit() que si state n'est pas undefined
    state?.exit();
  }

  handleKey(key) {
    this.current?.handleKey(key);
  }

  update(dt) {
    this.current?.update(dt);
  }

  render(renderer) {
    for (const state of this.#stack) {
      state.render(renderer);
    }
  }
}
```

#### `js/core/Game.js` (nouveau)

```js
import { GameLoop } from "./GameLoop.js";
import { InputManager } from "./InputManager.js";
import { StateMachine } from "./StateMachine.js";
import { Renderer } from "../render/Renderer.js";
import { MenuState } from "../states/MenuState.js";
import { COLORS } from "../data/config.js";

/**
 * Le chef d'orchestre : il crée les grands objets, les relie,
 * et à chaque image distribue le travail à l'état courant.
 * Il ne contient aucune règle du jeu.
 */
export class Game {
  #loop;

  /** @param {HTMLCanvasElement} canvas */
  constructor(canvas) {
    // Ces objets sont publics : les états en ont besoin (this.game.states, etc.)
    this.renderer = new Renderer(canvas);
    this.input = new InputManager();
    this.states = new StateMachine();
    // Fonctions fléchées : « this » reste le Game quand la boucle les appelle
    this.#loop = new GameLoop(
      (dt) => this.#update(dt),
      () => this.#render(),
    );
  }

  start() {
    this.states.change(new MenuState(this));
    this.#loop.start();
  }

  #update(dt) {
    for (const key of this.input.consumeKeys()) {
      this.states.handleKey(key);
    }
    this.states.update(dt);
  }

  #render() {
    this.renderer.clear(COLORS.BACKGROUND);
    this.states.render(this.renderer);
  }
}
```

#### `js/states/State.js` (nouveau)

```js
/**
 * Classe de base de tous les états (écrans) du jeu.
 *
 * Elle joue le rôle d'une classe abstraite / d'une interface Java :
 * elle définit le contrat que chaque état doit respecter.
 *  - enter() / exit() : appelées quand l'état arrive / quitte la pile (facultatives)
 *  - update(dt)       : facultative (beaucoup d'écrans n'ont rien à mettre à jour)
 *  - handleKey(key)   : OBLIGATOIRE
 *  - render(renderer) : OBLIGATOIRE
 */
export class State {
  /** @param {import("../core/Game.js").Game} game */
  constructor(game) {
    if (new.target === State) {
      throw new TypeError("State est abstraite : instancie une classe fille.");
    }
    // Pas de « protected » en JS : game est public, mais réservé aux classes filles.
    this.game = game;
  }

  enter() {}

  exit() {}

  update(dt) {}

  handleKey(key) {
    throw new Error(`${this.constructor.name} doit redéfinir handleKey (touche : ${key}).`);
  }

  render(renderer) {
    throw new Error(`${this.constructor.name} doit redéfinir render(renderer).`);
  }
}
```

#### `js/states/MenuState.js` (nouveau)

```js
import { State } from "./State.js";
import { PlayState } from "./PlayState.js";
import { ScreenRenderer } from "../render/ScreenRenderer.js";
import { KEYS } from "../data/config.js";

/** Écran d'accueil : titre, meilleur score, « Appuie sur Entrée ». */
export class MenuState extends State {
  #screens = new ScreenRenderer();
  #bestScore = 0; // sera lu depuis la sauvegarde en mission 12

  handleKey(key) {
    if (key === KEYS.START) {
      this.game.states.change(new PlayState(this.game));
    }
  }

  render(renderer) {
    this.#screens.drawMenu(renderer, this.#bestScore);
  }
}
```

#### `js/states/PlayState.js` (nouveau)

```js
import { State } from "./State.js";
import { Ship } from "../entities/Ship.js";
import { WorldRenderer } from "../render/WorldRenderer.js";
import { CANVAS, SHIP } from "../data/config.js";

/**
 * L'écran de jeu, version provisoire (mission 5) :
 * il affiche seulement le vaisseau et écrit les touches reçues dans la console.
 * En mission 6, le vaisseau partira dans GameSession.
 */
export class PlayState extends State {
  #ship = new Ship(CANVAS.WIDTH / 2, CANVAS.HEIGHT - SHIP.BOTTOM_MARGIN);
  #world = new WorldRenderer();

  handleKey(key) {
    console.log("Touche reçue par PlayState :", key);
  }

  update(dt) {
    this.#ship.update(dt);
  }

  render(renderer) {
    this.#world.draw(renderer, [this.#ship], null);
  }
}
```

#### `js/render/ScreenRenderer.js` (nouveau)

```js
import { COLORS, FONTS, LAYOUT } from "../data/config.js";

/**
 * Dessine les écrans « pleins » : menu, pause, game over.
 * Chaque écran est une liste de lignes centrées.
 */
export class ScreenRenderer {
  drawMenu(renderer, bestScore) {
    this.#drawCenteredLines(renderer, [
      { text: "ZTYPE SPATIAL", font: FONTS.TITLE, color: COLORS.TITLE },
      { text: "Une flotte extraterrestre envahit le système solaire.", font: FONTS.TEXT, color: COLORS.TEXT_DIM },
      { text: "", font: FONTS.TEXT, color: COLORS.TEXT },
      { text: "Appuie sur Entrée pour jouer", font: FONTS.TEXT, color: COLORS.TEXT },
      { text: `Meilleur score : ${bestScore}`, font: FONTS.TEXT, color: COLORS.RECORD },
      { text: "Tape les mots pour détruire les ennemis · Échap : pause", font: FONTS.HUD, color: COLORS.TEXT_DIM },
    ]);
  }

  /**
   * Écrit des lignes centrées horizontalement, le bloc étant centré verticalement.
   * @param {{text: string, font: string, color: string}[]} lines
   */
  #drawCenteredLines(renderer, lines) {
    const centerX = renderer.width / 2;
    const blockHeight = (lines.length - 1) * LAYOUT.LINE_HEIGHT;
    const firstY = renderer.height / 2 - blockHeight / 2;
    lines.forEach((line, index) => {
      renderer.drawText(line.text, centerX, firstY + index * LAYOUT.LINE_HEIGHT, {
        font: line.font,
        color: line.color,
        align: "center",
      });
    });
  }
}
```

#### `js/main.js` (modifié)

```js
// Point d'entrée de l'application : le seul fichier chargé par index.html.
// Son unique rôle : trouver le canvas, créer le jeu et le démarrer.
import { Game } from "./core/Game.js";

const canvas = document.querySelector("#game");
const game = new Game(canvas);
game.start();
```

### Commit

```bash
git add .
git commit -m "feat: machine à états, clavier, menu et écran de jeu"
git push
```

---

## Mission 6 : La partie et l'apparition des ennemis

### Points clés

- **`GameSession` assemble toute la chaîne en une ligne** : `new SpawnSystem(new EnemyFactory(new WordPicker(WORDS)))`. Chaque objet reçoit son outil au lieu de le créer : c'est de l'injection de dépendances, et c'est ce qui permettra de tester `EnemyFactory` avec une fausse liste de mots.
- **Le registre `ENEMY_TYPES`** est la seule chose à modifier pour ajouter un type d'ennemi en V3.
- **`create` renvoie `null` quand aucun mot n'est libre**, et le `SpawnSystem` s'en accommode : l'apparition est reportée au prochain tour du minuteur.
- **Le minuteur utilise `dt`**, pas `setTimeout` : il s'arrêtera tout seul pendant la pause.
- **`entities` est un getter** qui fabrique un nouveau tableau à chaque appel. C'est un peu de travail en plus, mais 10 ou 20 entités, ce n'est rien pour un navigateur, et le code reste simple.
- La destination passée à la fabrique est `session.ship` : n'importe quel objet avec `x` et `y` fait l'affaire (le « duck typing »).
- **`WordPicker` se teste avec une fausse liste** (`["lune", "laser", "mars"]`) grâce à l'injection : la règle est vérifiée sans dépendre de la vraie liste.
- **Un test aléatoire se répète** (50 tirages dans `WordPicker`) pour réduire le risque qu'il passe par chance.

### Fichiers

#### `js/data/config.js` (sections ajoutées)

```js
/** Joueur. */
export const PLAYER = Object.freeze({
  LIVES: 3,
});

/** Apparition des ennemis. */
export const SPAWN = Object.freeze({
  FIRST_DELAY: 1, // secondes avant le premier ennemi
  INTERVAL: 2, // secondes entre deux apparitions
  MAX_ENEMIES: 6, // nombre maximum d'ennemis à l'écran
  MARGIN_X: 80, // pas d'apparition trop près des bords
  ENEMY_TYPE: "basic", // type d'ennemi créé par la fabrique (V1 : un seul)
});
```

#### `js/factories/EnemyFactory.js` (nouveau)

```js
import { Enemy } from "../entities/Enemy.js";
import { CANVAS, ENEMY, SPAWN } from "../data/config.js";
import { randomBetween } from "../utils/math.js";

/**
 * Registre des types d'ennemis : nom du type → classe.
 * En V3, ajouter un ennemi rapide = créer la classe FastEnemy
 * et ajouter UNE ligne ici : fast: FastEnemy.
 */
const ENEMY_TYPES = Object.freeze({
  basic: Enemy,
});

/**
 * Fabrique d'ennemis (pattern Factory) : le reste du jeu demande
 * « un ennemi de tel type » sans savoir quelle classe instancier
 * ni comment choisir son mot, sa position et sa vitesse.
 */
export class EnemyFactory {
  #wordPicker;

  /** @param {import("../systems/WordPicker.js").WordPicker} wordPicker */
  constructor(wordPicker) {
    this.#wordPicker = wordPicker;
  }

  /**
   * @param {string} type clé du registre ENEMY_TYPES (ex. "basic")
   * @param {Set<string>} excludedLetters premières lettres déjà prises
   * @param {{x: number, y: number}} destination point vers lequel l'ennemi descendra
   * @returns {Enemy | null} null si aucun mot n'est disponible
   */
  create(type, excludedLetters, destination) {
    const EnemyClass = ENEMY_TYPES[type];
    if (EnemyClass === undefined) {
      throw new Error(`Type d'ennemi inconnu : ${type}`);
    }
    const word = this.#wordPicker.pick(excludedLetters);
    if (word === null) {
      return null;
    }
    // En JS, une classe est une valeur comme une autre : on peut la ranger
    // dans une variable puis faire « new » dessus.
    return new EnemyClass({
      x: randomBetween(SPAWN.MARGIN_X, CANVAS.WIDTH - SPAWN.MARGIN_X),
      y: ENEMY.SPAWN_Y,
      word,
      speed: randomBetween(ENEMY.SPEED_MIN, ENEMY.SPEED_MAX),
      targetX: destination.x,
      targetY: destination.y,
    });
  }
}
```

#### `js/systems/WordPicker.js` (nouveau)

```js
import { randomItem } from "../utils/math.js";

/**
 * Choisit les mots des ennemis.
 * Garantit la règle : deux ennemis à l'écran ne commencent jamais par la même lettre.
 */
export class WordPicker {
  #words;

  /** @param {readonly string[]} words la liste de mots disponibles */
  constructor(words) {
    this.#words = words;
  }

  /**
   * Renvoie un mot au hasard dont la première lettre n'est pas déjà prise.
   * @param {Set<string>} excludedLetters premières lettres déjà utilisées à l'écran
   * @returns {string | null} null si aucun mot ne convient
   */
  pick(excludedLetters) {
    const candidates = this.#words.filter((word) => !excludedLetters.has(word[0]));
    if (candidates.length === 0) {
      return null;
    }
    return randomItem(candidates);
  }
}
```

#### `js/systems/SpawnSystem.js` (nouveau)

```js
import { SPAWN } from "../data/config.js";

/**
 * Fait apparaître les ennemis à intervalle régulier.
 * C'est un simple minuteur : il décompte le temps avec dt.
 * (En V2, il sera remplacé par un système de vagues.)
 */
export class SpawnSystem {
  #factory;
  #timer; // secondes restantes avant la prochaine apparition

  /** @param {import("../factories/EnemyFactory.js").EnemyFactory} factory */
  constructor(factory) {
    this.#factory = factory;
    this.#timer = SPAWN.FIRST_DELAY;
  }

  /**
   * @param {number} dt
   * @param {import("../core/GameSession.js").GameSession} session
   */
  update(dt, session) {
    this.#timer -= dt;
    if (this.#timer > 0) {
      return; // pas encore l'heure
    }
    this.#timer = SPAWN.INTERVAL; // on relance le minuteur
    if (session.enemies.length >= SPAWN.MAX_ENEMIES) {
      return; // écran plein
    }
    const enemy = this.#factory.create(
      SPAWN.ENEMY_TYPE,
      session.usedFirstLetters(),
      session.ship,
    );
    if (enemy !== null) {
      session.addEnemy(enemy);
    }
  }
}
```

#### `js/core/GameSession.js` (nouveau)

```js
import { Ship } from "../entities/Ship.js";
import { EnemyFactory } from "../factories/EnemyFactory.js";
import { WordPicker } from "../systems/WordPicker.js";
import { SpawnSystem } from "../systems/SpawnSystem.js";
import { WORDS } from "../data/words.js";
import { CANVAS, PLAYER, SHIP } from "../data/config.js";

/** Petite fonction utilisée avec filter() pour garder les entités vivantes. */
const isAlive = (entity) => entity.alive;

/**
 * Une partie en cours (version mission 6) : le vaisseau, les ennemis,
 * les vies et le système d'apparition.
 *
 * Rejouer = créer une nouvelle GameSession : rien à réinitialiser à la main.
 */
export class GameSession {
  #spawner;

  constructor() {
    this.ship = new Ship(CANVAS.WIDTH / 2, CANVAS.HEIGHT - SHIP.BOTTOM_MARGIN);
    this.enemies = [];
    this.lives = PLAYER.LIVES;
    // La session assemble les objets dont elle a besoin
    this.#spawner = new SpawnSystem(new EnemyFactory(new WordPicker(WORDS)));
  }

  /**
   * Toutes les entités, dans l'ordre où elles doivent être dessinées.
   * L'opérateur ... (spread) « déplie » le tableau dans le nouveau tableau.
   */
  get entities() {
    return [this.ship, ...this.enemies];
  }

  addEnemy(enemy) {
    this.enemies.push(enemy);
  }

  /** Premières lettres des ennemis présents (un Set, équivalent du HashSet Java). */
  usedFirstLetters() {
    return new Set(this.enemies.filter(isAlive).map((enemy) => enemy.firstLetter));
  }

  /** Une image de jeu : apparitions, déplacements, ménage. */
  update(dt) {
    this.#spawner.update(dt, this);
    for (const entity of this.entities) {
      entity.update(dt);
    }
    this.#removeDeadEntities();
  }

  /** filter() crée un nouveau tableau sans les entités mortes. */
  #removeDeadEntities() {
    this.enemies = this.enemies.filter(isAlive);
  }
}
```

#### `js/states/PlayState.js` (modifié)

```js
import { State } from "./State.js";
import { GameSession } from "../core/GameSession.js";
import { WorldRenderer } from "../render/WorldRenderer.js";

/**
 * L'écran de jeu. Il gère l'ÉCRAN (touches, dessin) ;
 * la PARTIE elle-même est gérée par GameSession.
 */
export class PlayState extends State {
  #session = new GameSession();
  #world = new WorldRenderer();

  handleKey(key) {
    console.log("Touche reçue par PlayState :", key); // branché en mission 7
  }

  update(dt) {
    this.#session.update(dt);
  }

  render(renderer) {
    this.#world.draw(renderer, this.#session.entities, null);
  }
}
```

#### `tests/WordPicker.test.js` (nouveau)

```js
import { describe, it, expect } from "vitest";
import { WordPicker } from "../js/systems/WordPicker.js";
import { WORDS } from "../js/data/words.js";

describe("WordPicker", () => {
  it("ne renvoie jamais un mot dont la première lettre est déjà prise", () => {
    const picker = new WordPicker(["lune", "laser", "mars"]);
    const excluded = new Set(["l"]);
    // Le choix est aléatoire : on répète pour être sûr
    for (let i = 0; i < 50; i++) {
      expect(picker.pick(excluded)).toBe("mars");
    }
  });

  it("renvoie null quand toutes les lettres sont prises", () => {
    const picker = new WordPicker(["lune", "mars"]);
    expect(picker.pick(new Set(["l", "m"]))).toBeNull();
  });

  it("la vraie liste ne contient que des minuscules de a à z", () => {
    for (const word of WORDS) {
      expect(word).toMatch(/^[a-z]+$/);
    }
  });
});
```

### Commit

```bash
git add js
git commit -m "feat: GameSession, fabrique d'ennemis et apparition"
git add tests
git commit -m "test: tests de WordPicker"
git push
```

`npm run test:run` : 8 tests verts.

---

## Mission 7 : Verrouiller une cible

### Points clés

- **`TargetingSystem` n'importe que `math.js`** : aucune dépendance au canvas, au DOM ou à la configuration. C'est la classe la plus importante du jeu, et la plus facile à tester : ses tests sont écrits dans cette mission.
- **Le résultat est calculé avant `release()`** : on garde la référence vers l'ennemi pour pouvoir tirer dessus.
- **`#findCandidate` exige `typedCount === 0`** : un ennemi à moitié tapé puis libéré ne peut pas être repris en cours de mot.
- **`reduce` trouve le plus proche** sans boucle ni variable temporaire.
- **Le code marqué PROVISOIRE dans `handleLetter`** (destruction immédiate et `console.log`) disparaît à la mission suivante.
- **Erreur fréquente** : compter une faute quand on tape une lettre juste sur un autre ennemi que la cible. C'est voulu : une fois verrouillé, seul le mot de la cible compte.
- **`toBe` compare les références** (comme `==` sur des objets en Java, ou `assertSame`) : c'est ce qu'on veut pour vérifier que la cible est **cet** ennemi-là. Pour comparer le contenu de deux objets, on utiliserait `toEqual`.

### Fichiers

#### `js/data/config.js` (sections ajoutées)

```js
/** Points. */
export const SCORE = Object.freeze({
  PER_LETTER: 10,
  PER_WORD: 50,
});
```

#### `js/systems/TargetingSystem.js` (nouveau)

```js
import { distance } from "../utils/math.js";

/**
 * Crée le résultat d'une frappe. Object.freeze en fait un objet
 * non modifiable, proche d'un record Java.
 */
function createResult(hit, enemy, completed) {
  return Object.freeze({ hit, enemy, completed });
}

/**
 * Le cœur du gameplay : verrouille une cible et valide les lettres tapées.
 *
 * Il DÉCIDE (bonne lettre ou pas, mot terminé ou pas) mais n'agit pas :
 * il ne tire pas et ne compte pas les points. C'est la session qui agit
 * en fonction du résultat. Grâce à ça, cette classe est facile à tester.
 */
export class TargetingSystem {
  #target = null; // l'ennemi verrouillé, ou null

  /** L'ennemi actuellement verrouillé (null si aucun). Lecture seule. */
  get current() {
    return this.#target;
  }

  /**
   * Traite une lettre tapée.
   * @param {string} letter
   * @param {import("../entities/Enemy.js").Enemy[]} enemies ennemis à l'écran
   * @param {{x: number, y: number}} origin position du vaisseau
   * @returns {{hit: boolean, enemy: object | null, completed: boolean}}
   */
  handleLetter(letter, enemies, origin) {
    if (this.#target === null) {
      this.#target = this.#findCandidate(letter, enemies, origin);
    }
    if (this.#target === null) {
      return createResult(false, null, false); // aucun ennemi ne commence par cette lettre
    }
    const enemy = this.#target;
    const hit = enemy.typeLetter(letter);
    const completed = hit && enemy.isWordComplete();
    if (completed) {
      this.release(); // mot terminé : on peut viser quelqu'un d'autre
    }
    return createResult(hit, enemy, completed);
  }

  /** Libère la cible. */
  release() {
    this.#target = null;
  }

  /** Libère la cible seulement si c'est cet ennemi-là (ex. il vient de disparaître). */
  releaseIf(enemy) {
    if (this.#target === enemy) {
      this.release();
    }
  }

  /**
   * Cherche un ennemi vivant, pas encore entamé, dont le mot commence par la lettre.
   * S'il y en a plusieurs, on prend le plus proche du vaisseau.
   */
  #findCandidate(letter, enemies, origin) {
    const candidates = enemies.filter(
      (enemy) => enemy.alive && enemy.typedCount === 0 && enemy.firstLetter === letter,
    );
    if (candidates.length === 0) {
      return null;
    }
    // reduce parcourt la liste en gardant le meilleur élément trouvé jusqu'ici
    return candidates.reduce((closest, enemy) =>
      distance(enemy, origin) < distance(closest, origin) ? enemy : closest,
    );
  }
}
```

#### `js/systems/ScoreSystem.js` (nouveau)

```js
import { SCORE } from "../data/config.js";

const PERCENT = 100;

/**
 * Compte les points et les statistiques de frappe d'une partie.
 */
export class ScoreSystem {
  constructor() {
    this.points = 0;
    this.hits = 0; // lettres justes
    this.misses = 0; // fautes de frappe
    this.kills = 0; // ennemis détruits
  }

  registerHit() {
    this.hits++;
    this.points += SCORE.PER_LETTER;
  }

  registerMiss() {
    this.misses++;
  }

  registerKill() {
    this.kills++;
    this.points += SCORE.PER_WORD;
  }

  /**
   * Précision en pourcentage (entier de 0 à 100).
   * Getter : on écrit score.accuracy, sans parenthèses.
   */
  get accuracy() {
    const total = this.hits + this.misses;
    if (total === 0) {
      return PERCENT; // aucune frappe : aucune faute
    }
    return Math.round((this.hits / total) * PERCENT);
  }
}
```

#### `js/core/GameSession.js` (modifié)

```js
import { Ship } from "../entities/Ship.js";
import { EnemyFactory } from "../factories/EnemyFactory.js";
import { WordPicker } from "../systems/WordPicker.js";
import { SpawnSystem } from "../systems/SpawnSystem.js";
import { TargetingSystem } from "../systems/TargetingSystem.js";
import { ScoreSystem } from "../systems/ScoreSystem.js";
import { WORDS } from "../data/words.js";
import { CANVAS, PLAYER, SHIP } from "../data/config.js";

/** Petite fonction utilisée avec filter() pour garder les entités vivantes. */
const isAlive = (entity) => entity.alive;

/**
 * Une partie en cours (version mission 7) : on ajoute le ciblage et le score.
 */
export class GameSession {
  #spawner;

  constructor() {
    this.ship = new Ship(CANVAS.WIDTH / 2, CANVAS.HEIGHT - SHIP.BOTTOM_MARGIN);
    this.enemies = [];
    this.lives = PLAYER.LIVES;
    this.score = new ScoreSystem(); // NOUVEAU
    this.targeting = new TargetingSystem(); // NOUVEAU
    this.#spawner = new SpawnSystem(new EnemyFactory(new WordPicker(WORDS)));
  }

  get entities() {
    return [this.ship, ...this.enemies];
  }

  addEnemy(enemy) {
    this.enemies.push(enemy);
  }

  usedFirstLetters() {
    return new Set(this.enemies.filter(isAlive).map((enemy) => enemy.firstLetter));
  }

  /** NOUVEAU : le joueur a tapé une lettre (a à z). */
  handleLetter(letter) {
    const result = this.targeting.handleLetter(letter, this.enemies, this.ship);
    if (!result.hit) {
      this.score.registerMiss(); // une faute ne fait rien, mais elle est comptée
      return;
    }
    this.score.registerHit();
    this.ship.aimAt(result.enemy);
    if (result.completed) {
      // PROVISOIRE : l'ennemi disparaît d'un coup. En mission 8, ce sont
      // les projectiles qui le détruiront.
      result.enemy.destroy();
    }
    // Vérification temporaire, à retirer une fois la mission validée
    console.log(`points ${this.score.points} | précision ${this.score.accuracy} %`);
  }

  update(dt) {
    this.#spawner.update(dt, this);
    for (const entity of this.entities) {
      entity.update(dt);
    }
    this.#removeDeadEntities();
  }

  #removeDeadEntities() {
    this.enemies = this.enemies.filter(isAlive);
  }
}
```

#### `js/states/PlayState.js` (modifié)

```js
import { State } from "./State.js";
import { GameSession } from "../core/GameSession.js";
import { isLetter } from "../core/InputManager.js";
import { WorldRenderer } from "../render/WorldRenderer.js";

/**
 * L'écran de jeu. Il gère l'ÉCRAN (touches, dessin) ;
 * la PARTIE elle-même est gérée par GameSession.
 */
export class PlayState extends State {
  #session = new GameSession();
  #world = new WorldRenderer();

  handleKey(key) {
    if (isLetter(key)) {
      this.#session.handleLetter(key);
    }
  }

  update(dt) {
    this.#session.update(dt);
  }

  render(renderer) {
    // La cible verrouillée est passée au render pour être mise en évidence
    this.#world.draw(renderer, this.#session.entities, this.#session.targeting.current);
  }
}
```

#### `tests/TargetingSystem.test.js` (nouveau)

```js
import { describe, it, expect, beforeEach } from "vitest";
import { TargetingSystem } from "../js/systems/TargetingSystem.js";
import { Enemy } from "../js/entities/Enemy.js";

const SHIP_POSITION = { x: 400, y: 550 };

function createEnemy(word, y = 0) {
  return new Enemy({ x: 400, y, word, speed: 10, targetX: 400, targetY: 550 });
}

describe("TargetingSystem", () => {
  let targeting;

  beforeEach(() => {
    targeting = new TargetingSystem();
  });

  it("verrouille l'ennemi dont le mot commence par la lettre", () => {
    const lune = createEnemy("lune");
    const mars = createEnemy("mars");
    const result = targeting.handleLetter("m", [lune, mars], SHIP_POSITION);
    expect(result.hit).toBe(true);
    expect(result.enemy).toBe(mars); // toBe compare les références (comme == sur des objets en Java)
    expect(targeting.current).toBe(mars);
  });

  it("compte une faute si aucun ennemi ne commence par la lettre", () => {
    const result = targeting.handleLetter("z", [createEnemy("lune")], SHIP_POSITION);
    expect(result.hit).toBe(false);
    expect(result.enemy).toBeNull();
    expect(targeting.current).toBeNull();
  });

  it("garde la cible même si la lettre suivante est fausse", () => {
    const lune = createEnemy("lune");
    const ovni = createEnemy("ovni");
    targeting.handleLetter("l", [lune, ovni], SHIP_POSITION);
    const result = targeting.handleLetter("o", [lune, ovni], SHIP_POSITION);
    expect(result.hit).toBe(false); // « o » n'est pas la 2e lettre de « lune »
    expect(targeting.current).toBe(lune); // et on ne change pas de cible
  });

  it("libère la cible quand le mot est terminé", () => {
    const ion = createEnemy("ion");
    let result;
    for (const letter of "ion") {
      result = targeting.handleLetter(letter, [ion], SHIP_POSITION);
    }
    expect(result.completed).toBe(true);
    expect(targeting.current).toBeNull();
  });

  it("choisit le plus proche du vaisseau s'il y a plusieurs candidats", () => {
    const far = createEnemy("lune", 0);
    const near = createEnemy("laser", 500);
    const result = targeting.handleLetter("l", [far, near], SHIP_POSITION);
    expect(result.enemy).toBe(near);
  });

  it("ignore les ennemis détruits", () => {
    const dead = createEnemy("lune");
    dead.destroy();
    const result = targeting.handleLetter("l", [dead], SHIP_POSITION);
    expect(result.hit).toBe(false);
  });
});
```

### Commit

```bash
git add js
git commit -m "feat: verrouillage de cible et validation des lettres"
git add tests
git commit -m "test: tests du TargetingSystem"
git push
```

`npm run test:run` : 14 tests verts.

---

## Mission 8 : Le tir lettre par lettre

### Points clés

- **Le projectile vise la position actuelle de sa cible** à chaque image (`moveTowards(this, this.target, ...)`) : c'est tout ce qu'il faut pour une tête chercheuse.
- **`Bullet` se détruit si sa cible est morte**, pour ne pas voler indéfiniment vers un fantôme.
- **`CollisionSystem` détecte, `GameSession` réagit** (`destroyEnemy`). Les conséquences (score, cible libérée, et bientôt l'explosion) sont écrites à un seul endroit.
- **`destroyEnemy` est idempotente** grâce à la garde `if (!enemy.alive) return;`.
- **L'ordre dans `update`** : apparitions → déplacements → collisions → ménage.
- **Le dessin des projectiles : une ligne dans la `Map`, une méthode.** Rien d'autre à toucher.

### Fichiers

#### `js/data/config.js` (sections ajoutées)

```js
/** Projectiles. */
export const BULLET = Object.freeze({
  SPEED: 900, // pixels par seconde
  RADIUS: 3,
});
```

#### `js/entities/Bullet.js` (nouveau)

```js
import { Entity } from "./Entity.js";
import { BULLET, ENTITY_KIND } from "../data/config.js";
import { distance, moveTowards } from "../utils/math.js";

/**
 * Un projectile à tête chercheuse : il suit sa cible jusqu'à la toucher.
 */
export class Bullet extends Entity {
  /**
   * @param {number} x
   * @param {number} y
   * @param {import("./Enemy.js").Enemy} target l'ennemi visé
   * @param {boolean} isFinal true si c'est le tir de la dernière lettre du mot
   */
  constructor(x, y, target, isFinal) {
    super(x, y, BULLET.RADIUS);
    this.target = target;
    this.isFinal = isFinal;
    this.speed = BULLET.SPEED;
  }

  get kind() {
    return ENTITY_KIND.BULLET;
  }

  /** Le projectile touche quand il arrive à l'intérieur du cercle de sa cible. */
  hasReachedTarget() {
    return distance(this, this.target) <= this.target.radius;
  }

  update(dt) {
    // Si la cible a disparu entre-temps (elle a atteint le vaisseau),
    // le projectile n'a plus de raison d'exister.
    if (!this.target.alive) {
      this.destroy();
      return;
    }
    const next = moveTowards(this, this.target, this.speed * dt);
    this.x = next.x;
    this.y = next.y;
  }
}
```

#### `js/systems/CollisionSystem.js` (nouveau)

```js
/**
 * Détecte les collisions et les SIGNALE à la session (version mission 8 :
 * seulement les projectiles). Il ne crée rien et ne compte rien lui-même :
 * les conséquences sont écrites à un seul endroit, dans GameSession.
 */
export class CollisionSystem {
  /** @param {import("../core/GameSession.js").GameSession} session */
  update(session) {
    this.#checkBullets(session);
  }

  /** Un projectile a-t-il atteint sa cible ? */
  #checkBullets(session) {
    for (const bullet of session.bullets) {
      if (!bullet.alive || !bullet.hasReachedTarget()) {
        continue;
      }
      bullet.destroy();
      if (bullet.isFinal) {
        session.destroyEnemy(bullet.target); // dernière lettre : l'ennemi explose
      }
    }
  }
}
```

#### `js/core/GameSession.js` (modifié)

```js
import { Ship } from "../entities/Ship.js";
import { Bullet } from "../entities/Bullet.js";
import { EnemyFactory } from "../factories/EnemyFactory.js";
import { WordPicker } from "../systems/WordPicker.js";
import { SpawnSystem } from "../systems/SpawnSystem.js";
import { TargetingSystem } from "../systems/TargetingSystem.js";
import { ScoreSystem } from "../systems/ScoreSystem.js";
import { CollisionSystem } from "../systems/CollisionSystem.js";
import { WORDS } from "../data/words.js";
import { CANVAS, PLAYER, SHIP } from "../data/config.js";

/** Petite fonction utilisée avec filter() pour garder les entités vivantes. */
const isAlive = (entity) => entity.alive;

/**
 * Une partie en cours (version mission 8) : on ajoute les projectiles
 * et le système de collisions.
 */
export class GameSession {
  #spawner;
  #collisions; // NOUVEAU

  constructor() {
    this.ship = new Ship(CANVAS.WIDTH / 2, CANVAS.HEIGHT - SHIP.BOTTOM_MARGIN);
    this.enemies = [];
    this.bullets = []; // NOUVEAU
    this.lives = PLAYER.LIVES;
    this.score = new ScoreSystem();
    this.targeting = new TargetingSystem();
    this.#spawner = new SpawnSystem(new EnemyFactory(new WordPicker(WORDS)));
    this.#collisions = new CollisionSystem();
  }

  get entities() {
    return [this.ship, ...this.enemies, ...this.bullets];
  }

  addEnemy(enemy) {
    this.enemies.push(enemy);
  }

  usedFirstLetters() {
    return new Set(this.enemies.filter(isAlive).map((enemy) => enemy.firstLetter));
  }

  handleLetter(letter) {
    const result = this.targeting.handleLetter(letter, this.enemies, this.ship);
    if (!result.hit) {
      this.score.registerMiss();
      return;
    }
    this.score.registerHit();
    this.ship.aimAt(result.enemy);
    // NOUVEAU : un tir par lettre juste ; le dernier est « final »
    this.#fireBullet(result.enemy, result.completed);
  }

  update(dt) {
    this.#spawner.update(dt, this);
    for (const entity of this.entities) {
      entity.update(dt);
    }
    this.#collisions.update(this); // NOUVEAU
    this.#removeDeadEntities();
  }

  /** NOUVEAU : un ennemi a reçu son dernier projectile (appelé par CollisionSystem). */
  destroyEnemy(enemy) {
    if (!enemy.alive) {
      return; // déjà détruit : on ne compte pas deux fois
    }
    enemy.destroy();
    this.score.registerKill();
    this.targeting.releaseIf(enemy);
  }

  #fireBullet(enemy, isFinal) {
    this.bullets.push(new Bullet(this.ship.x, this.ship.y, enemy, isFinal));
  }

  #removeDeadEntities() {
    this.enemies = this.enemies.filter(isAlive);
    this.bullets = this.bullets.filter(isAlive);
  }
}
```

#### `js/render/WorldRenderer.js` (modifié)

```js
import { COLORS, ENTITY_KIND, FONTS, LAYOUT, SHAPES } from "../data/config.js";
import { pointAt, regularPolygon } from "../utils/math.js";

/**
 * Dessine les entités du monde. Il les LIT mais ne les modifie jamais.
 *
 * Une Map associe chaque type d'entité (kind) à sa méthode de dessin :
 * pour dessiner un nouveau type d'entité, on ajoute une ligne dans la Map
 * et une méthode, sans toucher à draw().
 */
export class WorldRenderer {
  #drawers = new Map([
    [ENTITY_KIND.SHIP, (renderer, ship) => this.#drawShip(renderer, ship)],
    [ENTITY_KIND.ENEMY, (renderer, enemy, target) => this.#drawEnemy(renderer, enemy, enemy === target)],
    [ENTITY_KIND.BULLET, (renderer, bullet) => this.#drawBullet(renderer, bullet)],
  ]);

  /**
   * @param {import("./Renderer.js").Renderer} renderer
   * @param {import("../entities/Entity.js").Entity[]} entities
   * @param {object | null} target l'ennemi verrouillé, mis en évidence
   */
  draw(renderer, entities, target) {
    for (const entity of entities) {
      const drawer = this.#drawers.get(entity.kind);
      if (drawer === undefined) {
        throw new Error(`Aucun dessin prévu pour le type « ${entity.kind} ».`);
      }
      drawer(renderer, entity, target);
    }
  }

  /** Un triangle dont le nez pointe dans la direction de ship.angle. */
  #drawShip(renderer, ship) {
    const nose = pointAt(ship, ship.angle, ship.radius);
    const leftWing = pointAt(ship, ship.angle + SHAPES.SHIP_WING_ANGLE, ship.radius);
    const rightWing = pointAt(ship, ship.angle - SHAPES.SHIP_WING_ANGLE, ship.radius);
    renderer.strokePolygon([nose, leftWing, rightWing], COLORS.SHIP);
  }

  /** Un hexagone, puis son mot en dessous. */
  #drawEnemy(renderer, enemy, isTarget) {
    const color = isTarget ? COLORS.ENEMY_TARGETED : COLORS.ENEMY;
    renderer.strokePolygon(regularPolygon(enemy, enemy.radius, SHAPES.ENEMY_SIDES), color);
    this.#drawWord(renderer, enemy);
  }

  /** Le mot, centré sous l'ennemi : la partie tapée en couleur, le reste en blanc. */
  #drawWord(renderer, enemy) {
    const font = FONTS.WORD;
    const width = renderer.measureText(enemy.word, font);
    const left = enemy.x - width / 2;
    const y = enemy.y + LAYOUT.WORD_OFFSET_Y;
    const padding = LAYOUT.WORD_PADDING;

    // Fond sombre pour que le mot reste lisible
    renderer.fillRect(
      left - padding,
      y - LAYOUT.WORD_HEIGHT / 2,
      width + padding * 2,
      LAYOUT.WORD_HEIGHT,
      COLORS.WORD_BACKGROUND,
    );
    renderer.drawText(enemy.typedPart, left, y, { font, color: COLORS.WORD_TYPED });
    const typedWidth = renderer.measureText(enemy.typedPart, font);
    renderer.drawText(enemy.remainingPart, left + typedWidth, y, { font, color: COLORS.WORD });
  }

  #drawBullet(renderer, bullet) {
    renderer.fillCircle(bullet.x, bullet.y, bullet.radius, COLORS.BULLET);
  }
}
```

### Commit

```bash
git add .
git commit -m "feat: tir lettre par lettre avec projectiles à tête chercheuse"
git push
```

---

## Mission 9 : Les explosions et le HUD

### Points clés

- **`Explosion` est une entité de rayon 0** : elle a une position et une durée de vie, mais ne participe à aucune collision.
- **`progress` va de 0 à 1** : c'est une valeur pratique pour toute animation (ici l'opacité, demain la taille ou la couleur).
- **`withAlpha` (écrite en mission 1) s'occupe de `save()` et `restore()`** : la transparence ne déborde pas sur le dessin suivant.
- **Les explosions sont à la fin de `entities`** : elles sont dessinées par-dessus le reste.
- **Le HUD est dessiné après le monde**, dans `PlayState.render`. `HudRenderer` lit la session mais ne la modifie pas.
- `{ ...style, align: "right" }` copie le style commun et ne change que l'alignement : pas de duplication.
- **Les points attendus sont calculés avec `SCORE`** de la configuration : si tu rééquilibres le jeu, le test reste juste.

### Fichiers

#### `js/data/config.js` (sections ajoutées)

```js
/** Explosions. */
export const EXPLOSION = Object.freeze({
  DURATION: 0.6, // secondes
  PARTICLES: 16,
  SPEED_MIN: 60,
  SPEED_MAX: 180,
  PARTICLE_RADIUS: 2,
});
```

#### `js/entities/Explosion.js` (nouveau)

```js
import { Entity } from "./Entity.js";
import { ENTITY_KIND, EXPLOSION } from "../data/config.js";
import { randomBetween } from "../utils/math.js";

/**
 * Une explosion : des particules projetées dans toutes les directions,
 * qui disparaissent au bout de EXPLOSION.DURATION secondes.
 *
 * Le DESSIN des particules est fait par le render ; ici on ne gère
 * que leurs positions et la durée de vie.
 */
export class Explosion extends Entity {
  constructor(x, y) {
    super(x, y, 0); // rayon 0 : une explosion ne participe pas aux collisions
    this.age = 0; // secondes écoulées depuis le début de l'explosion
    this.duration = EXPLOSION.DURATION;
    // Array.from({ length: n }, fabrique) crée un tableau de n éléments
    this.particles = Array.from({ length: EXPLOSION.PARTICLES }, () =>
      this.#createParticle(),
    );
  }

  get kind() {
    return ENTITY_KIND.EXPLOSION;
  }

  /** Avancement de l'explosion, de 0 (début) à 1 (fin). */
  get progress() {
    return Math.min(this.age / this.duration, 1);
  }

  update(dt) {
    this.age += dt;
    for (const particle of this.particles) {
      particle.x += particle.vx * dt;
      particle.y += particle.vy * dt;
    }
    if (this.age >= this.duration) {
      this.destroy();
    }
  }

  /** Une particule : une position et une vitesse (vx, vy) dans une direction au hasard. */
  #createParticle() {
    const angle = randomBetween(0, Math.PI * 2);
    const speed = randomBetween(EXPLOSION.SPEED_MIN, EXPLOSION.SPEED_MAX);
    return {
      x: this.x,
      y: this.y,
      vx: Math.cos(angle) * speed,
      vy: Math.sin(angle) * speed,
    };
  }
}
```

#### `js/core/GameSession.js` (modifié)

```js
import { Ship } from "../entities/Ship.js";
import { Bullet } from "../entities/Bullet.js";
import { Explosion } from "../entities/Explosion.js";
import { EnemyFactory } from "../factories/EnemyFactory.js";
import { WordPicker } from "../systems/WordPicker.js";
import { SpawnSystem } from "../systems/SpawnSystem.js";
import { TargetingSystem } from "../systems/TargetingSystem.js";
import { ScoreSystem } from "../systems/ScoreSystem.js";
import { CollisionSystem } from "../systems/CollisionSystem.js";
import { WORDS } from "../data/words.js";
import { CANVAS, PLAYER, SHIP } from "../data/config.js";

/** Petite fonction utilisée avec filter() pour garder les entités vivantes. */
const isAlive = (entity) => entity.alive;

/**
 * Une partie en cours (version mission 9) : on ajoute les explosions.
 */
export class GameSession {
  #spawner;
  #collisions;

  constructor() {
    this.ship = new Ship(CANVAS.WIDTH / 2, CANVAS.HEIGHT - SHIP.BOTTOM_MARGIN);
    this.enemies = [];
    this.bullets = [];
    this.explosions = []; // NOUVEAU
    this.lives = PLAYER.LIVES;
    this.score = new ScoreSystem();
    this.targeting = new TargetingSystem();
    this.#spawner = new SpawnSystem(new EnemyFactory(new WordPicker(WORDS)));
    this.#collisions = new CollisionSystem();
  }

  get entities() {
    return [this.ship, ...this.enemies, ...this.bullets, ...this.explosions];
  }

  addEnemy(enemy) {
    this.enemies.push(enemy);
  }

  usedFirstLetters() {
    return new Set(this.enemies.filter(isAlive).map((enemy) => enemy.firstLetter));
  }

  handleLetter(letter) {
    const result = this.targeting.handleLetter(letter, this.enemies, this.ship);
    if (!result.hit) {
      this.score.registerMiss();
      return;
    }
    this.score.registerHit();
    this.ship.aimAt(result.enemy);
    this.#fireBullet(result.enemy, result.completed);
  }

  update(dt) {
    this.#spawner.update(dt, this);
    for (const entity of this.entities) {
      entity.update(dt);
    }
    this.#collisions.update(this);
    this.#removeDeadEntities();
  }

  destroyEnemy(enemy) {
    if (!enemy.alive) {
      return;
    }
    enemy.destroy();
    this.explosions.push(new Explosion(enemy.x, enemy.y)); // NOUVEAU
    this.score.registerKill();
    this.targeting.releaseIf(enemy);
  }

  #fireBullet(enemy, isFinal) {
    this.bullets.push(new Bullet(this.ship.x, this.ship.y, enemy, isFinal));
  }

  #removeDeadEntities() {
    this.enemies = this.enemies.filter(isAlive);
    this.bullets = this.bullets.filter(isAlive);
    this.explosions = this.explosions.filter(isAlive); // NOUVEAU
  }
}
```

#### `js/states/PlayState.js` (modifié)

```js
import { State } from "./State.js";
import { GameSession } from "../core/GameSession.js";
import { isLetter } from "../core/InputManager.js";
import { WorldRenderer } from "../render/WorldRenderer.js";
import { HudRenderer } from "../render/HudRenderer.js";

/**
 * L'écran de jeu. Il gère l'ÉCRAN (touches, dessin) ;
 * la PARTIE elle-même est gérée par GameSession.
 */
export class PlayState extends State {
  #session = new GameSession();
  #world = new WorldRenderer();
  #hud = new HudRenderer(); // NOUVEAU

  handleKey(key) {
    if (isLetter(key)) {
      this.#session.handleLetter(key);
    }
  }

  update(dt) {
    this.#session.update(dt);
  }

  render(renderer) {
    this.#world.draw(renderer, this.#session.entities, this.#session.targeting.current);
    this.#hud.draw(renderer, this.#session); // NOUVEAU : par-dessus le monde
  }
}
```

#### `js/render/WorldRenderer.js` (modifié)

```js
import { COLORS, ENTITY_KIND, EXPLOSION, FONTS, LAYOUT, SHAPES } from "../data/config.js";
import { pointAt, regularPolygon } from "../utils/math.js";

/**
 * Dessine les entités du monde. Il les LIT mais ne les modifie jamais.
 *
 * Une Map associe chaque type d'entité (kind) à sa méthode de dessin :
 * pour dessiner un nouveau type d'entité, on ajoute une ligne dans la Map
 * et une méthode, sans toucher à draw().
 */
export class WorldRenderer {
  #drawers = new Map([
    [ENTITY_KIND.SHIP, (renderer, ship) => this.#drawShip(renderer, ship)],
    [ENTITY_KIND.ENEMY, (renderer, enemy, target) => this.#drawEnemy(renderer, enemy, enemy === target)],
    [ENTITY_KIND.BULLET, (renderer, bullet) => this.#drawBullet(renderer, bullet)],
    [ENTITY_KIND.EXPLOSION, (renderer, explosion) => this.#drawExplosion(renderer, explosion)],
  ]);

  /**
   * @param {import("./Renderer.js").Renderer} renderer
   * @param {import("../entities/Entity.js").Entity[]} entities
   * @param {object | null} target l'ennemi verrouillé, mis en évidence
   */
  draw(renderer, entities, target) {
    for (const entity of entities) {
      const drawer = this.#drawers.get(entity.kind);
      if (drawer === undefined) {
        throw new Error(`Aucun dessin prévu pour le type « ${entity.kind} ».`);
      }
      drawer(renderer, entity, target);
    }
  }

  /** Un triangle dont le nez pointe dans la direction de ship.angle. */
  #drawShip(renderer, ship) {
    const nose = pointAt(ship, ship.angle, ship.radius);
    const leftWing = pointAt(ship, ship.angle + SHAPES.SHIP_WING_ANGLE, ship.radius);
    const rightWing = pointAt(ship, ship.angle - SHAPES.SHIP_WING_ANGLE, ship.radius);
    renderer.strokePolygon([nose, leftWing, rightWing], COLORS.SHIP);
  }

  /** Un hexagone, puis son mot en dessous. */
  #drawEnemy(renderer, enemy, isTarget) {
    const color = isTarget ? COLORS.ENEMY_TARGETED : COLORS.ENEMY;
    renderer.strokePolygon(regularPolygon(enemy, enemy.radius, SHAPES.ENEMY_SIDES), color);
    this.#drawWord(renderer, enemy);
  }

  /** Le mot, centré sous l'ennemi : la partie tapée en couleur, le reste en blanc. */
  #drawWord(renderer, enemy) {
    const font = FONTS.WORD;
    const width = renderer.measureText(enemy.word, font);
    const left = enemy.x - width / 2;
    const y = enemy.y + LAYOUT.WORD_OFFSET_Y;
    const padding = LAYOUT.WORD_PADDING;

    // Fond sombre pour que le mot reste lisible
    renderer.fillRect(
      left - padding,
      y - LAYOUT.WORD_HEIGHT / 2,
      width + padding * 2,
      LAYOUT.WORD_HEIGHT,
      COLORS.WORD_BACKGROUND,
    );
    renderer.drawText(enemy.typedPart, left, y, { font, color: COLORS.WORD_TYPED });
    const typedWidth = renderer.measureText(enemy.typedPart, font);
    renderer.drawText(enemy.remainingPart, left + typedWidth, y, { font, color: COLORS.WORD });
  }

  #drawBullet(renderer, bullet) {
    renderer.fillCircle(bullet.x, bullet.y, bullet.radius, COLORS.BULLET);
  }

  /** Les particules s'effacent en fondu : opacité 1 au début, 0 à la fin. */
  #drawExplosion(renderer, explosion) {
    renderer.withAlpha(1 - explosion.progress, () => {
      for (const particle of explosion.particles) {
        renderer.fillCircle(particle.x, particle.y, EXPLOSION.PARTICLE_RADIUS, COLORS.EXPLOSION);
      }
    });
  }
}
```

#### `js/render/HudRenderer.js` (nouveau)

```js
import { COLORS, FONTS, LAYOUT } from "../data/config.js";

/** Le « tableau de bord » : score en haut à gauche, vies en haut à droite. */
export class HudRenderer {
  /**
   * @param {import("./Renderer.js").Renderer} renderer
   * @param {import("../core/GameSession.js").GameSession} session
   */
  draw(renderer, session) {
    const margin = LAYOUT.HUD_MARGIN;
    const style = { font: FONTS.HUD, color: COLORS.TEXT, baseline: "top" };

    // Les gabarits `...${expression}...` insèrent une valeur dans une chaîne
    renderer.drawText(`Score : ${session.score.points}`, margin, margin, style);
    renderer.drawText(`Vies : ${session.lives}`, renderer.width - margin, margin, {
      ...style, // copie toutes les propriétés de style...
      align: "right", // ...et remplace l'alignement
    });
  }
}
```

#### `tests/ScoreSystem.test.js` (nouveau)

```js
import { describe, it, expect, beforeEach } from "vitest";
import { ScoreSystem } from "../js/systems/ScoreSystem.js";
import { SCORE } from "../js/data/config.js";

describe("ScoreSystem", () => {
  let score;

  beforeEach(() => {
    score = new ScoreSystem();
  });

  it("démarre à zéro avec une précision de 100 %", () => {
    expect(score.points).toBe(0);
    expect(score.accuracy).toBe(100);
  });

  it("donne des points par lettre et par ennemi détruit", () => {
    score.registerHit();
    score.registerHit();
    score.registerKill();
    // On utilise la config plutôt que des nombres en dur :
    // le test reste juste si on rééquilibre le jeu.
    expect(score.points).toBe(2 * SCORE.PER_LETTER + SCORE.PER_WORD);
    expect(score.kills).toBe(1);
  });

  it("calcule la précision en pourcentage arrondi", () => {
    score.registerHit();
    score.registerHit();
    score.registerMiss(); // 2 justes sur 3 frappes
    expect(score.accuracy).toBe(67);
  });

  it("ne donne pas de points pour une faute", () => {
    score.registerMiss();
    expect(score.points).toBe(0);
    expect(score.accuracy).toBe(0);
  });
});
```

#### Résultat attendu de `npm run test:run`

```
 ✓ tests/TargetingSystem.test.js (6 tests)
 ✓ tests/Enemy.test.js (5 tests)
 ✓ tests/ScoreSystem.test.js (4 tests)
 ✓ tests/WordPicker.test.js (3 tests)

 Test Files  4 passed (4)
      Tests  18 passed (18)
```

### Commit

```bash
git add js
git commit -m "feat: explosions et affichage du score et des vies"
git add tests
git commit -m "test: tests du ScoreSystem"
git push
```

---

## Mission 10 : Les vies et le game over

### Points clés

- **`CollisionSystem` signale, `GameSession` décide** : `enemyEscaped` retire la vie, crée l'explosion et libère la cible. En V2, le bouclier se branchera ici.
- **`getResult()` renvoie un résumé figé** : `GameOverState` ne connaît pas `GameSession`, il reçoit juste trois nombres.
- **`change` et non `push`** pour aller au game over : on ne reviendra jamais à cette partie.
- **Rejouer = `new PlayState(...)`**, donc une nouvelle `GameSession` : rien à remettre à zéro.
- **`#isNewRecord` existe déjà (à `false`)** pour que l'écran de fin soit complet ; la sauvegarde arrive en mission 12.
- **Les imports circulaires** sont maintenant réels : `PlayState` → `GameOverState` → `PlayState`. Ça fonctionne parce que les classes ne sont utilisées qu'au moment d'une touche ou d'une mise à jour, jamais au chargement des fichiers.

### Fichiers

#### `js/systems/CollisionSystem.js` (modifié)

```js
import { CANVAS } from "../data/config.js";
import { distance } from "../utils/math.js";

/**
 * Détecte les collisions et les SIGNALE à la session.
 * Il ne retire pas de vie et ne crée pas d'explosion lui-même :
 * les conséquences sont écrites à un seul endroit, dans GameSession.
 */
export class CollisionSystem {
  /** @param {import("../core/GameSession.js").GameSession} session */
  update(session) {
    this.#checkBullets(session);
    this.#checkEnemies(session);
  }

  /** Un projectile a-t-il atteint sa cible ? */
  #checkBullets(session) {
    for (const bullet of session.bullets) {
      if (!bullet.alive || !bullet.hasReachedTarget()) {
        continue;
      }
      bullet.destroy();
      if (bullet.isFinal) {
        session.destroyEnemy(bullet.target); // dernière lettre : l'ennemi explose
      }
    }
  }

  /** Un ennemi a-t-il atteint le vaisseau ou le bas de l'écran ? */
  #checkEnemies(session) {
    for (const enemy of session.enemies) {
      if (!enemy.alive) {
        continue;
      }
      if (this.#touches(enemy, session.ship) || this.#isBelowScreen(enemy)) {
        session.enemyEscaped(enemy);
      }
    }
  }

  /** Deux cercles se touchent si la distance entre leurs centres est inférieure à la somme des rayons. */
  #touches(a, b) {
    return distance(a, b) <= a.radius + b.radius;
  }

  #isBelowScreen(entity) {
    return entity.y - entity.radius > CANVAS.HEIGHT;
  }
}
```

#### `js/core/GameSession.js` (modifié)

```js
import { Ship } from "../entities/Ship.js";
import { Bullet } from "../entities/Bullet.js";
import { Explosion } from "../entities/Explosion.js";
import { EnemyFactory } from "../factories/EnemyFactory.js";
import { WordPicker } from "../systems/WordPicker.js";
import { SpawnSystem } from "../systems/SpawnSystem.js";
import { TargetingSystem } from "../systems/TargetingSystem.js";
import { ScoreSystem } from "../systems/ScoreSystem.js";
import { CollisionSystem } from "../systems/CollisionSystem.js";
import { WORDS } from "../data/words.js";
import { CANVAS, PLAYER, SHIP } from "../data/config.js";

/** Petite fonction utilisée avec filter() pour garder les entités vivantes. */
const isAlive = (entity) => entity.alive;

/**
 * Une partie en cours : le vaisseau, les ennemis, les projectiles,
 * les explosions, les vies et les systèmes qui appliquent les règles.
 *
 * Rejouer = créer une nouvelle GameSession : rien à réinitialiser à la main.
 */
export class GameSession {
  #spawner;
  #collisions;

  constructor() {
    this.ship = new Ship(CANVAS.WIDTH / 2, CANVAS.HEIGHT - SHIP.BOTTOM_MARGIN);
    this.enemies = [];
    this.bullets = [];
    this.explosions = [];
    this.lives = PLAYER.LIVES;
    this.score = new ScoreSystem();
    this.targeting = new TargetingSystem();
    // La session assemble les systèmes dont elle a besoin
    this.#spawner = new SpawnSystem(new EnemyFactory(new WordPicker(WORDS)));
    this.#collisions = new CollisionSystem();
  }

  /**
   * Toutes les entités, dans l'ordre où elles doivent être dessinées.
   * L'opérateur ... (spread) « déplie » chaque tableau dans le nouveau tableau.
   */
  get entities() {
    return [this.ship, ...this.enemies, ...this.bullets, ...this.explosions];
  }

  addEnemy(enemy) {
    this.enemies.push(enemy);
  }

  /** Premières lettres des ennemis présents (un Set, équivalent du HashSet Java). */
  usedFirstLetters() {
    return new Set(this.enemies.filter(isAlive).map((enemy) => enemy.firstLetter));
  }

  /** Le joueur a tapé une lettre (a à z). */
  handleLetter(letter) {
    const result = this.targeting.handleLetter(letter, this.enemies, this.ship);
    if (!result.hit) {
      this.score.registerMiss(); // une faute ne fait rien, mais elle est comptée
      return;
    }
    this.score.registerHit();
    this.ship.aimAt(result.enemy);
    this.#fireBullet(result.enemy, result.completed);
  }

  /** Une image de jeu : apparitions, déplacements, collisions, ménage. */
  update(dt) {
    this.#spawner.update(dt, this);
    for (const entity of this.entities) {
      entity.update(dt);
    }
    this.#collisions.update(this);
    this.#removeDeadEntities();
  }

  /** Un ennemi a reçu son dernier projectile. */
  destroyEnemy(enemy) {
    if (!enemy.alive) {
      return; // déjà détruit : on ne compte pas deux fois
    }
    enemy.destroy();
    this.explosions.push(new Explosion(enemy.x, enemy.y));
    this.score.registerKill();
    this.targeting.releaseIf(enemy);
  }

  /** Un ennemi a atteint le vaisseau ou le bas de l'écran. */
  enemyEscaped(enemy) {
    enemy.destroy();
    this.explosions.push(new Explosion(enemy.x, enemy.y));
    this.lives--;
    this.targeting.releaseIf(enemy);
  }

  isOver() {
    return this.lives <= 0;
  }

  /** Résumé de la partie, affiché au game over (objet figé, comme un record). */
  getResult() {
    return Object.freeze({
      score: this.score.points,
      accuracy: this.score.accuracy,
      kills: this.score.kills,
    });
  }

  #fireBullet(enemy, isFinal) {
    this.bullets.push(new Bullet(this.ship.x, this.ship.y, enemy, isFinal));
  }

  /** filter() crée de nouveaux tableaux sans les entités mortes. */
  #removeDeadEntities() {
    this.enemies = this.enemies.filter(isAlive);
    this.bullets = this.bullets.filter(isAlive);
    this.explosions = this.explosions.filter(isAlive);
  }
}
```

#### `js/states/PlayState.js` (modifié)

```js
import { State } from "./State.js";
import { GameOverState } from "./GameOverState.js";
import { GameSession } from "../core/GameSession.js";
import { isLetter } from "../core/InputManager.js";
import { WorldRenderer } from "../render/WorldRenderer.js";
import { HudRenderer } from "../render/HudRenderer.js";

/**
 * L'écran de jeu. Il gère l'ÉCRAN (touches, dessin, passage aux autres écrans) ;
 * la PARTIE elle-même est gérée par GameSession.
 */
export class PlayState extends State {
  #session = new GameSession();
  #world = new WorldRenderer();
  #hud = new HudRenderer();

  handleKey(key) {
    if (isLetter(key)) {
      this.#session.handleLetter(key);
    }
  }

  update(dt) {
    this.#session.update(dt);
    // NOUVEAU : plus de vies → écran de fin
    if (this.#session.isOver()) {
      const result = this.#session.getResult();
      this.game.states.change(new GameOverState(this.game, result));
    }
  }

  render(renderer) {
    this.#world.draw(renderer, this.#session.entities, this.#session.targeting.current);
    this.#hud.draw(renderer, this.#session);
  }
}
```

#### `js/states/GameOverState.js` (nouveau)

```js
import { State } from "./State.js";
import { PlayState } from "./PlayState.js";
import { MenuState } from "./MenuState.js";
import { ScreenRenderer } from "../render/ScreenRenderer.js";
import { KEYS } from "../data/config.js";

/** Fin de partie : score, précision, ennemis détruits. */
export class GameOverState extends State {
  #screens = new ScreenRenderer();
  #result;
  #isNewRecord = false; // calculé en mission 12, avec la sauvegarde

  /**
   * @param {import("../core/Game.js").Game} game
   * @param {{score: number, accuracy: number, kills: number}} result
   */
  constructor(game, result) {
    super(game); // obligatoire avant d'utiliser this, comme en Java
    this.#result = result;
  }

  handleKey(key) {
    if (key === KEYS.START) {
      this.game.states.change(new PlayState(this.game));
    } else if (key === KEYS.BACK) {
      this.game.states.change(new MenuState(this.game));
    }
  }

  render(renderer) {
    this.#screens.drawGameOver(renderer, this.#result, this.#isNewRecord);
  }
}
```

#### `js/render/ScreenRenderer.js` (modifié)

```js
import { COLORS, FONTS, LAYOUT } from "../data/config.js";

/**
 * Dessine les écrans « pleins » : menu, pause, game over.
 * Chaque écran est une liste de lignes centrées.
 */
export class ScreenRenderer {
  drawMenu(renderer, bestScore) {
    this.#drawCenteredLines(renderer, [
      { text: "ZTYPE SPATIAL", font: FONTS.TITLE, color: COLORS.TITLE },
      { text: "Une flotte extraterrestre envahit le système solaire.", font: FONTS.TEXT, color: COLORS.TEXT_DIM },
      { text: "", font: FONTS.TEXT, color: COLORS.TEXT },
      { text: "Appuie sur Entrée pour jouer", font: FONTS.TEXT, color: COLORS.TEXT },
      { text: `Meilleur score : ${bestScore}`, font: FONTS.TEXT, color: COLORS.RECORD },
      { text: "Tape les mots pour détruire les ennemis · Échap : pause", font: FONTS.HUD, color: COLORS.TEXT_DIM },
    ]);
  }

  /**
   * @param {{score: number, accuracy: number, kills: number}} result
   * @param {boolean} isNewRecord
   */
  drawGameOver(renderer, result, isNewRecord) {
    const recordLine = isNewRecord ? "Nouveau record !" : "";
    this.#drawCenteredLines(renderer, [
      { text: "GAME OVER", font: FONTS.TITLE, color: COLORS.ENEMY },
      { text: `Score : ${result.score}`, font: FONTS.TEXT, color: COLORS.TEXT },
      { text: `Précision : ${result.accuracy} %`, font: FONTS.TEXT, color: COLORS.TEXT },
      { text: `Ennemis détruits : ${result.kills}`, font: FONTS.TEXT, color: COLORS.TEXT },
      { text: recordLine, font: FONTS.TEXT, color: COLORS.RECORD },
      { text: "Entrée : rejouer · Échap : menu", font: FONTS.TEXT, color: COLORS.TEXT_DIM },
    ]);
  }

  /**
   * Écrit des lignes centrées horizontalement, le bloc étant centré verticalement.
   * @param {{text: string, font: string, color: string}[]} lines
   */
  #drawCenteredLines(renderer, lines) {
    const centerX = renderer.width / 2;
    const blockHeight = (lines.length - 1) * LAYOUT.LINE_HEIGHT;
    const firstY = renderer.height / 2 - blockHeight / 2;
    lines.forEach((line, index) => {
      renderer.drawText(line.text, centerX, firstY + index * LAYOUT.LINE_HEIGHT, {
        font: line.font,
        color: line.color,
        align: "center",
      });
    });
  }
}
```

### Commit

```bash
git add .
git commit -m "feat: perte de vies et écran de game over"
git push
```

---

## Mission 11 : La pause

### Points clés

- **Un nouvel état = une classe + une ligne ailleurs** (le `push` dans `PlayState`). La règle d'extensibilité est vérifiée.
- **`PauseState` n'a pas de méthode `update`** : celle de `State` ne fait rien, et comme seul l'état du dessus est mis à jour, `PlayState` est figé.
- **On voit le jeu derrière la pause** parce que `StateMachine.render` dessine toute la pile.
- **Le `return` après le `push`** évite que la touche Échap soit traitée comme autre chose.
- **Q ne quitte que depuis la pause** : en jeu, « q » est une lettre comme les autres (pense à « quasar »).

### Fichiers

#### `js/states/PlayState.js` (modifié)

```js
import { State } from "./State.js";
import { PauseState } from "./PauseState.js";
import { GameOverState } from "./GameOverState.js";
import { GameSession } from "../core/GameSession.js";
import { isLetter } from "../core/InputManager.js";
import { WorldRenderer } from "../render/WorldRenderer.js";
import { HudRenderer } from "../render/HudRenderer.js";
import { KEYS } from "../data/config.js";

/**
 * L'écran de jeu. Il gère l'ÉCRAN (touches, dessin, passage aux autres écrans) ;
 * la PARTIE elle-même est gérée par GameSession.
 */
export class PlayState extends State {
  #session = new GameSession();
  #world = new WorldRenderer();
  #hud = new HudRenderer();

  handleKey(key) {
    if (key === KEYS.PAUSE) {
      this.game.states.push(new PauseState(this.game));
      return;
    }
    if (isLetter(key)) {
      this.#session.handleLetter(key);
    }
  }

  update(dt) {
    this.#session.update(dt);
    if (this.#session.isOver()) {
      const result = this.#session.getResult();
      this.game.states.change(new GameOverState(this.game, result));
    }
  }

  render(renderer) {
    this.#world.draw(renderer, this.#session.entities, this.#session.targeting.current);
    this.#hud.draw(renderer, this.#session);
  }
}
```

#### `js/states/PauseState.js` (nouveau)

```js
import { State } from "./State.js";
import { MenuState } from "./MenuState.js";
import { ScreenRenderer } from "../render/ScreenRenderer.js";
import { KEYS } from "../data/config.js";

/**
 * Pause : cet état est EMPILÉ par-dessus PlayState.
 * Comme seul l'état du dessus est mis à jour, la partie est figée.
 * Comme tous les états sont dessinés, on voit le jeu derrière le voile.
 */
export class PauseState extends State {
  #screens = new ScreenRenderer();

  handleKey(key) {
    if (key === KEYS.PAUSE) {
      this.game.states.pop(); // on retire la pause : retour au jeu
    } else if (key === KEYS.QUIT) {
      this.game.states.change(new MenuState(this.game));
    }
  }

  render(renderer) {
    this.#screens.drawPauseOverlay(renderer);
  }
}
```

#### `js/render/ScreenRenderer.js` (modifié)

```js
import { COLORS, FONTS, LAYOUT } from "../data/config.js";

/**
 * Dessine les écrans « pleins » : menu, pause, game over.
 * Chaque écran est une liste de lignes centrées.
 */
export class ScreenRenderer {
  drawMenu(renderer, bestScore) {
    this.#drawCenteredLines(renderer, [
      { text: "ZTYPE SPATIAL", font: FONTS.TITLE, color: COLORS.TITLE },
      { text: "Une flotte extraterrestre envahit le système solaire.", font: FONTS.TEXT, color: COLORS.TEXT_DIM },
      { text: "", font: FONTS.TEXT, color: COLORS.TEXT },
      { text: "Appuie sur Entrée pour jouer", font: FONTS.TEXT, color: COLORS.TEXT },
      { text: `Meilleur score : ${bestScore}`, font: FONTS.TEXT, color: COLORS.RECORD },
      { text: "Tape les mots pour détruire les ennemis · Échap : pause", font: FONTS.HUD, color: COLORS.TEXT_DIM },
    ]);
  }

  /** Un voile sombre par-dessus le jeu figé. */
  drawPauseOverlay(renderer) {
    renderer.fillRect(0, 0, renderer.width, renderer.height, COLORS.OVERLAY);
    this.#drawCenteredLines(renderer, [
      { text: "PAUSE", font: FONTS.TITLE, color: COLORS.TITLE },
      { text: "Échap : reprendre · Q : quitter", font: FONTS.TEXT, color: COLORS.TEXT },
    ]);
  }

  /**
   * @param {{score: number, accuracy: number, kills: number}} result
   * @param {boolean} isNewRecord
   */
  drawGameOver(renderer, result, isNewRecord) {
    const recordLine = isNewRecord ? "Nouveau record !" : "";
    this.#drawCenteredLines(renderer, [
      { text: "GAME OVER", font: FONTS.TITLE, color: COLORS.ENEMY },
      { text: `Score : ${result.score}`, font: FONTS.TEXT, color: COLORS.TEXT },
      { text: `Précision : ${result.accuracy} %`, font: FONTS.TEXT, color: COLORS.TEXT },
      { text: `Ennemis détruits : ${result.kills}`, font: FONTS.TEXT, color: COLORS.TEXT },
      { text: recordLine, font: FONTS.TEXT, color: COLORS.RECORD },
      { text: "Entrée : rejouer · Échap : menu", font: FONTS.TEXT, color: COLORS.TEXT_DIM },
    ]);
  }

  /**
   * Écrit des lignes centrées horizontalement, le bloc étant centré verticalement.
   * @param {{text: string, font: string, color: string}[]} lines
   */
  #drawCenteredLines(renderer, lines) {
    const centerX = renderer.width / 2;
    const blockHeight = (lines.length - 1) * LAYOUT.LINE_HEIGHT;
    const firstY = renderer.height / 2 - blockHeight / 2;
    lines.forEach((line, index) => {
      renderer.drawText(line.text, centerX, firstY + index * LAYOUT.LINE_HEIGHT, {
        font: line.font,
        color: line.color,
        align: "center",
      });
    });
  }
}
```

### Commit

```bash
git add .
git commit -m "feat: pause avec Échap"
git push
```

---

## Mission 12 : Le meilleur score

### Points clés

- **`HighScoreStorage` est un DAO** : le reste du jeu ne sait pas que le score est dans `localStorage`.
- **Toutes les lectures et écritures sont dans un `try/catch`** : si le stockage est indisponible, le jeu continue avec un record à 0.
- **`parseInt(null, 10)` donne `NaN`**, qui devient 0 : le cas « pas encore de record » est géré sans `if` supplémentaire, tout comme une valeur corrompue (`"abc"`).
- **La clé est un paramètre par défaut du constructeur** : en test, on pourra utiliser une autre clé sans écraser le vrai record.
- **`enter()` est appelée une seule fois**, quand l'état arrive sur la pile : c'est le bon moment pour lire ou écrire, et pas `render()` qui tourne 60 fois par seconde.
- **Pas de Singleton** : une seule instance, créée par `Game`, et accessible par `this.game.highScores`.

### Fichiers

#### `js/data/config.js` (sections ajoutées)

```js
/** Sauvegarde. */
export const STORAGE = Object.freeze({
  HIGH_SCORE_KEY: "ztype-spatial.highscore",
});
```

#### `js/data/HighScoreStorage.js` (nouveau)

```js
import { STORAGE } from "./config.js";

const DECIMAL = 10; // base pour parseInt

/**
 * Lit et écrit le meilleur score dans le localStorage du navigateur.
 * C'est l'équivalent d'un DAO en Java : le reste du jeu ne sait pas
 * OÙ est stocké le score.
 *
 * localStorage peut lever une exception (navigation privée, stockage plein...) :
 * dans ce cas, le jeu continue sans sauvegarde.
 */
export class HighScoreStorage {
  #key;

  constructor(key = STORAGE.HIGH_SCORE_KEY) {
    this.#key = key;
  }

  /** @returns {number} le meilleur score, ou 0 s'il n'y en a pas */
  load() {
    try {
      // getItem renvoie une chaîne, ou null si la clé n'existe pas
      const value = Number.parseInt(localStorage.getItem(this.#key), DECIMAL);
      return Number.isNaN(value) ? 0 : value;
    } catch (error) {
      console.warn("Impossible de lire le meilleur score :", error);
      return 0;
    }
  }

  /**
   * Enregistre le score s'il bat le record.
   * @returns {boolean} true si c'est un nouveau record
   */
  submit(score) {
    if (score <= this.load()) {
      return false;
    }
    this.#save(score);
    return true;
  }

  #save(score) {
    try {
      localStorage.setItem(this.#key, String(score));
    } catch (error) {
      console.warn("Impossible d'enregistrer le meilleur score :", error);
    }
  }
}
```

#### `js/core/Game.js` (modifié)

```js
import { GameLoop } from "./GameLoop.js";
import { InputManager } from "./InputManager.js";
import { StateMachine } from "./StateMachine.js";
import { Renderer } from "../render/Renderer.js";
import { HighScoreStorage } from "../data/HighScoreStorage.js";
import { MenuState } from "../states/MenuState.js";
import { COLORS } from "../data/config.js";

/**
 * Le chef d'orchestre : il crée les grands objets, les relie,
 * et à chaque image distribue le travail à l'état courant.
 * Il ne contient aucune règle du jeu.
 */
export class Game {
  #loop;

  /** @param {HTMLCanvasElement} canvas */
  constructor(canvas) {
    // Ces objets sont publics : les états en ont besoin (this.game.states, etc.)
    this.renderer = new Renderer(canvas);
    this.input = new InputManager();
    this.states = new StateMachine();
    this.highScores = new HighScoreStorage(); // NOUVEAU (mission 12)
    // Fonctions fléchées : « this » reste le Game quand la boucle les appelle
    this.#loop = new GameLoop(
      (dt) => this.#update(dt),
      () => this.#render(),
    );
  }

  start() {
    this.states.change(new MenuState(this));
    this.#loop.start();
  }

  #update(dt) {
    for (const key of this.input.consumeKeys()) {
      this.states.handleKey(key);
    }
    this.states.update(dt);
  }

  #render() {
    this.renderer.clear(COLORS.BACKGROUND);
    this.states.render(this.renderer);
  }
}
```

#### `js/states/MenuState.js` (modifié)

```js
import { State } from "./State.js";
import { PlayState } from "./PlayState.js";
import { ScreenRenderer } from "../render/ScreenRenderer.js";
import { KEYS } from "../data/config.js";

/** Écran d'accueil : titre, meilleur score, « Appuie sur Entrée ». */
export class MenuState extends State {
  #screens = new ScreenRenderer();
  #bestScore = 0;

  enter() {
    this.#bestScore = this.game.highScores.load();
  }

  handleKey(key) {
    if (key === KEYS.START) {
      this.game.states.change(new PlayState(this.game));
    }
  }

  render(renderer) {
    this.#screens.drawMenu(renderer, this.#bestScore);
  }
}
```

#### `js/states/GameOverState.js` (modifié)

```js
import { State } from "./State.js";
import { PlayState } from "./PlayState.js";
import { MenuState } from "./MenuState.js";
import { ScreenRenderer } from "../render/ScreenRenderer.js";
import { KEYS } from "../data/config.js";

/** Fin de partie : score, précision, record éventuel. */
export class GameOverState extends State {
  #screens = new ScreenRenderer();
  #result;
  #isNewRecord = false;

  /**
   * @param {import("../core/Game.js").Game} game
   * @param {{score: number, accuracy: number, kills: number}} result
   */
  constructor(game, result) {
    super(game);
    this.#result = result;
  }

  enter() {
    this.#isNewRecord = this.game.highScores.submit(this.#result.score);
  }

  handleKey(key) {
    if (key === KEYS.START) {
      this.game.states.change(new PlayState(this.game));
    } else if (key === KEYS.BACK) {
      this.game.states.change(new MenuState(this.game));
    }
  }

  render(renderer) {
    this.#screens.drawGameOver(renderer, this.#result, this.#isNewRecord);
  }
}
```

### Commit

```bash
git add .
git commit -m "feat: sauvegarde du meilleur score avec localStorage"
git push
```

---

## Mission 13 : Le fond étoilé, la relecture et la publication

### Points clés

- **Les étoiles sont recyclées** avec `Object.assign` : on ne crée jamais de nouvel objet pendant le jeu.
- **`Starfield` appartient au `Game`** et non à un état : il défile partout, et il est dessiné juste après l'effacement, donc derrière tout le reste.
- **Grille de relecture** : dans la correction, les seuls nombres hors de `config.js` sont des constantes nommées et locales (`MS_PER_SECOND`, `PERCENT`, `DECIMAL`) ou des valeurs mathématiques (`Math.PI * 2`, `/ 2`).
- **Publication** : le jeu est en ligne depuis la mission 1. Ici, on vérifie la version en ligne (en navigation privée, pour éviter le cache), on ajoute son lien au README et on pose l'étiquette `v1.0.0`.
- **Les 18 tests passent toujours** : `npm run test:run` fait partie de la relecture.

### Fichiers

#### `js/data/config.js` (sections ajoutées)

```js
/** Fond étoilé. */
export const STARFIELD = Object.freeze({
  COUNT: 80,
  SPEED_MIN: 10,
  SPEED_MAX: 60,
  SIZE_MIN: 0.5,
  SIZE_MAX: 1.8,
});
```

#### `js/core/Game.js` (modifié)

```js
import { GameLoop } from "./GameLoop.js";
import { InputManager } from "./InputManager.js";
import { StateMachine } from "./StateMachine.js";
import { Renderer } from "../render/Renderer.js";
import { Starfield } from "../render/Starfield.js";
import { HighScoreStorage } from "../data/HighScoreStorage.js";
import { MenuState } from "../states/MenuState.js";
import { COLORS } from "../data/config.js";

/**
 * Le chef d'orchestre : il crée les grands objets, les relie,
 * et à chaque image distribue le travail à l'état courant.
 * Il ne contient aucune règle du jeu.
 */
export class Game {
  #loop;
  #starfield;

  /** @param {HTMLCanvasElement} canvas */
  constructor(canvas) {
    // Ces objets sont publics : les états en ont besoin (this.game.states, etc.)
    this.renderer = new Renderer(canvas);
    this.input = new InputManager();
    this.states = new StateMachine();
    this.highScores = new HighScoreStorage();
    this.#starfield = new Starfield();
    // Fonctions fléchées : « this » reste le Game quand la boucle les appelle
    this.#loop = new GameLoop(
      (dt) => this.#update(dt),
      () => this.#render(),
    );
  }

  start() {
    this.states.change(new MenuState(this));
    this.#loop.start();
  }

  #update(dt) {
    for (const key of this.input.consumeKeys()) {
      this.states.handleKey(key);
    }
    this.#starfield.update(dt);
    this.states.update(dt);
  }

  #render() {
    this.renderer.clear(COLORS.BACKGROUND);
    this.#starfield.draw(this.renderer);
    this.states.render(this.renderer);
  }
}
```

#### `js/render/Starfield.js` (nouveau)

```js
import { CANVAS, COLORS, STARFIELD } from "../data/config.js";
import { randomBetween } from "../utils/math.js";

/**
 * Fond d'étoiles qui défilent vers le bas.
 * C'est un pur décor (aucun effet sur le jeu) : il est donc rangé dans render,
 * même s'il a sa propre méthode update(dt) pour faire bouger les étoiles.
 */
export class Starfield {
  #stars;

  constructor() {
    // Au départ, les étoiles sont réparties sur toute la hauteur de l'écran
    this.#stars = Array.from({ length: STARFIELD.COUNT }, () =>
      this.#createStar(randomBetween(0, CANVAS.HEIGHT)),
    );
  }

  update(dt) {
    for (const star of this.#stars) {
      star.y += star.speed * dt;
      if (star.y > CANVAS.HEIGHT) {
        // Sortie en bas : on la recycle en haut avec de nouvelles valeurs
        Object.assign(star, this.#createStar(0));
      }
    }
  }

  draw(renderer) {
    for (const star of this.#stars) {
      renderer.fillCircle(star.x, star.y, star.size, COLORS.STAR);
    }
  }

  /** Les étoiles les plus lentes paraissent plus lointaines (effet de profondeur). */
  #createStar(y) {
    return {
      x: randomBetween(0, CANVAS.WIDTH),
      y,
      speed: randomBetween(STARFIELD.SPEED_MIN, STARFIELD.SPEED_MAX),
      size: randomBetween(STARFIELD.SIZE_MIN, STARFIELD.SIZE_MAX),
    };
  }
}
```

### Commit

```bash
git add .
git commit -m "feat: fond étoilé animé"
```

Puis le README, l'étiquette et la publication :

```bash
git add README.md
git commit -m "docs: README avec les règles et le lien du jeu"
git tag v1.0.0
git push && git push --tags
```

Exemple de `README.md` (adapte-le, et ajoute ta capture d'écran) :

```markdown
# ZType Spatial

Une flotte extraterrestre envahit le système solaire. Tape les mots affichés sur
les vaisseaux ennemis pour les détruire avant qu'ils n'atteignent le tien.

**Jouer en ligne :** https://<ton-pseudo>.github.io/<nom-du-depot>/

## Comment jouer

- **Entrée** : commencer une partie
- **Lettres a à z** : la première lettre verrouille un ennemi, les suivantes tirent dessus
- **Échap** : pause (et **Q** pour quitter depuis la pause)

## Lancer le projet en local

Les modules ES ne fonctionnent pas en ouvrant `index.html` directement (`file://`).
Ouvre le dossier dans VS Code, puis clic droit sur `index.html` → **Open with Live Server**.

## Tests

    npm install
    npm test

## Technique

JavaScript pur (modules ES, classes), HTML5 Canvas, aucune dépendance à l'exécution.
L'architecture est décrite dans [docs/conception.md](docs/conception.md).
```
