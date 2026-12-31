# PLAN — Assets de El Bruto en EternalTwin (segunda versión) para añadir al clon/APK

> Fuente: `https://brute.eternaltwin.org/sdadsa/cell` (versión **2.105.2**, bundle de 2026-12-20).
> Esta carpeta es el **pack de assets + plan** de la versión EternalTwin/Muxxu moderna, separada del proyecto Classic (`../BrutoAPK/`). Objetivo: que una IA pueda **añadir a ese proyecto lo que le falta** —más armas con tiers, 55 habilidades, mascotas/bosses, combate Pixi con sonido, torneos globales, oro, temas— reutilizando estos ficheros sin generar arte nuevo.
> Descarga verificada el **2026-12-30**: **413 ficheros / 20,8 MB** (353/353 de la pasada principal sin fallos). Inventario con SHA-256 en `descargado/_manifest.json`.

---

## 1. Diseño revisado (capturas en `descargado/capturas/`)

La web es una SPA React (MUI) + PixiJS para los combates, en inglés por defecto en la captura (hay i18n `es/fr/de/en/pt/ru` en el bundle). Fondo degradado naranja (`#ebad70` del `manifest.json` PWA), cabecera «MY BRUTE — Settle your differences in the arena!» con arte lateral **aleatorio en cada carga** (`header/left/01..11.png` + `header/right/101..111.png`, descargados) y reloj de servidor. Aviso permanente naranja: **beta, puede resetearse al final** — es software vivo, no un clásico congelado.

- **Celda (`capturas/cell-sdadsa.png`)**: cabecera con nombre, dueño (cuenta EternalTwin, «Aladris123» con punto verde online), Ranking/Winrate y última pelea. Izquierda: panel de madera «Weapons and bonuses available in combat» y debajo la **rejilla completa de iconos de habilidades** (gris = no tienes, color = la tienes) — ahí se ven «más habilidades» que en la versión Classic. Centro: sprite del Bruto renderizado (Pixi/atlas, no SWF), «Level 1 · Padawan», HP en pastilla naranja y barras segmentadas de 10 de Strength/Agility/Speed. Botón verde CONNECT (cuenta), caja de torneo del día siguiente, enlace de referido `?ref=sdadsa`, último evento del registro en rosa, botones TOURNAMENTS / EVENT HISTORY y anuncio de DinoRPG.
- **Arena (`capturas/arena.png`)**: «You have 5 fights left today» (5/día, no 3). Tu Bruto a la izquierda con stats, hueco de oponente con botón **GO!**, arte de mascotas/rivales alrededor (oso, obrero) y texto de bienvenida. La selección de oponentes se genera en servidor (`opponentsGeneratedAt`).
- **Destino (`capturas/destiny-cargando.png`)**: árbol binario — al subir de nivel eliges **1 de 2 opciones** (izquierda/derecha); la captura lo pilló cargando (icono de ladrillos), el nodo de `sdadsa` nivel 1 es la skill `shield` (JSON en `api-ejemplo/`).
- **Dojo (`capturas/dojo.png`)**: escena desierto/templ​o (atlas `dojo.json/png`: fondo + vigas + templo) con el Bruto sobre un cojín y el enlace de reclutamiento.
- **Inventario**: solo visible para el dueño (sin login devuelve «You are not logged in»); iconos de objetos en `images/inventory*`.
- **Temas**: la v2.105 añadió temas de color claro/oscuro compartibles (`gameThemeColors` en localStorage, variantes `/images/dark/<lang>/…` — se descargaron muestras: `arena.webp` y `head.webp` es/en). Evento de nieve por CSS (`.snow-stage` en `assets/index.css`).

## 2. Diferencias clave frente a la versión Classic (`../BrutoAPK/`)

