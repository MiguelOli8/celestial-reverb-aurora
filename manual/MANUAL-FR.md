# Celestial Reverb — Manuel

*Firmware alternatif pour le Qu-Bit Aurora, par Miguel Oliveira.*  
*Version 1.0, publiée le 13 décembre 2026.*

*[Português](MANUAL-PT.md) · [English](MANUAL-EN.md) · [Español](MANUAL-ES.md) · [Cymraeg](MANUAL-CY.md)*

![Les huit tanks](panels/oito-modos.png)

---

## Sommaire

1. [Présentation](#1-présentation)
2. [Installation](#2-installation)
3. [Le panneau en bref](#3-le-panneau-en-bref)
4. [Premiers pas](#4-premiers-pas)
5. [Choisir le tank : Shift + Mix](#5-choisir-le-tank--shift--mix)
6. [Les tanks du ciel](#6-les-tanks-du-ciel) : Halo, Aether, Abyss, Frost
7. [Les tanks de la terre](#7-les-tanks-de-la-terre) : Strings, Piano, Chapel, Relic
8. [Les tanks à générateur : Frost, Strings et Piano](#8-les-tanks-à-générateur--frost-strings-et-piano)
9. [Freeze, Purge et Reset](#9-freeze-purge-et-reset)
10. [Les modifiers : Shift + Reverse](#10-les-modifiers--shift--reverse)
11. [Tempo : Pulse et Clock](#11-tempo--pulse-et-clock)
12. [Le filtre : Shift + Blur](#12-le-filtre--shift--blur)
13. [Les lumières](#13-les-lumières)
14. [Démarrages spéciaux](#14-démarrages-spéciaux)
15. [Recettes](#15-recettes)
16. [Caractéristiques](#16-caractéristiques)

---

## 1. Présentation

Celestial Reverb transforme l'Aurora en reverb pour la musique ambient : des sons célestes et éthérés, pour jouer lentement, pour la musique générative, ou pour donner de l'espace à n'importe quelle voix du rack.

Il y a deux familles de choix, et il est utile de les connaître par leur nom :

- **Les tanks** (Shift + Mix) : la reverb elle-même. Huit espaces, chacun avec son caractère, sa couleur et son rôle pour chaque knob.
- **Les modifiers** (Shift + Reverse) : six façons d'agir sur le tank choisi : le faire descendre, monter, respirer, jouer à l'envers ou bouger en rythme. Le bouton **Reverse** active et désactive le modifier choisi.

On le dit ainsi : *« sur le tank Halo, activez le modifier Horizon »*.

### Trois types de tank

Les huit tanks se répartissent en trois types, chacun avec sa façon de jouer :

- **Reverbs longues** (Halo, Aether, Abyss) : des espaces immenses et des queues qui peuvent durer jusqu'à 30 s. Tout ce qui entre devient ciel : des octaves qui éclosent, des nuages qui grandissent, un chœur au fond de la mer.
- **Reverb + générateur de sons** (Frost, Strings, Piano) : un tank de reverb avec un **générateur** à l'intérieur. Le module écoute les notes que vous jouez et **crée de nouveaux sons sur ces notes** : des particules de lumière, une harpe et des violons, un piano feutré. Ils jouent de façon **générative** (seuls, au hasard, quand la musique l'appelle) ou **en rythme**, avec le modifier Clock (les notes naissent sur les temps). Ils ne sortent jamais de votre harmonie. Avec l'Atmosphere à zéro, le générateur se tait et ce sont des reverbs normales (voir la [section 8](#8-les-tanks-à-générateur--frost-strings-et-piano)).
- **Reverbs courtes et intimes** (Chapel, Relic) : des espaces petits et proches, qui habillent le son sans le noyer. Une chapelle de pierre aux échos qui vont et viennent, et la plaque et le ressort des studios d'autrefois.

| Type | Tank | Sous-titre | En quelques mots | Couleur |
|---|---|---|---|---|
| **Reverb longue** | **Halo** | *golden shimmer* | un hall large et lumineux, aux octaves qui éclosent | ![](cores/tank-halo.svg) doré |
| | **Aether** | *a palette of skies* | un grand nuage clair, avec cinq ciels | ![](cores/tank-aether.svg) bleu ciel |
| | **Abyss** | *voices from the deep* | le fond de l'océan, avec un chœur qui se transforme | ![](cores/tank-abyss.svg) cramoisi |
| **Reverb + générateur** | **Frost** | *crystals of light* | une reverb longue qui crée des particules de lumière sur vos notes | ![](cores/tank-frost.svg) argent glacé |
| | **Strings** | *the singing strings* | une salle qui crée une harpe (et des violons) sur vos notes | ![](cores/tank-strings.svg) vert émeraude |
| | **Piano** | *a piano in the mist* | une salle qui crée un piano feutré improvisant sur votre harmonie | ![](cores/tank-piano.svg) ambre |
| **Reverb courte** | **Chapel** | *stone echoes* | une chapelle de pierre : des échos qui vont et viennent | ![](cores/tank-chapel.svg) saumon rosé |
| | **Relic** | *an ode to classic studio reverbs* | la plaque et le ressort des studios d'autrefois | ![](cores/tank-relic.svg) champagne |

Sur Shift + Mix, les tanks sont dans cet ordre : Halo, Aether, Abyss et Frost sur la moitié gauche du knob (le **ciel** : les queues longues) ; Strings, Piano, Chapel et Relic sur la moitié droite (la **terre** : les espaces courts).

Quelques idées traversent tout le module :

- **Jamais criard.** Chaque tank a été réglé pour sonner beau dans n'importe quelle position des knobs. Tournez tout au maximum : le son devient grand, pas agressif.
- **Chaque knob change quelque chose qu'on entend.** Les rôles changent d'un tank à l'autre, mais la logique reste proche : le **Blur** façonne la texture, l'**Atmosphere** ajoute le « petit plus » du tank et le **Warp** change la couleur ou la hauteur.
- **Les lumières racontent ce qui se passe.** Chaque note lance un point de lumière, chaque tank a sa couleur et chaque knob a son reflet visuel.

---

## 2. Installation

1. Copiez le fichier `.bin` du paquet (par exemple, `CelestialReverb-1.0.bin`) sur une clé USB. **Ce doit être le seul fichier `.bin` de la clé.**
2. Rack éteint, branchez la clé sur l'Aurora.
3. Allumez le rack. L'Aurora installe le firmware et démarre sur Celestial Reverb.

Le tank et le modifier choisis sont mémorisés : après avoir éteint le rack, le module revient tel qu'il était. Le filtre n'est pas mémorisé : il démarre toujours désactivé.

**Pour revenir au firmware d'origine de Qu-Bit**, faites de même avec le `.bin` officiel (par exemple, la version 1.4.4).

---

## 3. Le panneau en bref

![Le panneau (Halo)](panels/modos/1-Halo-escuro.png)

### Knobs (chacun avec son entrée CV, qui s'ajoute au knob)

| Knob | Ce qu'il fait, en général | Avec Shift |
|---|---|---|
| **Time** | La durée de la reverb. Sur les tanks du ciel, de 1 s à 30 s ; sur ceux de la terre, chaque tank a sa propre échelle | — |
| **Reflect** | La taille de l'espace (et, sur certains tanks, la largeur stéréo) | — |
| **Blur** | La texture. C'est le knob qui change le plus de rôle d'un tank à l'autre | **Le filtre** (voir la [section 12](#12-le-filtre--shift--blur)) |
| **Mix** | Sec/mouillé | **Choisit le tank** |
| **Atmosphere** | Le « petit plus » de chaque tank : shimmer, éclosion, chant, particules, cordes, notes de piano, distance, pré-delay | — |
| **Warp** | La couleur ou la hauteur : octaves, ciels, matières, voyelles. L'entrée CV est en **V/oct** (1 V = 12 demi-tons = un cinquième du knob) | — |

### Boutons

| Bouton | Seul | Avec Shift |
|---|---|---|
| ![](cores/painel-freeze.svg) **Freeze** | Fige la queue (et la relâche) | **Purge** : efface la queue en 0,3 s. Maintenir 3 s : **Reset** |
| ![](cores/painel-reverse.svg) **Reverse** | Active et désactive le modifier choisi | **Choisit le modifier** (voir la [section 10](#10-les-modifiers--shift--reverse)) |
| **Shift** | — | Maintenez-le et tournez **Mix** (tank) ou **Blur** (filtre), ou appuyez sur **Reverse** (modifier) ou **Freeze** (Purge et Reset) |

### Entrées gate

| Gate | Ce qu'elle fait |
|---|---|
| ![](cores/painel-freeze.svg) **Freeze** | Chaque gate active ou désactive le Freeze |
| ![](cores/painel-reverse.svg) **Reverse** | Avec les modifiers **Pulse** et **Clock**, c'est l'horloge. Sinon, chaque gate lance un point de lumière (pour que les lumières suivent un séquenceur) |

### Audio

- **Entrée stéréo.** La reverb reçoit la somme des deux entrées (mono) ; le son sec reste stéréo.
- **Sortie stéréo.** La somme du sec et de la reverb passe par un limiteur doux : le module ne sature pas, même avec des entrées chaudes et des queues longues.
- **Noise gate en entrée.** Sans son en entrée, la reverb reste silencieuse au lieu de transformer le bruit de fond en une queue continue.

---

## 4. Premiers pas

1. Branchez une voix (un oscillateur avec enveloppe, un synthé, une guitare) sur l'entrée, et les sorties sur votre table de mixage.
2. Le module démarre sur **Halo** (ou sur le dernier tank utilisé).
3. **Pour sentir le Halo dès le départ :** mettez tous les knobs à midi, sauf le **Warp**, à 10 heures. Appuyez sur **Reverse** pour activer le modifier **Descend** (c'est celui qui est choisi d'origine). Jouez des notes isolées.
4. Montez l'**Atmosphere** : les octaves commencent à éclore après chaque note. Au-delà de 50 %, le ciel s'ouvre.
5. Tournez le **Warp** lentement : vers la droite, le halo monte ; vers la gauche, il gagne une octave en dessous.
6. Appuyez sur **Freeze** : la queue reste suspendue et vous pouvez jouer par-dessus.
7. **Shift + Freeze** efface la queue, pour recommencer.

Essayez ensuite d'autres tanks avec **Shift + Mix** (section suivante).

---

## 5. Choisir le tank : Shift + Mix

1. Maintenez **Shift**.
2. Tournez le **Mix**. Le knob est divisé en huit zones, dans l'ordre du tableau de la [section 1](#1-présentation) : la moitié gauche est le **ciel**, la droite est la **terre**.
3. Pendant le choix, tout l'arc s'allume à la couleur du tank, et la couleur glisse d'un tank à l'autre.
4. Relâchez **Shift**. L'arc pulse deux fois à la couleur du nouveau tank, l'ancienne queue s'éteint en 0,3 s et le nouveau tank démarre propre. Le Freeze se désactive et le filtre revient à désactivé.

Quelques détails :

- **Pick-up du Mix.** Pendant le choix, le Mix ne règle plus le sec/mouillé. Quand vous relâchez Shift, le Mix reste à son ancienne valeur jusqu'à ce que le knob repasse par elle. Ainsi, le volume ne saute jamais.
- **Toucher Shift ne change pas le tank.** Le Mix doit bouger un peu avec Shift maintenu pour compter comme un choix. Vous pouvez utiliser Shift pour le Purge ou les modifiers sans crainte.
- **Le tank est mémorisé** et revient à l'identique quand vous allumez le rack.

---

## 6. Les tanks du ciel

Les quatre tanks à queues longues : trois reverbs longues (Halo, Aether, Abyss) et une reverb longue à générateur (Frost). Le **Time** va de **1 s à 30 s**, sur une courbe qui donne plus de précision aux temps courts.

### 6.1 Halo — *golden shimmer*

![Halo](panels/modos/1-Halo-escuro.png)

**Une reverb longue.** Un hall large et lumineux. Les octaves éclosent après la note : la note sonne d'abord pure et les octaves arrivent ensuite, une à une, comme un escalier qui monte. C'est le premier tank, celui où Celestial Reverb a commencé, et la porte d'entrée du module.

| Knob | Sur Halo |
|---|---|
| **Time** | Le decay, de 1 s à 30 s |
| **Reflect** | La taille, d'un grand hall à un hall immense. En le tournant, la hauteur glisse un peu, comme sur une bande |
| **Blur** | **La brume.** À zéro, désactivée : Halo net. En montant, les notes se dissolvent : l'attaque éclot en nuage et la note s'allume lentement dans le halo (jusqu'à environ 1,5 s en fin de course). Tout au bout, les aigus prennent un éclat de cristal |
| **Mix** | Sec/mouillé |
| **Atmosphere** | **Le shimmer** : les octaves montent en cascade dans la queue. À zéro, un hall pur. **De 50 à 100 %, le ciel s'ouvre** : les octaves éclosent plus lentement (certaines n'arrivent qu'après 0,7 s), la queue s'allonge et les octaves s'adoucissent. Plus vaste, jamais plus aigu ni plus fort |
| **Warp** | **Le registre du halo.** Au centre, Halo pur. Vers la droite, le halo monte : d'abord une octave au-dessus, puis l'octave et la quinte, enfin deux octaves au-dessus, diffuses et à l'intérieur de la queue. Vers la gauche, une octave en dessous, chaude, comme un orgue |
| **Freeze** | La queue se fige, stable pour toujours. Le shimmer cesse de créer de nouvelles octaves : l'éclat déjà présent reste suspendu |

**Les lumières :** doré. L'Atmosphere tire le doré vers un ton rosé (aurore). Le Warp le tire vers un doré blanc pâle à droite et un ambre profond à gauche.

**Avec Clock :** le shimmer éclot sur le temps. L'octave s'allume juste après chaque temps et s'éteint jusqu'au suivant.

### 6.2 Aether — *a palette of skies*

![Aether](panels/modos/2-Aether-escuro.png)

**Une reverb longue.** Un grand nuage clair, inspiré de la reverb du Clouds. Le Warp parcourt cinq ciels différents.

| Knob | Sur Aether |
|---|---|
| **Time** | Le decay, de 1 s à 30 s |
| **Reflect** | La taille du nuage |
| **Blur** | **La matière.** De 0 à 50 %, de lisse à dense et brillante. De 50 à 100 %, le nuage joue **à l'envers** |
| **Mix** | Sec/mouillé |
| **Atmosphere** | **L'éclosion.** Après la note, le nuage grandit pendant quelques secondes avant de retomber |
| **Warp** | **Le ciel** : **Clair**, **Soie** (un chorus), **Aurore** (une octave au-dessus), **Abîme** (une octave en dessous), **Tempête** (le nuage oscille). Un LFO lent sur le CV fait voyager le nuage à travers les ciels |
| **Freeze** | Le nuage se fige |

**Les lumières :** bleu ciel. Le Warp le tire vers le turquoise et l'Atmosphere vers un violet doux. Quand vous changez de ciel avec le knob, les premières LEDs pulsent : de 1 à 5, le numéro du ciel.

**Avec Clock :** le nuage gonfle à chaque temps (environ 3 dB, subtil ; davantage avec plus d'Atmosphere).

### 6.3 Abyss — *voices from the deep*

![Abyss](panels/modos/3-Abyss-escuro.png)

**Une reverb longue.** Le fond de l'océan : sombre, profond, avec un chœur qui se transforme à mesure qu'on descend.

| Knob | Sur Abyss |
|---|---|
| **Time** | Le decay, de 1 s à 30 s |
| **Reflect** | La taille (et le temps entre les échos du sonar) |
| **Blur** | **Le sonar.** La note revient en échos sombres, d'un côté à l'autre, comme les signaux du sonar d'un sous-marin, et s'enfonce dans le nuage. D'aucun écho à de nombreux échos flous |
| **Mix** | Sec/mouillé |
| **Atmosphere** | **Le chant.** La queue prend une voix, sans hauteur, qui passe lentement d'un « ou » grave par « o » jusqu'à « a » et revient (environ 11 s). Le knob règle la part du nuage qui chante, sans changer le volume |
| **Warp** | **La descente.** Le chœur à la surface, plein ; puis il s'ouvre, s'enfonce et se dissout. C'est continu : chaque position sonne différemment |
| **Freeze** | Le fond se fige |

**Les lumières :** cramoisi (au fond de la mer, le rouge est la première couleur à disparaître). Le Warp l'assombrit jusqu'à la couleur du vin. Avec le chant, la couleur respire avec les voyelles : plus claire et rosée sur le « a », plus sombre sur le « ou ».

**Avec Clock :** les échos du sonar se calent sur le tempo, et le ping-pong devient régulier.

### 6.4 Frost — *crystals of light*

![Frost](panels/modos/4-Frost-escuro.png)

**Une reverb longue et un générateur de particules de lumière.** Le tank est une reverb « constellation » (une queue faite de points qui scintillent) ; à l'intérieur, le générateur crée de minuscules particules à partir de la dernière seconde de son, accordées par le Warp : de la poussière d'étoiles qui scintille sur vos notes. Il joue de façon **générative** (les particules naissent au hasard, plus ou moins denses selon l'Atmosphere) ou **en rythme**, avec le modifier Clock (une particule sur le temps et une cascade juste après). Avec l'Atmosphere à zéro, c'est seulement la reverb (voir la [section 8](#8-les-tanks-à-générateur--frost-strings-et-piano)).

| Knob | Sur Frost |
|---|---|
| **Time** | Le decay, de 1 s à 30 s |
| **Reflect** | La taille, et l'étalement des particules dans la stéréo |
| **Blur** | **La taille des particules** : de minuscules paillettes sans hauteur à des gouttes accordées |
| **Mix** | Sec/mouillé jusqu'à 50 %. De 50 à 100 %, votre note quitte la reverb et il ne reste que les particules |
| **Atmosphere** | **La densité.** À zéro, seulement la reverb. Puis de particules éparses (une par seconde) à une poussière continue |
| **Warp** | **La hauteur des particules**, avec la note au centre : octave en dessous → moitié une octave en dessous et moitié sur la note → **la note** → octave au-dessus → octave au-dessus et octave plus quinte |
| **Freeze** | La reverb et la mémoire se figent ; les particules continuent de scintiller sur ce qui reste |

**Les lumières :** argent glacé. Chaque particule fait scintiller une LED en blanc, comme une étoile. Le Warp tire la couleur vers un bleu acier à gauche et un lilas pâle à droite.

**Avec Clock :** une particule exactement sur le temps, et une cascade juste après.

**Beaux réglages :**
- **Mix au maximum, Blur haut et Warp au centre** : des fragments de la note d'origine qui scintillent parmi les particules.
- **Mix au maximum et Atmosphere bas** : seulement les clics, les paillettes et les cristaux, sans la note.
- **Frost + Freeze** : la note se fige dans la mémoire et les particules continuent d'en naître, sans fin.
- **Frost + le modifier Reverse + Freeze** : les particules et la queue figée jouent à l'envers, sans fin. Les grains enflent au lieu de s'éteindre.

---

## 7. Les tanks de la terre

Les quatre tanks à espaces courts : deux reverbs à générateur (Strings et Piano, chacune avec sa salle) et deux reverbs courtes et intimes (Chapel et Relic). Chacun a sa propre échelle de **Time**.

### 7.1 Strings — *the singing strings*

![Strings](panels/modos/5-Strings-escuro.png)

**Une reverb de salle et un générateur de cordes : une harpe invisible.** Le module écoute quelles notes joue la musique (et se souvient des dernières secondes) et joue des cordes isolées sur ces notes : pincées (harpe, koto) ou à l'archet (violons flottant dans l'air ; violoncelles avec le Warp en bas). Il joue de façon **générative** (les cordes naissent au hasard, quand la musique l'appelle) ou **en rythme**, avec le modifier Clock (les cordes naissent sur les temps). Il fonctionne dans n'importe quelle tonalité, sans rien régler. Quand la musique s'arrête, les cordes se raréfient et se taisent environ 3 s après le silence. Avec l'Atmosphere à zéro, le générateur se tait et il reste la salle, une reverb intime (voir la [section 8](#8-les-tanks-à-générateur--frost-strings-et-piano)).

| Knob | Sur Strings |
|---|---|
| **Time** | Reverb seule : le decay de la salle, de 0,8 s à 8 s. Avec générateur : la durée de chaque note, de 0,4 s à 4 s (à l'archet, aussi le temps qu'elle met à enfler) |
| **Reflect** | L'espace : d'une petite salle proche à une grande salle où les cordes se dissolvent ; et l'étalement stéréo |
| **Blur** | **Le geste** : pincé (harpe, koto en nylon) → attaque douce → archet (la note enfle, tient et disparaît, avec la chaleur d'une caisse de violon) |
| **Mix** | Voir la [section 8](#8-les-tanks-à-générateur--frost-strings-et-piano) |
| **Atmosphere** | À zéro, reverb seule. À partir de 2 %, combien de cordes : d'une de temps en temps à un nuage dense |
| **Warp** | **L'octave des cordes**, avec la note au centre : octave en dessous → en dessous et la note → **la note** → la note et au-dessus → octave au-dessus |
| **Freeze** | Reverb seule : la salle se fige. Avec générateur : les notes entendues sont gardées et les cordes continuent de naître : une harpe générative sur l'accord figé |

**Les lumières :** vert émeraude, de laiteux (pincé) à limpide (archet). Chaque corde allume la LED de sa note (do et do# sur la 1re, …, la# et si sur la 6e) : un accord allume des LEDs dispersées, et le dessin change avec l'harmonie. Les notes pincées donnent une étincelle blanche.

**Avec Clock :** les cordes naissent sur les temps : aucune, une, ou un accord arpégé de jusqu'à trois cordes.

**Beaux réglages :** harpe libre (Blur à zéro, Atmosphere bas) ; doigts doux (Blur au milieu) ; violons (Blur au maximum, Reflect haut) ; violoncelle (Warp à gauche, à l'archet).

### 7.2 Piano — *a piano in the mist*

![Piano](panels/modos/6-Piano-escuro.png)

**Une reverb de salle et un générateur de piano : un piano feutré invisible**, enregistré de près, qui improvise lentement sur ce que vous jouez. Il ne joue que les notes qu'il entend : il ne sort jamais de votre harmonie, et sans musique il se tait. Il joue comme une personne : des phrases de 2 à 6 notes séparées par des silences, la nuance qui enfle ou diminue, parfois deux notes ensemble. Il joue de façon **générative** (les phrases naissent au hasard, quand la musique l'appelle) ou **en rythme**, avec le modifier Clock (les notes naissent sur les temps). Avec l'Atmosphere à zéro, le générateur se tait et il reste la salle en bois, une reverb intime (voir la [section 8](#8-les-tanks-à-générateur--frost-strings-et-piano)).

| Knob | Sur Piano |
|---|---|
| **Time** | Reverb seule : le decay de la salle, de 0,8 s à 8 s. Avec générateur : **la pédale**, combien de temps les notes résonnent, de 0,5 s à 8 s |
| **Reflect** | La salle : de petite et proche (murs en bois tout près) à grande et ouverte |
| **Blur** | **Une palette de sons** : **souffle** (la note entre lentement, sans attaque) → **feutre** (étouffé, intime) → **piano ouvert** (brillant) → **piano avec cloche** → **célesta** (douces cloches de métal) |
| **Mix** | Voir la [section 8](#8-les-tanks-à-générateur--frost-strings-et-piano) |
| **Atmosphere** | À zéro, reverb seule. À partir de 2 %, combien de notes : d'une phrase de temps en temps à une pluie lente |
| **Warp** | **Le registre**, avec la note au centre : octave en dessous → en dessous et la note → **la note** → la note et au-dessus → octave au-dessus |
| **Freeze** | Reverb seule : la salle se fige. Avec générateur : les notes entendues sont gardées et le piano continue d'improviser dessus |

**Les lumières :** la couleur suit le Blur : rose poudré (souffle) → miel (feutre) → ambre → ivoire (ouvert) → perle (célesta). Chaque note allume un point crème sur la LED de sa hauteur, avec une petite étincelle au coup de marteau.

**Avec Clock :** les notes naissent sur les temps. Les phrases et les silences restent les mêmes, mais comptés en temps.

### 7.3 Chapel — *stone echoes*

![Chapel](panels/modos/7-Chapel-escuro.png)

**Une reverb courte et intime.** Taper dans ses mains dans une chapelle vide : les murs répondent. Un écho net de chaque côté, qui rebondit entre eux ; à chaque rebond il devient plus sombre, plus large et plus doux, jusqu'à se fondre dans la queue de pierre.

| Knob | Sur Chapel |
|---|---|
| **Time** | La durée de tout (la queue et les échos), de 0,2 s à 4 s |
| **Reflect** | **La distance aux murs** : d'un écho rapide (45 ms, une cellule de pierre) à des échos séparés (300 ms, une grande chapelle : « ohé… ohé… ») |
| **Blur** | **La bande** : propre (marbre : échos nets et brillants) → bande (les échos ondulent et se réchauffent) → cassette usée (ils ondulent beaucoup, perdent graves et aigus et décrochent parfois). Chaque écho repasse par la bande : chacun plus usé que le précédent |
| **Mix** | Sec/mouillé |
| **Atmosphere** | **La distance** : près, des échos forts et nets ; loin, d'abord un silence, pas d'attaque, presque que de la queue, comme si le son venait d'une autre pièce |
| **Warp** | **La voix de la chapelle** : les échos chantent une voyelle, sans changer la hauteur. Au centre, la chapelle normale. À gauche, « o » puis « ou » (sombres et rondes) ; à droite, « a » puis « é » (lumineuses, un chœur au loin). Un LFO lent sur le CV passe de voyelle en voyelle |
| **Freeze** | Tout se fige : les échos continuent d'aller et venir pour toujours |

**Les lumières :** saumon rosé. Chaque note lance une lumière qui rebondit entre les murs au rythme des vrais échos, chaque fois plus vers l'intérieur. Avec l'Atmosphere, la lumière s'éloigne et il reste une bougie au fond, qui vacille.

**Avec Clock :** les échos se calent sur le tempo : le temps divisé par 2, 4, 8 ou 16 (le Reflect choisit la division).

**Beau réglage :** marbre (Blur à zéro) avec le Reflect haut : des échos séparés qui sonnent longtemps et se fondent dans la queue.

### 7.4 Relic — *an ode to classic studio reverbs*

![Relic](panels/modos/8-Relic-escuro.png)

**Une reverb courte et intime**, un hommage aux reverbs classiques de studio : la plaque d'acier, la feuille d'or et le ressort. Elle démarre tout de suite, dense, sans échos séparés, avec des aigus soyeux et peu de graves : la reverb « honnête » pour les voix, les nappes et les notes isolées.

| Knob | Sur Relic |
|---|---|
| **Time** | Le decay, de 0,5 s à 8 s |
| **Reflect** | La taille de la plaque et la largeur stéréo |
| **Blur** | **Le ducking de studio.** À zéro, désactivé. En montant, la plaque se retire pendant que vous jouez et s'ouvre dans les pauses : les mélodies restent claires, même avec des queues longues. C'est une astuce classique de mixage. Avec le Blur haut et le Mix au maximum, la plaque baisse nettement pendant que vous jouez (environ 11 dB) : c'est l'effet, pas une perte de volume |
| **Mix** | Sec/mouillé |
| **Atmosphere** | **Le pré-delay à bande**, de 0 à 150 ms (sépare la note de la queue), avec un wow et un flutter très légers |
| **Warp** | **La matière**, en continu : tôle d'acier (à gauche : large et soyeuse) → feuille d'or (au centre : plus petite, plus dense et plus brillante) → ressort (à droite : le « boing » sombre et chantant du ressort, avec la plaque en dessous) |
| **Freeze** | La plaque (et le ressort) se figent |

**Les lumières :** la couleur suit la matière : argent champagne (acier) → champagne (or) → bronze rosé (ressort).

**Avec Clock :** le pré-delay se cale sur le tempo. L'Atmosphere choisit la fraction du temps : 0, 1/16, 1/8, 3/16 ou 1/4.

**Pour commencer :** Warp au centre (or), Time de 2 à 3 s, Blur au milieu (la plaque respire autour de la musique), Atmosphere juste au-dessus de zéro (20 à 40 ms de pré-delay). C'est la plaque classique pour les voix et les nappes. Avec le ressort et un rythme sec, le son d'un vieil ampli.

---

## 8. Les tanks à générateur : Frost, Strings et Piano

C'est peut-être la plus belle partie du module. Trois tanks sont **une reverb et un générateur de sons à la fois** : le générateur écoute ce que vous jouez et crée de nouveaux sons sur ces notes. Ce sont les particules de **Frost**, les cordes de **Strings** et les notes de **Piano**. Ils jouent de façon **générative** (seuls, au hasard, quand la musique l'appelle) ou **en rythme**, avec le modifier Clock (sur la grille de votre musique). Sur les trois, l'**Atmosphere** active et désactive le générateur, et le module fonctionne de deux façons.

**1. Reverb seule (Atmosphere à zéro).** Le générateur est désactivé et le tank est une reverb normale : votre musique entre dans l'espace du tank et le Mix est un sec/mouillé de 0 à 100 %. Avec le Mix au maximum, vous n'entendez que la reverb, jamais de silence.

**2. Reverb + générateur (Atmosphere au-dessus de zéro).** Dès le début du knob (à partir de 2 %), les premiers sons générés apparaissent, rares ; le reste du knob décide combien. Votre musique continue de passer par l'espace du tank et les sons générés la rejoignent. Le Mix gagne une seconde moitié :

- **De 0 à 50 %** : sec/mouillé normal. Le son sec, la reverb de votre musique et les sons générés.
- **De 50 à 100 %** : votre musique quitte peu à peu la reverb. À partir de 95 % du knob, il ne reste **que les sons générés** (et l'espace autour d'eux). C'est là que le module devient un instrument : une harpe, un piano ou une poussière d'étoiles qui jouent seuls sur votre harmonie.

| | Reverb seule (Atmosphere à zéro) | Reverb + générateur (Atmosphere au-dessus de zéro) |
|---|---|---|
| **Mix** | Sec/mouillé de 0 à 100 % | Sec/mouillé jusqu'à 50 % ; de 50 à 100 %, votre musique quitte la reverb et il reste les sons générés |
| **Time** | Le decay de la reverb | Frost : le decay de la reverb. Strings et Piano : la durée de chaque note générée |
| **Reflect** | La taille de l'espace | La taille de l'espace (sur Strings et Piano, aussi le decay de la salle) |
| **Freeze** | La reverb se fige | Ce que le module a entendu est gardé et le générateur continue de jouer dessus |

Le passage d'une façon à l'autre est doux : vous pouvez tourner l'Atmosphere au milieu d'un morceau sans clics ni sauts.

**Idées de jeu :**

- Commencez avec l'Atmosphere à zéro (une reverb intime) et ouvrez lentement le générateur : les premières notes apparaissent une à une.
- **Mix au maximum et Atmosphere à zéro** : la reverb seule, sans le son sec (utile sur un départ auxiliaire).
- **Mix au maximum et Atmosphere haut** : le générateur seul. Le son sec et la reverb de votre musique disparaissent, et il reste la harpe, le piano ou les particules.

---

## 9. Freeze, Purge et Reset

![](cores/painel-freeze.svg) **Freeze** (bouton ou gate) : la queue reste suspendue, stable pour toujours, et ce que vous jouez par-dessus passe par le son sec. La LED du bouton devient rouge ![](cores/freeze-ligado.svg). Appuyez de nouveau (ou envoyez un autre gate) pour la relâcher.

- Sur les tanks à générateur, le Freeze garde les notes entendues et le générateur continue de jouer dessus.
- Le modifier Reverse fonctionne avec le Freeze : la queue figée joue à l'envers.

**Purge** (**Shift + Freeze**) : la queue s'éteint en 0,3 s, sans clic, et le Freeze se désactive. La LED du Freeze fait un flash blanc ![](cores/freeze-purge.svg). Les notes suivantes sonnent comme dans une reverb fraîchement allumée.

**Reset** (**maintenir Shift + Freeze pendant 3 s**) : le Purge a lieu dès l'appui ; si vous continuez à maintenir, au bout de 3 s tout ce que les knobs ne montrent pas revient à sa valeur d'origine :

- le **filtre** revient au centre (désactivé) ;
- le **modifier** se désactive (le modifier choisi reste choisi) ;
- le tempo du **Pulse** revient à 15 BPM et celui du **Clock** à 60 BPM.

Le tank reste le même. La LED du Freeze clignote **3 fois en jaune** ![](cores/freeze-reset.svg) pour confirmer, et l'arc fait un balayage blanc du centre vers les extrémités. C'est le geste « repartir de zéro » sans éteindre le rack.

---

## 10. Les modifiers : Shift + Reverse

Les modifiers agissent sur le tank choisi : ils font descendre, monter, respirer la queue, la jouent à l'envers ou la calent sur le tempo. Ils fonctionnent avec tous les tanks. Le bouton **Reverse** active et désactive le modifier choisi.

Pour choisir le modifier :

1. Maintenez **Shift**.
2. Appuyez sur **Reverse** : chaque appui passe au modifier suivant. La LED montre la couleur.
3. Relâchez **Shift**. La LED clignote deux fois pour confirmer.

| Modifier | Couleur | Ce qu'il fait |
|---|---|---|
| **Descend** | ![](cores/mod-descend.svg) rouge | Toute la queue glisse doucement d'une octave vers le bas (en 1,5 s). Quand vous le désactivez, elle revient de la même façon. Avec le shimmer, cela sonne comme un accord d'octaves, du grave au brillant |
| **Ascend** | ![](cores/mod-ascend.svg) jaune | Les notes gagnent un halo une et deux octaves au-dessus, et la queue s'allonge : le son monte au ciel. Il n'agit que sur les notes jouées après l'avoir activé |
| **Horizon** | ![](cores/mod-horizon.svg) blanc | Descend et Ascend ensemble : le halo monte et la queue descend. La ligne où le fond rencontre le ciel |
| **Pulse** | ![](cores/mod-pulse.svg) magenta | La queue respire au rythme d'une horloge (voir la [section 11](#11-tempo--pulse-et-clock)) |
| **Reverse** | ![](cores/mod-reverse.svg) cyan | Toute la queue joue à l'envers : chaque son enfle au lieu de s'éteindre. Le **Time** choisit la taille des vagues (Time bas : morceaux de 0,5 s, rapides ; Time haut : vagues de 2 s, lentes et amples) |
| **Clock** | ![](cores/mod-clock.svg) vert | Chaque tank cale ses événements sur le tempo (voir la [section 11](#11-tempo--pulse-et-clock)) |

Modifier activé, la LED du Reverse s'allume à la couleur du modifier ; désactivé, elle reste éteinte. Le modifier choisi est mémorisé.

---

## 11. Tempo : Pulse et Clock

Les modifiers **Pulse** et **Clock** suivent un tempo. Il y a trois façons de le donner :

- **Une horloge sur le gate du Reverse.** Chaque impulsion est un temps (1:1). L'horloge ne fait que donner le tempo : elle n'active ni ne désactive le modifier. Si l'horloge s'arrête, le module continue au dernier tempo. Pour diviser ou multiplier le tempo, utilisez un autre module en amont.
- **Tap tempo sur le bouton Reverse** : trois appuis ou plus à la suite (jusqu'à 4,5 s d'écart) donnent le tempo. Un ou deux appuis ne font qu'activer et désactiver le modifier, comme d'habitude.
- **Rien du tout** : le Pulse tourne à **15 BPM** (un cycle de 4 s, le rythme d'une respiration au repos) et le Clock à **60 BPM**.

Le tempo n'est pas mémorisé : quand vous quittez le Pulse ou le Clock (ou avec le Reset), il revient à sa valeur d'origine.

### Pulse

La queue respire en une vague continue et subtile. À chaque temps, elle s'enfonce lentement pendant un tiers du temps (jusqu'à environ −3,7 dB) et remonte pendant le reste. Le bouton respire avec elle.

### Clock

Chaque tank cale **sur le tempo** les événements qu'il a déjà. Sur les tanks à générateur, cela vous donne deux façons de jouer : **générative** (sans Clock : les notes naissent au hasard, quand la musique l'appelle) et **en rythme** (avec Clock : les notes naissent sur la grille du tempo, synchronisées avec votre musique).

| Tank | Avec Clock |
|---|---|
| Halo | le shimmer éclot sur le temps |
| Aether | le nuage gonfle à chaque temps |
| Abyss | les échos du sonar se calent sur le tempo |
| Frost | une particule sur le temps et une cascade juste après |
| Strings | les cordes naissent sur les temps (aucune, une, ou un accord arpégé) |
| Piano | les notes naissent sur les temps |
| Chapel | les échos se calent sur le tempo (le Reflect choisit la division du temps) |
| Relic | le pré-delay se cale sur le tempo (l'Atmosphere choisit la fraction du temps) |

Avec l'Atmosphere à zéro, les tanks restent une reverb normale aussi avec le Clock, sauf Abyss et Chapel, où le Clock agit sur les échos.

Le bouton clignote doucement : à chaque temps jusqu'à 120 BPM, tous les 2 temps jusqu'à 180 BPM et tous les 4 temps au-delà.

---

## 12. Le filtre : Shift + Blur

Un filtre façon DJ pour le « ton » de la reverb, sur tous les tanks. Il n'agit que sur le son mouillé : le son sec passe intact.

- **Au centre : désactivé.** Le son reste exactement le même.
- **Vers la gauche : coupe les aigus.** La queue s'assombrit, jusqu'à ne laisser qu'un fond chaud (250 Hz en fin de course).
- **Vers la droite : coupe les graves.** La queue s'allège, jusqu'à ne laisser que l'éclat (2,5 kHz en fin de course).

Il n'a pas de résonance : il assombrit ou allège, il ne siffle jamais. Vous pouvez le tourner au milieu d'un morceau sans clics.

**Comment l'utiliser :**

1. Maintenez **Shift** et bougez un peu le **Blur**. L'arc montre alors le filtre :
   - ![](cores/filtro-desligado.svg) **désactivé** : les deux LEDs du milieu en blanc doux ;
   - ![](cores/filtro-agudos.svg) **coupe les aigus** : ambre, qui grandit du centre vers la gauche, plus profond à mesure qu'il coupe ;
   - ![](cores/filtro-graves.svg) **coupe les graves** : bleu glacier, qui grandit du centre vers la droite, plus clair à mesure qu'il coupe.

   La lumière respire lentement, pour qu'on voie que l'arc montre le filtre.
2. **Rattraper le filtre.** Le knob est là où vous avez laissé le Blur, pas là où est le filtre. Un point blanc discret montre où est le knob : tournez-le jusqu'à la lumière du filtre. Quand il l'atteint, l'arc brille et le filtre suit le knob. Ainsi, le filtre ne saute jamais.
3. Relâchez **Shift**. Le Blur reste à son ancienne valeur jusqu'à ce que le knob repasse par elle (pick-up, comme le Mix).

**Détails :**

- Le filtre **n'est pas mémorisé** : il démarre désactivé quand vous allumez le rack et revient à désactivé quand vous changez de tank. Le **Reset** le désactive aussi (voir la [section 9](#9-freeze-purge-et-reset)).
- En dehors de Shift, il n'y a pas de lumière pour le filtre : on l'entend.
- Le filtre ignore le CV du Blur.

---

## 13. Les lumières

L'arc de six LEDs montre le tank et ce que font les knobs, de façon calme et subtile.

- **La couleur** est celle du tank (voir le tableau de la [section 1](#1-présentation)). Sur plusieurs tanks, elle change avec le Warp, l'Atmosphere ou le Blur (voir chaque tank).
- **La luminosité suit le Mix** : sec = lignes douces ; mouillé = pleine luminosité.
- **La respiration suit le Time** : un cycle de 2 s avec un Time court, de 10 s avec un Time long.
- **Le scintillement suit le Reflect** : dans un espace plus grand, plus d'étoiles qui scintillent, plus lentement.
- **Chaque note lance un point de lumière** qui parcourt l'arc de gauche à droite. Les notes fortes brillent davantage ; si la note s'arrête, le point s'éteint. Avec le gate du Reverse (hors Pulse et Clock), chaque gate lance aussi un point.
- **Avec Shift** : en tournant le Mix, la couleur du tank en cours de choix ; en bougeant le Blur, le filtre (voir la [section 12](#12-le-filtre--shift--blur)).

Les boutons :

| LED | Ce qu'elle montre |
|---|---|
| ![](cores/painel-freeze.svg) **Freeze** | ![](cores/freeze-ligado.svg) rouge = figé ; ![](cores/freeze-purge.svg) flash blanc = Purge ; ![](cores/freeze-reset.svg) 3 clignotements jaunes = Reset |
| ![](cores/painel-reverse.svg) **Reverse** | ![](cores/mod-descend.svg) ![](cores/mod-ascend.svg) ![](cores/mod-horizon.svg) ![](cores/mod-pulse.svg) ![](cores/mod-reverse.svg) ![](cores/mod-clock.svg) la couleur du modifier quand il est activé ; Shift maintenu, le modifier en cours de choix |

---

## 14. Démarrages spéciaux

Maintenez un bouton pendant que vous allumez le rack :

- **Shift** : le module démarre sur **Halo**. C'est une issue de secours, au cas où un tank laisserait un jour le module sans réponse. Tant que vous ne relâchez pas Shift, il est ignoré.
- **Freeze** : **mode diagnostic**. L'arc montre la part du processeur utilisée : vert jusqu'à 70 %, ambre jusqu'à 90 %, rouge au-delà (près de 100 %, on peut entendre des craquements). Shift maintenu, l'arc redevient normal. Pour sortir, éteignez puis rallumez le rack.

---

## 15. Recettes

> *Cette section grandira avec les réglages préférés de celles et ceux qui jouent le module.*

- **Le shimmer céleste** (Halo) : Time aux deux tiers, Atmosphere au milieu, Warp un peu à droite (l'octave au-dessus entre dans la queue), Blur à zéro. Des notes isolées et lentes.
- **Le ciel ouvert** (Halo) : Atmosphere aux trois quarts ou plus, Time long. Les octaves arrivent lentement et la queue ne finit pas.
- **Orgue de cathédrale** (Halo) : Warp à gauche (l'octave en dessous), Atmosphere au milieu, Time long. Des accords tenus.
- **Des notes qui s'allument** (Halo) : Blur aux deux tiers. Les notes perdent leur attaque et éclosent dans le halo, comme une nappe née de chaque note.
- **Poussière d'étoiles** (Frost) : Mix au maximum, Blur haut, Warp au centre, Atmosphere au milieu.
- **Harpe générative** (Strings) : Atmosphere bas, Blur à zéro, Mix à 75 % et une suite lente d'accords.
- **Violoncelle** (Strings) : Warp à gauche, Blur au maximum (archet), Reflect haut.
- **Piano dans la brume** (Piano) : Blur sur le feutre (au quart du knob), Atmosphere bas, Time long (la pédale), Mix à 75 %.
- **Chapelle de marbre** (Chapel) : Blur à zéro, Reflect haut, Time long.
- **La plaque classique** (Relic) : Warp au centre, Time de 2 à 3 s, Atmosphere de 20 à 40 ms.
- **La mélodie qui respire** (Relic) : Blur au milieu. La plaque se retire pendant que vous jouez et s'ouvre dans les pauses.
- **Un monde figé** (Frost) : le modifier Reverse (cyan) + Freeze. Les particules jouent à l'envers, sans fin.
- **Au loin** (n'importe quel tank) : le filtre un peu à gauche (Shift + Blur). La queue s'assombrit et semble venir d'une autre pièce.

---

## 16. Caractéristiques

- Plateforme : Qu-Bit Aurora (Daisy, STM32H750), audio à 48 kHz.
- Entrée stéréo (la reverb reçoit la somme mono) ; sortie stéréo.
- Huit tanks et six modifiers ; le tank et le modifier choisis sont mémorisés dans le module.
- Un filtre façon DJ sur la queue (Shift + Blur), sur tous les tanks.
- CV sur tous les knobs (s'ajoute au knob). Le CV du Warp est calibré en V/oct.
- Limiteur doux en sortie : pas de saturation numérique, même avec des entrées chaudes.