| Aspecto | Classic (elbruto.my, 2009) | EternalTwin (esta carpeta) |
|---|---|---|
| Tecnología | HTML + SWF/Ruffle + PNG de servidor | React/MUI + **PixiJS** (canvas 500×300, DPR) + atlas TexturePacker |
| Cuenta | Sin cuentas: token por Bruto | Cuenta EternalTwin (OAuth), Bruto ligado a `userId` |
| Stats | `str/agi/spd` enteros, HP por `Kit` (lvl1 ≈ 63) | `stat × modifier` + fórmulas: `hpValue = 50 + hpStat×hpModifier + 2×level` (Nivel 1 `sdadsa`: 30×1+50+2 = **82**); los modifiers suben con los *tiers* |
| Al subir de nivel | Destino fijo por nombre, sin elegir | **Árbol de destino**: eliges 1 de 2 (skill/arma/mascota/stat) en cada nivel; queda guardado en `destinyPath` |
| Skills | 28 (2009) | **55**, con **tiers 1–3** (la misma skill se mejora a T2/T3 en vez de salir otra) |
| Armas | 26–28 según época | **26** con tiers y variantes *ascended* tras subir de rango |
| Mascotas | 3 (+tipos) | **5** (`dog1/2/3`, `panther`, `bear`) + **3 bosses** de evento |
| Combates/día | 3 (6 al crear; el fork probado da 10) | **5** (`sdadsa` nivel 1: 5) |
| Economía | Monedas solo en panel/tesoro del fork | **Oro** integrado (`gold` en logs, sacrificio de Brutos, recompensas de torneo) |
| Torneos | Diario por horas | Diario + **global** + global ilimitado, con historial |
| Rangos | Tier por torneo ganado (12 títulos) | Rangos (Padawan…) con *ascensions*: al ascender se resetea y quedan armas/skills/pets ascendidas |
| Sonido | Embebido en SWF (sin extraer) | **`sfx.mp3` (sprite de 84 sonidos) + `background.mp3`** ya sueltos |
| Anti-bot | Turnstile opcional | CSRF + fingerprint (`x-fp`) + cabeceras de verificación deterministas |

## 3. Catálogos (generados en `descargado/catalogos/`)

- **`weapons.json` — 26 armas**: `fan, keyboard, knife, leek, mug, sai, racquet, axe, bumps, flail, fryingPan, hatchet, mammothBone, morningStar, trombone, baton, halbard, lance, trident, whip, noodleBowl, piopio, shuriken, broadsword, scimitar, sword`. Icono de celda: `images/game/resources/misc/weapons/<nombre>.png`; en pelea: frames `weapons/<n>.png`, `broken-weapons/<n>.png` (y 27º frame `shield`) del atlas `misc`.
- **`skills.json` — 55 habilidades**: `herculeanStrength, felineAgility, lightningBolt, vitality, immortality, reconnaissance, weaponsMaster, martialArts, sixthSense, hostility, fistsOfFury, shield, armor, toughenedSkin, untouchable, sabotage, shock, bodybuilder, relentless, survival, leadSkeleton, balletShoes, determination, firstStrike, resistant, counterAttack, ironHead, thief, fierceBrute, tragicPotion, net, bomb, hammer, cryOfTheDamned, hypnosis, flashFlood, tamer, regeneration, chef, spy, saboteur, backup, hideaway, monk, vampirism, chaining, haste, treat, repulse, fastMetabolism, mimic, stickyHands, deity, rewind, reload`. Iconos: SVG por tier `images/skills/tier-{1,2,3}/<nombre>.svg` (165 ficheros) y frames `tier-*/<n>.png` en el atlas `skills.png` (165 frames = 55×3).
- **`pets.json` — 5 mascotas**: `dog1, dog2, dog3, panther, bear` (icono `images/pets/<n>.svg`). Bosses de evento: `GoldClaw` (oso ×2), `EmberFang` (pantera), `Cerberus` (3 perros) — stats en el bundle (`Ji`).
- **`sfx-spritemap.json`** — los 84 cortes de `sfx.mp3` con `start/end/loop` extraídos del bundle (golpes por arma `axe1…sword…`, `block/evade/poison`, skills `spy/thief/tragicPotion/vampirism/haste…`, `train`, `win`), listo para Howler/Pixi Sound o cortes individuales para Android.

## 4. Mapa de assets descargados (`descargado/`, 413 ficheros)

```
descargado/
  index.html                 shell SPA (200, 2646 B) + manifest.json (PWA, theme #ebad70)
  assets/          (20)      index-D6rFkhQ7.js (lógica+catálogos+i18n), rolldown-runtime,
                             vendors (React/MUI/Pixi 5,7 MB/CKEditor/Visx), index CSS,
                             10 ficheros de 5 fuentes (LaBrute, BarcadeBrawl, Movavi,
                             AcmeSa, Blocky — ttf+woff)
  images/          (366)
    game/                    ATLAS DE COMBATE (TexturePacker, verificados JSON↔PNG):
                               misc.json/png      299 frames · 1788×1530 — fondos(13),
                                 blood, dust, explosion, petals, impact-1/2, wave,
                                 bomb, flashFlood, cry, resist, dead, weapons(27),
                                 broken-weapons(26), saboteur-weapons(26), cure…
                               skills.json/png    165 frames (55×3 tiers) · 1008×216
                               thrown-weapons.*    26 frames · 335×63
                               dojo.json/png       8 frames · escenario dojo
    game/resources/misc/weapons/  26 iconos PNG de celda/inventario
    skills/tier-{1,2,3}/     165 SVG de habilidades
    pets/                     5 SVG
    achievements/             ~60 SVG (logos de logros) + header.webp
    <lang>/cell/ es,en,fr,de,pt,ru × a-bg/arena/arena-hover/tournament(-hover).webp (30)
    dark/{es,en}/…            muestras del tema oscuro
    header/{left,right}/      arte aleatorio 01–11 / 101–111 + head.webp
    arena/ clan/ rankings/ creation/ inventory/ level-up/ tournament/
    button*, ear, event, gold, hp, motiontwin, inventory.png…
  sfx/                        sfx.mp3 (3,5 MB, sprite de 84) + background.mp3 (725 KB, loop)
  api-ejemplo/     (7)        JSON de sdadsa: for-hook (ficha), destiny (nodo L1 shield),
                             log (derrota +1 XP), pupils [], ranking, tournament-global/history
  capturas/        (5)        celda, arena, destino (cargando), dojo, inventario sin login
  catalogos/       (4)        weapons.json, skills.json, pets.json, sfx-spritemap.json
  favicons/android-chrome-192/512…
  _manifest.json              SHA-256 de los 413 ficheros
```

El pack completo va también zipeado en **`pack-assets-eternaltwin.zip`** (raíz de esta carpeta).

## 5. Datos de ejemplo (`sdadsa`, nivel 1)

De `api-brute/sdadsa/for-hook` (resumido): `hpStat 30, hpModifier 1, hpValue 82`; `strength/agility/speedStat 2, modifier 1, value 2`; `skills:["shield"]`, `weapons/pets: []`; `body:"11130010330"`, `colors` = 3 colores hex concatenados; `fightsLeft:5`, `victories:0, losses:1`, `ranking:11` (enum interno, no posición), `canRankUpSince:null`, `ascensions:0`, `destinyPath:[]`. Su nodo de destino L1 (`api-ejemplo/sdadsa-destiny.json`): `{type:"skill", skill:"shield", level:1, current:true, LEFT:null, RIGHT:null}` — el árbol guarda `LEFT/RIGHT` como ids de nodos hijos.

## 6. API relevante del bundle (para implementarla en el servidor propio)

Todas bajo `/api/` con cabeceras `x-csrf-token`, `x-fp` (fingerprint), `x-brute-version`, `x-brute-lang` y `x-verif-x-*` (§8). Grupos útiles:

- **Bruto**: `GET /api/brute/:name` (+`/for-hook`, `/for-versus`, `/inventory`, `/destiny`, `/pupils`, `/ranking`, `/fights-left`), `POST /api/brute` (crear), `/exists`, `/available`, `/level-up`, `/level-up-choices`, `/ascend`, `/rank-up`, `/change-name/:n`, `/reset-visuals`, `/unlock-color`, `/favorite`, `/neighbors`, `/grant-xp` (admin), `GET /api/brute/id/:id`, `/api/brute/banned-words`, `GET /api/brute/item`.
- **Combate/arena**: `GET /api/fight/:id`, `POST /api/fight` (??), `/api/brute/:name/get-opponents/:n`; el combate Pixi consume *steps* (enums `Saboteur…End…Counter…` con campos `b/t/d/h/w/s`) — la lógica está minificada en el bundle (funcs. `Zu`/`Zl`), no hay un `engine.js` suelto como en Classic: **el port del motor de lucha es el trabajo principal** (ver §7).
- **Torneos**: `/api/tournament/daily`, `/global`, `/:brute/:date`, `/register`, `/history`, `set-daily-watched`, steps de global.
- **Clan/guerra/foro**: `/api/clan/list|create|…`, `/war`, `/fighters`, threads/posts/lock/pin, `challenge-boss`.
- **Usuario**: `/api/user/authenticate`, OAuth EternalTwin (`/api/oauth/redirect|token`), stats, settings, notificaciones, logros (`/api/achievements…`).

## 7. Qué añadir al proyecto anterior (`../BrutoAPK/`) — plan de integración para la IA

Por orden de dependencias. Nada de esto requiere arte nuevo: todo sale de esta carpeta.

**P0 — datos y catálogos**
1. Sustituir/Ampliar catálogos: importar `catalogos/skills.json` (55 skills con tier) y `weapons.json` (26) como tablas del juego; guardar por Bruto `skills: [{name, tier}]` y `weapons: [{name, tier, ascended}]` (hoy `BrutoAPK` solo guarda ids de `kit.js`).
2. Migrar el modelo de stats a `*Stat/*Modifier/*Value`: `value = stat×modifier`, `hp = 50 + hpStat×hpModifier + 2×level`; los *tiers* de perks suben los modifiers (tablas `flat/percent` por skill están en el bundle: buscar `pi[`/`Ui(`).
3. Árbol de destino: tabla `DestinyNode {bruteId,parentId,side(LEFT/RIGHT),type,skill/weapon/pet/stat1/stat2…,level,current}`; al subir de nivel, generar 2 opciones (una siempre stat +3 según la guía de la comunidad) y guardar la elección. Endpoints: `/destiny`, `/level-up-choices`, `/level-up`.

**P1 — combate y arena**
4. Reproductor Pixi: cargar los 4 atlas (`misc/skills/thrown-weapons/dojo` JSON+PNG, ya verificados) con PixiJS (`vendor-pixi` incluido) en WebView, o portar el sistema de frames a Compose reutilizando los cortes por nombre de frame. Ocupa el hueco del `fightview.js` del Classic (formato de steps distinto: ver §6).
5. Audio: `sfx.mp3` + `catalogos/sfx-spritemap.json` con Howler (sprite) o cortar con ffmpeg usando los `start/end`; `background.mp3` en loop con toggle (`toggle-background-music` existe en su API).
6. Arena a 5 combates/día, `get-opponents` con `opponentsGeneratedAt` diario y layout de `capturas/arena.png`; oro en logs y recompensas.

**P2 — funciones EternalTwin**
7. Torneos diario/global/ilimitado con steps por hora y watched-state; rangos/ascensiones (reset con `ascended*` conservados); sacrificio por oro; bosses de clan (`GoldClaw/EmberFang/Cerberus` con stats del bundle).
8. Temas claro/oscuro + color propio (`colors` del Bruto, `/unlock-color`, `/reset-visuals` con tokens), logros/títulos e inventario de objetos (`customizationToken`, `bossTicket`, `nameChange`, `visualReset`), foro/guerras de clan.

**Rutas WebView**: si la APK mantiene la fase WebView de `BrutoAPK`, basta servir este `descargado/` (bundle completo con vendors) tras implementar la API de §6 — ojo al flujo anti-bot de §8 si se reutiliza el cliente sin tocar.

## 8. Flujo anti-bot de la API (solo necesario si reutilizas su cliente tal cual)

Verificado reimplementándolo: `GET /api/csrf` emite cookie + `csrfToken` (128 hex); cada llamada lleva `x-csrf-token`, `x-brute-version: 2.105.2`, `x-brute-lang` y entre 1–7 cabeceras `x-verif-x-<base36>` derivadas deterministamente del token (hash `h=0; h=(h<<5)-h+char` sobre strings `labrute-header-verification-<token>`, `header-name/value-i-…`). Además exige `x-fp`: un `visitorId` de FingerprintJS registrado vía `POST /api/fpe` con los componentes ofuscados (xor con `ca(len,i)=(i*9301+49297*len)%233280`, reverso, pares y base64 con alfabeto sustituido). **Recomendación**: en tu APK/backend propio no repliques esto — usa tu sesión/token propio y endpoints estándar (§6); solo haría falta si sirves el bundle original sin modificar contra tu servidor.

## 9. Verificación realizada

- Pasada principal **353/353 ficheros OK, 0 fallos** (incl. 165 SVG de skills, 26 iconos de armas, 6 idiomas de celda).
- Atlas `misc/skills/thrown-weapons/dojo`: JSON y PNG presentes y casando (`meta.image/size`).
- Ficha de `sdadsa` capturada ejecutando el cliente real en Chrome (FingerprintJS genera el `x-fp`), con respuestas guardadas en `api-ejemplo/`; capturas de celda/arena/destino/dojo revisadas visualmente.
- Spritemap de sonido extraído evaluando el objeto del bundle: 84 sonidos (`arrive…win`, `train` de 23 s).

## 10. Legal / riesgos

- Proyecto de preservación de fans (EternalTwin, sin relación con Motion Twin según su web); el juego es de Motion Twin (© 2008 en el footer) y está en **beta con posible reset** — fija el contenido por los hashes de `_manifest.json`, no esperes estabilidad de la API.
- Mismo criterio que en `../BrutoAPK/PLAN.md` §10: CC BY-NC-SA en el arte heredado de Motion Twin, uso no comercial y atribución. Nada de monetizar assets tal cual.
