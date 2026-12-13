# Celestial Reverb — Llawlyfr

*Cadarnwedd amgen ar gyfer y Qu-Bit Aurora, gan Miguel Oliveira.*  
*Fersiwn 1.0, a ryddhawyd ar 13 Rhagfyr 2026.*

*[Português](MANUAL-PT.md) · [English](MANUAL-EN.md) · [Español](MANUAL-ES.md) · [Français](MANUAL-FR.md)*

![Yr wyth tank](panels/oito-modos.png)

---

## Cynnwys

1. [Beth yw e](#1-beth-yw-e)
2. [Gosod](#2-gosod)
3. [Y panel ar yr olwg gyntaf](#3-y-panel-ar-yr-olwg-gyntaf)
4. [Camau cyntaf](#4-camau-cyntaf)
5. [Dewis y tank: Shift + Mix](#5-dewis-y-tank-shift--mix)
6. [Tanks yr awyr](#6-tanks-yr-awyr): Halo, Aether, Abyss, Frost
7. [Tanks y ddaear](#7-tanks-y-ddaear): Strings, Piano, Chapel, Relic
8. [Y tanks generadur: Frost, Strings a Piano](#8-y-tanks-generadur-frost-strings-a-piano)
9. [Freeze, Purge a Reset](#9-freeze-purge-a-reset)
10. [Y modifiers: Shift + Reverse](#10-y-modifiers-shift--reverse)
11. [Tempo: Pulse a Clock](#11-tempo-pulse-a-clock)
12. [Yr hidlydd: Shift + Blur](#12-yr-hidlydd-shift--blur)
13. [Y goleuadau](#13-y-goleuadau)
14. [Cychwyniadau arbennig](#14-cychwyniadau-arbennig)
15. [Ryseitiau](#15-ryseitiau)
16. [Manylebau](#16-manylebau)

---

## 1. Beth yw e

Mae Celestial Reverb yn troi'r Aurora yn atsain ar gyfer cerddoriaeth ambient: seiniau nefolaidd ac arallfydol, i'w chwarae'n araf, ar gyfer cerddoriaeth gynhyrchiol, neu i roi lle i unrhyw lais yn y rac.

Mae dau deulu o ddewisiadau, ac mae'n help eu hadnabod wrth eu henwau:

- **Y tanks** (Shift + Mix): yr atsain ei hun. Wyth gofod, pob un â'i gymeriad ei hun, ei liw ei hun a'i rôl ei hun i bob bwlyn.
- **Y modifiers** (Shift + Reverse): chwe ffordd o weithio ar y tank a ddewiswyd: gwneud iddo ddisgyn, codi, anadlu, chwarae tuag yn ôl neu symud mewn amser. Mae'r botwm **Reverse** yn troi'r modifier a ddewiswyd ymlaen ac i ffwrdd.

Dywedwch fel hyn: *"ar y tank Halo, trowch y modifier Horizon ymlaen"*.

### Tri math o tank

Mae'r wyth tank yn perthyn i dri math, pob un â'i ffordd ei hun o chwarae:

- **Atseiniau hir** (Halo, Aether, Abyss): gofodau enfawr a chynffonnau a all bara hyd at 30 eiliad. Mae beth bynnag sy'n dod i mewn yn troi'n awyr: wythfedau'n blodeuo, cymylau'n tyfu, côr ar waelod y môr.
- **Atsain + generadur sain** (Frost, Strings, Piano): tank atsain â **generadur** y tu mewn iddo. Mae'r modiwl yn gwrando ar y nodau rydych chi'n eu chwarae ac yn **creu seiniau newydd ar y nodau hynny**: gronynnau o oleuni, telyn a ffidlau, piano ffelt. Maen nhw'n chwarae'n **gynhyrchiol** (ar eu pennau eu hunain, ar hap, pan fydd y gerddoriaeth yn galw) neu **mewn amser**, gyda'r modifier Clock (mae'r nodau'n cael eu geni ar y curiadau). Dydyn nhw byth yn gadael eich harmoni. Gyda'r Atmosphere ar sero, mae'r generadur yn tawelu ac maen nhw'n atsain arferol (gweler [adran 8](#8-y-tanks-generadur-frost-strings-a-piano)).
- **Atseiniau byr ac agos** (Chapel, Relic): gofodau bach ac agos sy'n gwisgo'r sain heb ei boddi. Capel carreg ag adleisiau sy'n mynd a dod, a phlât a sbring yr hen stiwdios.

| Math | Tank | Is-deitl | Mewn ychydig eiriau | Lliw |
|---|---|---|---|---|
| **Atsain hir** | **Halo** | *golden shimmer* | neuadd lydan, oleuog, ag wythfedau'n blodeuo | ![](cores/tank-halo.svg) aur |
| | **Aether** | *a palette of skies* | cwmwl mawr, clir, â phum awyr | ![](cores/tank-aether.svg) glas awyr |
| | **Abyss** | *voices from the deep* | gwaelod y cefnfor, â chôr sy'n trawsnewid | ![](cores/tank-abyss.svg) rhuddgoch |
| **Atsain + generadur** | **Frost** | *crystals of light* | atsain hir sy'n creu gronynnau o oleuni ar eich nodau | ![](cores/tank-frost.svg) arian rhew |
| | **Strings** | *the singing strings* | ystafell sy'n creu telyn (a ffidlau) ar eich nodau | ![](cores/tank-strings.svg) gwyrdd emrallt |
| | **Piano** | *a piano in the mist* | ystafell sy'n creu piano ffelt yn byrfyfyrio dros eich harmoni | ![](cores/tank-piano.svg) ambr |
| **Atsain fer** | **Chapel** | *stone echoes* | capel carreg: adleisiau sy'n mynd a dod | ![](cores/tank-chapel.svg) pinc eog |
| | **Relic** | *an ode to classic studio reverbs* | plât a sbring yr hen stiwdios | ![](cores/tank-relic.svg) siampên |

Ar Shift + Mix, mae'r tanks yn y drefn hon: Halo, Aether, Abyss a Frost ar hanner chwith y bwlyn (yr **awyr**: y cynffonnau hir); Strings, Piano, Chapel a Relic ar yr hanner de (y **ddaear**: y gofodau byr).

Mae ychydig o syniadau'n rhedeg drwy'r modiwl cyfan:

- **Byth yn llym.** Cafodd pob tank ei diwnio i swnio'n hardd ym mhob safle'r bwlynnau. Trowch bopeth i'r eithaf ac mae'r sain yn mynd yn fawr, nid yn ymosodol.
- **Mae pob bwlyn yn newid rhywbeth y gallwch ei glywed.** Mae'r rolau'n newid o tank i tank, ond mae'r rhesymeg yn debyg: mae **Blur** yn siapio'r gwead, mae **Atmosphere** yn ychwanegu'r "rhywbeth mwy" sy'n perthyn i'r tank, ac mae **Warp** yn newid y lliw neu'r traw.
- **Mae'r goleuadau'n dweud beth sy'n digwydd.** Mae pob nodyn yn lansio pwynt o oleuni, mae gan bob tank ei liw, ac mae gan bob bwlyn adlais gweledol.

---

## 2. Gosod

1. Copïwch y ffeil `.bin` o'r pecyn (er enghraifft, `CelestialReverb-1.0.bin`) i gof bach USB. **Rhaid iddi fod yr unig ffeil `.bin` ar y cof bach.**
2. Gyda'r rac i ffwrdd, rhowch y cof bach yn yr Aurora.
3. Trowch y rac ymlaen. Mae'r Aurora yn gosod y gadarnwedd ac yn cychwyn yn Celestial Reverb.

Mae'r tank a'r modifier a ddewiswyd yn cael eu cadw: ar ôl diffodd y rac, mae'r modiwl yn dod yn ôl fel yr oedd. Dydy'r hidlydd ddim yn cael ei gadw: mae bob amser yn cychwyn i ffwrdd.

**I fynd yn ôl at gadarnwedd wreiddiol Qu-Bit**, gwnewch yr un peth gyda'r `.bin` swyddogol (er enghraifft, fersiwn 1.4.4).

---

## 3. Y panel ar yr olwg gyntaf

![Y panel (Halo)](panels/modos/1-Halo-escuro.png)

### Bwlynnau (pob un â'i fewnbwn CV ei hun, sy'n adio at y bwlyn)

| Bwlyn | Beth mae'n ei wneud, yn gyffredinol | Gyda Shift |
|---|---|---|
| **Time** | Pa mor hir mae'r atsain yn para. Ar danciau'r awyr, 1 i 30 eiliad; ar danciau'r ddaear, mae gan bob tank ei ystod ei hun | — |
| **Reflect** | Maint y gofod (ac, ar rai tanks, lled y stereo) | — |
| **Blur** | Y gwead. Dyma'r bwlyn sy'n newid ei rôl fwyaf o tank i tank | **Yr hidlydd** (gweler [adran 12](#12-yr-hidlydd-shift--blur)) |
| **Mix** | Sych/gwlyb | **Dewis y tank** |
| **Atmosphere** | "Rhywbeth mwy" pob tank: shimmer, blodeuo, cân, gronynnau, tannau, nodau piano, pellter, rhag-oedi | — |
| **Warp** | Y lliw neu'r traw: wythfedau, awyrau, defnyddiau, llafariaid. **V/oct** yw'r mewnbwn CV (1 V = 12 hanner tôn = un rhan o bump o'r bwlyn) | — |

### Botymau

| Botwm | Ar ei ben ei hun | Gyda Shift |
|---|---|---|
| ![](cores/painel-freeze.svg) **Freeze** | Rhewi'r gynffon (a'i rhyddhau eto) | **Purge**: clirio'r gynffon mewn 0.3 eiliad. Dal am 3 eiliad: **Reset** |
| ![](cores/painel-reverse.svg) **Reverse** | Troi'r modifier a ddewiswyd ymlaen ac i ffwrdd | **Dewis y modifier** (gweler [adran 10](#10-y-modifiers-shift--reverse)) |
| **Shift** | — | Daliwch ef a throi **Mix** (tank) neu **Blur** (hidlydd), neu wasgu **Reverse** (modifier) neu **Freeze** (Purge a Reset) |

### Mewnbynnau gât

| Gât | Beth mae'n ei wneud |
|---|---|
| ![](cores/painel-freeze.svg) **Freeze** | Mae pob gât yn troi Freeze ymlaen neu i ffwrdd |
| ![](cores/painel-reverse.svg) **Reverse** | Gyda'r modifiers **Pulse** a **Clock**, dyma'r cloc. Fel arall, mae pob gât yn lansio pwynt o oleuni (fel y gall y goleuadau ddilyn dilyniannydd) |

### Sain

- **Mewnbwn stereo.** Mae'r atsain yn derbyn swm y ddau fewnbwn (mono); mae'r sain sych yn aros yn stereo.
- **Allbwn stereo.** Mae swm y sych a'r atsain yn mynd drwy gyfyngydd meddal: dydy'r modiwl ddim yn ystumio, hyd yn oed gyda mewnbynnau poeth a chynffonnau hir.
- **Gât sŵn ar y mewnbwn.** Heb sain yn dod i mewn, mae'r atsain yn aros yn dawel yn lle troi'r sŵn cefndir yn gynffon ddiddiwedd.

---

## 4. Camau cyntaf

1. Cysylltwch lais (osgiliadur ag amlen, syntheseinydd, gitâr) â'r mewnbwn, a'r allbynnau â'ch cymysgydd.
2. Mae'r modiwl yn cychwyn ar **Halo** (neu ar y tank olaf a ddefnyddioch chi).
3. **I deimlo'r Halo ar unwaith:** rhowch bob bwlyn ar hanner dydd, heblaw am **Warp**, ar ddeg o'r gloch. Pwyswch **Reverse** i droi'r modifier **Descend** ymlaen (dyma'r un sydd wedi'i ddewis o'r dechrau). Chwaraewch nodau unigol.
4. Trowch **Atmosphere** i fyny: mae'r wythfedau'n dechrau blodeuo ar ôl pob nodyn. Heibio 50%, mae'r awyr yn agor.
5. Trowch **Warp** yn araf: i'r dde, mae'r halo'n codi; i'r chwith, mae'n ennill wythfed islaw.
6. Pwyswch **Freeze**: mae'r gynffon yn hongian yn yr awyr a gallwch chwarae drosti.
7. Mae **Shift + Freeze** yn clirio'r gynffon, er mwyn i chi ddechrau eto.

Yna rhowch gynnig ar danciau eraill gyda **Shift + Mix** (yr adran nesaf).

---

## 5. Dewis y tank: Shift + Mix

1. Daliwch **Shift**.
2. Trowch **Mix**. Mae'r bwlyn wedi'i rannu'n wyth parth, yn nhrefn y tabl yn [adran 1](#1-beth-yw-e): yr hanner chwith yw'r **awyr**, yr hanner de yw'r **ddaear**.
3. Wrth i chi ddewis, mae'r arc cyfan yn goleuo yn lliw'r tank, ac mae'r lliw yn llithro o un tank i'r nesaf.
4. Gollyngwch **Shift**. Mae'r arc yn pylsio ddwywaith yn lliw'r tank newydd, mae'r hen gynffon yn pylu mewn 0.3 eiliad ac mae'r tank newydd yn dechrau'n lân. Mae Freeze yn diffodd ac mae'r hidlydd yn mynd yn ôl i ffwrdd.

Ychydig o fanylion:

- **Codi'r Mix.** Wrth i chi ddewis, mae Mix yn peidio â rheoli sych/gwlyb. Pan fyddwch yn gollwng Shift, mae Mix yn aros ar ei hen werth nes i'r bwlyn basio drwyddo eto. Felly dydy'r lefel byth yn neidio.
- **Dydy tapio Shift ddim yn newid y tank.** Rhaid i Mix symud ychydig gyda Shift wedi'i ddal i gyfrif fel dewis. Gallwch ddefnyddio Shift ar gyfer Purge neu'r modifiers heb boeni.
- **Mae'r tank yn cael ei gadw** ac mae'n dod yn ôl yr un fath pan fyddwch yn troi'r rac ymlaen.

---

## 6. Tanks yr awyr

Y pedwar tank â chynffonnau hir: tair atsain hir (Halo, Aether, Abyss) ac un atsain hir â generadur (Frost). Mae **Time** yn mynd o **1 i 30 eiliad**, ar gromlin sy'n rhoi mwy o gydraniad i'r amseroedd byr.

### 6.1 Halo — *golden shimmer*

![Halo](panels/modos/1-Halo-escuro.png)

**Atsain hir.** Neuadd lydan, oleuog. Mae'r wythfedau'n blodeuo ar ôl y nodyn: mae'r nodyn yn swnio'n lân yn gyntaf ac mae'r wythfedau'n cyrraedd wedyn, fesul un, fel grisiau'n codi. Dyma'r tank cyntaf, lle dechreuodd Celestial Reverb, a'r ffordd i mewn i'r modiwl.

| Bwlyn | Ar Halo |
|---|---|
| **Time** | Y pylu, o 1 i 30 eiliad |
| **Reflect** | Y maint, o neuadd fawr i un enfawr. Wrth ei droi, mae'r traw yn drifftio ychydig, fel ar dâp |
| **Blur** | **Y niwl.** Ar sero, i ffwrdd: Halo mewn ffocws clir. Wrth ei droi i fyny, mae'r nodau'n toddi: mae'r ymosodiad yn blodeuo'n gwmwl ac mae'r nodyn yn goleuo'n araf y tu mewn i'r halo (hyd at tua 1.5 eiliad ar ddiwedd y bwlyn). Ar y diwedd un, mae'r trebl yn ennill disgleirdeb grisial |
| **Mix** | Sych/gwlyb |
| **Atmosphere** | **Y shimmer**: mae'r wythfedau'n rhaeadru tuag i fyny y tu mewn i'r gynffon. Ar sero, neuadd lân. **O 50 i 100%, mae'r awyr yn agor**: mae'r wythfedau'n blodeuo'n arafach (mae rhai'n cyrraedd dim ond ar ôl 0.7 eiliad), mae'r gynffon yn hirach a'r wythfedau'n feddalach. Ehangach, byth yn fwy llachar nac yn uwch |
| **Warp** | **Cywair yr halo.** Yn y canol, Halo pur. I'r dde, mae'r halo'n codi: yn gyntaf wythfed i fyny, yna'r wythfed a'r pumed, yn olaf dau wythfed i fyny, yn wasgaredig ac y tu mewn i'r gynffon ei hun. I'r chwith, wythfed islaw, yn gynnes, fel organ |
| **Freeze** | Mae'r gynffon yn rhewi, yn sefydlog am byth. Mae'r shimmer yn peidio â chreu wythfedau newydd: mae'r disgleirdeb sydd yno eisoes yn hongian yn yr awyr |

**Y goleuadau:** aur. Mae Atmosphere yn tynnu'r aur tuag at arlliw rhosliw (gwawr). Mae Warp yn ei dynnu tuag at aur-gwyn golau ar y dde ac ambr dwfn ar y chwith.

**Gyda Clock:** mae'r shimmer yn blodeuo ar y curiad. Mae'r wythfed yn goleuo yn union ar ôl pob curiad ac yn pylu tan yr un nesaf.

### 6.2 Aether — *a palette of skies*

![Aether](panels/modos/2-Aether-escuro.png)

**Atsain hir.** Cwmwl mawr, clir, wedi'i ysbrydoli gan atsain y Clouds. Mae Warp yn teithio drwy bum awyr wahanol.

| Bwlyn | Ar Aether |
|---|---|
| **Time** | Y pylu, o 1 i 30 eiliad |
| **Reflect** | Maint y cwmwl |
| **Blur** | **Y deunydd.** O 0 i 50%, o lyfn i drwchus a llachar. O 50 i 100%, mae'r cwmwl yn chwarae **tuag yn ôl** |
| **Mix** | Sych/gwlyb |
| **Atmosphere** | **Y blodeuo.** Ar ôl y nodyn, mae'r cwmwl yn tyfu am ychydig eiliadau cyn disgyn |
| **Warp** | **Yr awyr**: **Clir**, **Sidan** (corws), **Gwawr** (wythfed i fyny), **Dyfnder** (wythfed i lawr), **Storm** (mae'r cwmwl yn siglo). Mae LFO araf ar y CV yn gwneud i'r cwmwl deithio drwy'r awyrau |
| **Freeze** | Mae'r cwmwl yn rhewi |

**Y goleuadau:** glas awyr. Mae Warp yn ei dynnu tuag at wyrddlas ac Atmosphere tuag at fioled meddal. Pan fyddwch yn newid awyr gyda'r bwlyn, mae'r LEDs cyntaf yn pylsio: 1 i 5, rhif yr awyr.

**Gyda Clock:** mae'r cwmwl yn chwyddo ar bob curiad (tua 3 dB, cynnil; mwy gyda mwy o Atmosphere).

### 6.3 Abyss — *voices from the deep*

![Abyss](panels/modos/3-Abyss-escuro.png)

**Atsain hir.** Gwaelod y cefnfor: tywyll, dwfn, â chôr sy'n trawsnewid wrth i chi ddisgyn.

| Bwlyn | Ar Abyss |
|---|---|
| **Time** | Y pylu, o 1 i 30 eiliad |
| **Reflect** | Y maint (a'r amser rhwng adleisiau'r sonar) |
| **Blur** | **Y sonar.** Mae'r nodyn yn dod yn ôl mewn adleisiau tywyll, o ochr i ochr, fel pings sonar llong danfor, ac yn suddo i'r cwmwl. O ddim adleisiau i lawer o rai niwlog |
| **Mix** | Sych/gwlyb |
| **Atmosphere** | **Y gân.** Mae'r gynffon yn ennill llais, heb draw, sy'n symud yn araf o "ŵ" isel drwy "o" i "a" ac yn ôl (tua 11 eiliad). Mae'r bwlyn yn penderfynu faint o'r cwmwl sy'n canu, heb newid y lefel |
| **Warp** | **Y disgyn.** Y côr ar yr wyneb, yn llawn; yna mae'n agor, yn suddo ac yn toddi. Mae'n ddi-dor: mae pob safle'n swnio'n wahanol |
| **Freeze** | Mae'r dyfnder yn rhewi |

**Y goleuadau:** rhuddgoch (ar waelod y môr, coch yw'r lliw cyntaf i ddiflannu). Mae Warp yn ei dywyllu i liw gwin. Gyda'r gân, mae'r lliw yn anadlu gyda'r llafariaid: goleuach a mwy rhosliw ar "a", tywyllach ar "ŵ".

**Gyda Clock:** mae adleisiau'r sonar yn cloi i'r tempo, ac mae'r ping-pong yn mynd yn rheolaidd.

### 6.4 Frost — *crystals of light*

![Frost](panels/modos/4-Frost-escuro.png)

**Atsain hir a generadur gronynnau o oleuni.** Atsain "cytser" yw'r tank (cynffon wedi'i gwneud o bwyntiau sy'n pefrio); y tu mewn iddi, mae'r generadur yn creu gronynnau bychain o'r eiliad olaf o sain, wedi'u tiwnio gan Warp: llwch sêr yn disgleirio dros eich nodau. Mae'n chwarae'n **gynhyrchiol** (mae'r gronynnau'n cael eu geni ar hap, yn fwy neu'n llai trwchus yn ôl Atmosphere) neu **mewn amser**, gyda'r modifier Clock (un gronyn ar y curiad a rhaeadr ar ei ôl). Gydag Atmosphere ar sero, dim ond yr atsain sydd (gweler [adran 8](#8-y-tanks-generadur-frost-strings-a-piano)).

| Bwlyn | Ar Frost |
|---|---|
| **Time** | Y pylu, o 1 i 30 eiliad |
| **Reflect** | Y maint, a pha mor eang mae'r gronynnau'n ymledu yn y stereo |
| **Blur** | **Maint y gronynnau**: o fân lwch disglair heb draw i ddiferion â thraw |
| **Mix** | Sych/gwlyb hyd at 50%. O 50 i 100%, mae eich nodyn yn gadael yr atsain a dim ond y gronynnau sy'n aros |
| **Atmosphere** | **Y dwysedd.** Ar sero, dim ond yr atsain. Yna o ronynnau gwasgaredig (un yr eiliad) i lwch di-dor |
| **Warp** | **Traw'r gronynnau**, gyda'r nodyn yn y canol: wythfed islaw → hanner wythfed islaw a hanner ar y nodyn → **y nodyn** → wythfed uwchben → wythfed uwchben ac wythfed a phumed |
| **Freeze** | Mae'r atsain a'r cof yn rhewi; mae'r gronynnau'n dal i ddisgleirio dros yr hyn sydd ar ôl |

**Y goleuadau:** arian rhew. Mae pob gronyn yn gwneud i LED befrio'n wyn, fel seren. Mae Warp yn tynnu'r lliw tuag at las dur ar y chwith a lelog golau ar y dde.

**Gyda Clock:** un gronyn yn union ar y curiad, a rhaeadr yn syth ar ei ôl.

**Mannau hyfryd:**
- **Mix i'r eithaf, Blur yn uchel a Warp yn y canol**: darnau o'r nodyn gwreiddiol yn disgleirio ymhlith y gronynnau.
- **Mix i'r eithaf ac Atmosphere yn isel**: dim ond y cliciau, y llwch disglair a'r crisialau, heb y nodyn.
- **Frost + Freeze**: mae'r nodyn yn rhewi yn y cof ac mae'r gronynnau'n dal i gael eu geni ohono, yn ddiddiwedd.
- **Frost + y modifier Reverse + Freeze**: mae'r gronynnau a'r gynffon wedi'i rhewi'n chwarae tuag yn ôl, yn ddiddiwedd. Mae'r gronynnau'n chwyddo yn lle pylu.

---

## 7. Tanks y ddaear

Y pedwar tank â gofodau byr: dwy atsain â generadur (Strings a Piano, pob un â'i ystafell ei hun) a dwy atsain fer ac agos (Chapel a Relic). Mae gan bob un ei ystod **Time** ei hun.

### 7.1 Strings — *the singing strings*

![Strings](panels/modos/5-Strings-escuro.png)

**Atsain ystafell a generadur tannau: telyn anweledig.** Mae'r modiwl yn gwrando ar ba nodau mae'r gerddoriaeth yn eu chwarae (ac yn cofio'r ychydig eiliadau diwethaf) ac yn chwarae tannau rhydd ar y nodau hynny: wedi'u plycio (telyn, koto) neu â bwa (ffidlau'n arnofio yn yr awyr; sielos gyda Warp yn isel). Mae'n chwarae'n **gynhyrchiol** (mae'r tannau'n cael eu geni ar hap, pan fydd y gerddoriaeth yn galw) neu **mewn amser**, gyda'r modifier Clock (mae'r tannau'n cael eu geni ar y curiadau). Mae'n gweithio mewn unrhyw gywair, heb osod dim. Pan fydd y gerddoriaeth yn stopio, mae'r tannau'n teneuo ac yn tawelu tua 3 eiliad ar ôl y distawrwydd. Gydag Atmosphere ar sero, mae'r generadur yn tawelu ac mae'r ystafell yn aros, atsain agos (gweler [adran 8](#8-y-tanks-generadur-frost-strings-a-piano)).

| Bwlyn | Ar Strings |
|---|---|
| **Time** | Atsain yn unig: pylu'r ystafell, o 0.8 i 8 eiliad. Gyda'r generadur: pa mor hir mae pob nodyn yn para, o 0.4 i 4 eiliad (gyda bwa, hefyd pa mor hir mae'n ei gymryd i chwyddo) |
| **Reflect** | Y gofod: o ystafell fach, agos i ystafell fawr lle mae'r tannau'n toddi; a lled y stereo |
| **Blur** | **Yr ystum**: wedi'i blycio (telyn, koto neilon) → ymosodiad meddal → â bwa (mae'r nodyn yn chwyddo, yn cynnal ac yn pylu, â chynhesrwydd corff ffidl) |
| **Mix** | Gweler [adran 8](#8-y-tanks-generadur-frost-strings-a-piano) |
| **Atmosphere** | Ar sero, atsain yn unig. O 2% i fyny, faint o dannau: o un bob hyn a hyn i gwmwl trwchus |
| **Warp** | **Wythfed y tannau**, gyda'r nodyn yn y canol: wythfed islaw → islaw a'r nodyn → **y nodyn** → y nodyn ac uwchben → wythfed uwchben |
| **Freeze** | Atsain yn unig: mae'r ystafell yn rhewi. Gyda'r generadur: mae'r nodau a glywyd yn cael eu cadw ac mae'r tannau'n dal i gael eu geni: telyn gynhyrchiol dros y cord wedi'i rewi |

**Y goleuadau:** gwyrdd emrallt, o laethog (wedi'i blycio) i glir (â bwa). Mae pob tant yn goleuo'r LED ar gyfer ei nodyn (C a C# ar y 1af, …, A# a B ar y 6ed): mae cord yn goleuo LEDs gwasgaredig, ac mae'r patrwm yn newid gyda'r harmoni. Mae nodau wedi'u plycio'n rhoi gwreichionen wen.

**Gyda Clock:** mae'r tannau'n cael eu geni ar y curiadau: dim, un, neu gord wedi'i strymio o hyd at dri thant.

**Mannau hyfryd:** telyn rydd (Blur ar sero, Atmosphere yn isel); bysedd meddal (Blur yn y canol); ffidlau (Blur i'r eithaf, Reflect yn uchel); sielo (Warp i'r chwith, â bwa).

### 7.2 Piano — *a piano in the mist*

![Piano](panels/modos/6-Piano-escuro.png)

**Atsain ystafell a generadur piano: piano ffelt anweledig**, wedi'i recordio'n agos, yn byrfyfyrio'n araf dros yr hyn rydych chi'n ei chwarae. Dim ond y nodau mae'n eu clywed mae'n eu chwarae: dydy e byth yn gadael eich harmoni, a heb gerddoriaeth mae'n tawelu. Mae'n chwarae fel person: brawddegau o 2 i 6 nodyn wedi'u gwahanu gan ddistawrwydd, y deinameg yn chwyddo neu'n pylu, weithiau ddau nodyn gyda'i gilydd. Mae'n chwarae'n **gynhyrchiol** (mae'r brawddegau'n cael eu geni ar hap, pan fydd y gerddoriaeth yn galw) neu **mewn amser**, gyda'r modifier Clock (mae'r nodau'n cael eu geni ar y curiadau). Gydag Atmosphere ar sero, mae'r generadur yn tawelu ac mae'r ystafell bren yn aros, atsain agos (gweler [adran 8](#8-y-tanks-generadur-frost-strings-a-piano)).

| Bwlyn | Ar Piano |
|---|---|
| **Time** | Atsain yn unig: pylu'r ystafell, o 0.8 i 8 eiliad. Gyda'r generadur: **y pedal**, pa mor hir mae'r nodau'n canu, o 0.5 i 8 eiliad |
| **Reflect** | Yr ystafell: o fach ac agos (waliau pren wrth eich ymyl) i fawr ac agored |
| **Blur** | **Palet o seiniau**: **anadl** (mae'r nodyn yn dod i mewn yn araf, heb ymosodiad) → **ffelt** (myglyd, agos) → **piano agored** (llachar) → **piano â chloch** → **celesta** (clychau metel melys) |
| **Mix** | Gweler [adran 8](#8-y-tanks-generadur-frost-strings-a-piano) |
| **Atmosphere** | Ar sero, atsain yn unig. O 2% i fyny, faint o nodau: o frawddeg bob hyn a hyn i law araf |
| **Warp** | **Y cywair**, gyda'r nodyn yn y canol: wythfed islaw → islaw a'r nodyn → **y nodyn** → y nodyn ac uwchben → wythfed uwchben |
| **Freeze** | Atsain yn unig: mae'r ystafell yn rhewi. Gyda'r generadur: mae'r nodau a glywyd yn cael eu cadw ac mae'r piano'n dal i fyrfyfyrio drostynt |

**Y goleuadau:** mae'r lliw yn dilyn Blur: pinc llychlyd (anadl) → mêl (ffelt) → ambr → ifori (agored) → perl (celesta). Mae pob nodyn yn goleuo dot hufen ar y LED ar gyfer ei draw, â gwreichionen fach ar drawiad y morthwyl.

**Gyda Clock:** mae'r nodau'n cael eu geni ar y curiadau. Mae'r brawddegau a'r distawrwydd yn aros yr un fath, ond wedi'u cyfrif mewn curiadau.

### 7.3 Chapel — *stone echoes*

![Chapel](panels/modos/7-Chapel-escuro.png)

**Atsain fer ac agos.** Curo dwylo mewn capel gwag: mae'r waliau'n ateb. Adlais clir ar bob ochr, yn bownsio rhyngddynt; gyda phob bownsiad mae'n mynd yn dywyllach, yn lletach ac yn feddalach, nes toddi i'r gynffon garreg.

| Bwlyn | Ar Chapel |
|---|---|
| **Time** | Pa mor hir mae popeth yn para (y gynffon a'r adleisiau), o 0.2 i 4 eiliad |
| **Reflect** | **Y pellter i'r waliau**: o adlais cyflym (45 ms, cell garreg) i adleisiau ar wahân (300 ms, capel mawr: "helo… helo…") |
| **Blur** | **Y tâp**: glân (marmor: adleisiau clir, llachar) → tâp (mae'r adleisiau'n crynu ac yn cynhesu) → casét treuliedig (maen nhw'n crynu'n fawr, yn colli bas a threbl ac weithiau'n diflannu am eiliad). Mae pob adlais yn mynd yn ôl drwy'r tâp: pob un yn fwy treuliedig na'r un o'i flaen |
| **Mix** | Sych/gwlyb |
| **Atmosphere** | **Y pellter**: yn agos, adleisiau cryf a chlir; ymhell, distawrwydd yn gyntaf, dim ymosodiad, bron dim ond cynffon, fel pe bai'r sain yn dod o ystafell arall |
| **Warp** | **Llais y capel**: mae'r adleisiau'n canu llafariad, heb newid y traw. Yn y canol, y capel arferol. I'r chwith, "o" yna "ŵ" (tywyll a chrwn); i'r dde, "a" yna "e" (llachar, côr pell). Mae LFO araf ar y CV yn symud o lafariad i lafariad |
| **Freeze** | Mae popeth yn rhewi: mae'r adleisiau'n dal i fynd a dod am byth |

**Y goleuadau:** pinc eog. Mae pob nodyn yn lansio golau sy'n bownsio rhwng y waliau yn amser yr adleisiau go iawn, bob tro'n nes at y canol. Gydag Atmosphere, mae'r golau'n symud i ffwrdd ac mae cannwyll yn aros yn y cefn, yn crynu.

**Gyda Clock:** mae'r adleisiau'n cloi i'r tempo: y curiad wedi'i rannu â 2, 4, 8 neu 16 (mae Reflect yn dewis y rhaniad).

**Man hyfryd:** marmor (Blur ar sero) gyda Reflect yn uchel: adleisiau ar wahân sy'n canu am amser hir ac yn toddi i'r gynffon.

### 7.4 Relic — *an ode to classic studio reverbs*

![Relic](panels/modos/8-Relic-escuro.png)

**Atsain fer ac agos**, teyrnged i atseiniau clasurol y stiwdio: y plât dur, y ddalen aur a'r sbring. Mae'n dechrau ar unwaith, yn drwchus, heb adleisiau ar wahân, â threbl sidanaidd ac ychydig o fas: yr atsain "onest" ar gyfer lleisiau, padiau a nodau unigol.

| Bwlyn | Ar Relic |
|---|---|
| **Time** | Y pylu, o 0.5 i 8 eiliad |
| **Reflect** | Maint y plât a lled y stereo |
| **Blur** | **Ducking y stiwdio.** Ar sero, i ffwrdd. Wrth ei droi i fyny, mae'r plât yn cilio tra byddwch yn chwarae ac yn agor yn y seibiau: mae alawon yn aros yn glir, hyd yn oed gyda chynffonnau hir. Mae'n dric cymysgu clasurol. Gyda Blur yn uchel a Mix i'r eithaf, mae'r plât yn gostwng cryn dipyn tra byddwch yn chwarae (tua 11 dB): dyna'r effaith, nid colli lefel |
| **Mix** | Sych/gwlyb |
| **Atmosphere** | **Rhag-oedi tâp**, o 0 i 150 ms (yn gwahanu'r nodyn oddi wrth y gynffon), â wow a fflyter ysgafn iawn |
| **Warp** | **Y defnydd**, yn ddi-dor: dalen ddur (chwith: llydan a sidanaidd) → dalen aur (canol: llai, mwy trwchus a mwy llachar) → sbring (dde: "boing" tywyll, canol y sbring, â'r plât oddi tano) |
| **Freeze** | Mae'r plât (a'r sbring) yn rhewi |

**Y goleuadau:** mae'r lliw yn dilyn y defnydd: arian siampên (dur) → siampên (aur) → efydd rhosliw (sbring).

**Gyda Clock:** mae'r rhag-oedi'n cloi i'r tempo. Mae Atmosphere yn dewis y ffracsiwn o'r curiad: 0, 1/16, 1/8, 3/16 neu 1/4.

**I ddechrau:** Warp yn y canol (aur), Time 2 i 3 eiliad, Blur yn y canol (mae'r plât yn anadlu o gwmpas y gerddoriaeth), Atmosphere ychydig uwchben sero (20 i 40 ms o rag-oedi). Dyma'r plât clasurol ar gyfer lleisiau a phadiau. Gyda'r sbring a churiad sych, sain hen fwyhadur.

---

## 8. Y tanks generadur: Frost, Strings a Piano

Efallai mai dyma ran harddaf y modiwl. Mae tri tank yn **atsain a generadur sain ar yr un pryd**: mae'r generadur yn gwrando ar yr hyn rydych chi'n ei chwarae ac yn creu seiniau newydd ar y nodau hynny. Gronynnau **Frost**, tannau **Strings** a nodau **Piano** ydyn nhw. Maen nhw'n chwarae'n **gynhyrchiol** (ar eu pennau eu hunain, ar hap, pan fydd y gerddoriaeth yn galw) neu **mewn amser**, gyda'r modifier Clock (ar grid eich cerddoriaeth). Ar y tri, mae **Atmosphere** yn troi'r generadur ymlaen ac i ffwrdd, ac mae'r modiwl yn gweithio mewn dwy ffordd.

**1. Atsain yn unig (Atmosphere ar sero).** Mae'r generadur i ffwrdd ac mae'r tank yn atsain arferol: mae eich cerddoriaeth yn mynd i mewn i ofod y tank ac mae Mix yn sych/gwlyb o 0 i 100%. Gyda Mix i'r eithaf rydych chi'n clywed yr atsain yn unig, byth ddistawrwydd.

**2. Atsain + generadur (Atmosphere uwchben sero).** Ar ddechrau'r bwlyn (o 2%) mae'r seiniau cyntaf yn ymddangos, yn brin; mae gweddill y bwlyn yn penderfynu faint. Mae eich cerddoriaeth yn dal i fynd drwy ofod y tank ac mae'r seiniau a grëwyd yn ymuno â hi. Mae Mix yn ennill ail hanner:

- **O 0 i 50%**: sych/gwlyb arferol. Y sain sych, atsain eich cerddoriaeth a'r seiniau a grëwyd.
- **O 50 i 100%**: mae eich cerddoriaeth yn gadael yr atsain yn raddol. O 95% o'r bwlyn mae **dim ond y seiniau a grëwyd** (a'r gofod o'u cwmpas). Dyma lle mae'r modiwl yn troi'n offeryn: telyn, piano neu lwch sêr yn chwarae ar eu pennau eu hunain dros eich harmoni.

| | Atsain yn unig (Atmosphere ar sero) | Atsain + generadur (Atmosphere uwchben sero) |
|---|---|---|
| **Mix** | Sych/gwlyb o 0 i 100% | Sych/gwlyb hyd at 50%; o 50 i 100%, mae eich cerddoriaeth yn gadael yr atsain ac mae'r seiniau a grëwyd yn aros |
| **Time** | Pylu'r atsain | Frost: pylu'r atsain. Strings a Piano: pa mor hir mae pob nodyn a grëwyd yn para |
| **Reflect** | Maint y gofod | Maint y gofod (ar Strings a Piano, hefyd pylu'r ystafell) |
| **Freeze** | Mae'r atsain yn rhewi | Mae'r hyn a glywodd y modiwl yn cael ei gadw ac mae'r generadur yn dal i chwarae drosto |

Mae'r newid rhwng y ddwy ffordd yn llyfn: gallwch droi Atmosphere yng nghanol darn heb gliciau na neidiau.

**Syniadau ar gyfer chwarae:**

- Dechreuwch gydag Atmosphere ar sero (atsain agos) ac agorwch y generadur yn araf: mae'r nodau cyntaf yn ymddangos fesul un.
- **Mix i'r eithaf ac Atmosphere ar sero**: yr atsain yn unig, heb y sain sych (defnyddiol ar send).
- **Mix i'r eithaf ac Atmosphere yn uchel**: y generadur yn unig. Mae'r sain sych ac atsain eich cerddoriaeth yn diflannu, ac mae'r delyn, y piano neu'r gronynnau'n aros.

---

## 9. Freeze, Purge a Reset

![](cores/painel-freeze.svg) **Freeze** (botwm neu gât): mae'r gynffon yn hongian yn yr awyr, yn sefydlog am byth, ac mae beth bynnag rydych chi'n ei chwarae drosti'n mynd drwy'r sain sych. Mae LED y botwm yn troi'n goch ![](cores/freeze-ligado.svg). Pwyswch eto (neu anfonwch gât arall) i'w rhyddhau.

- Ar y tanks generadur, mae Freeze yn cadw'r nodau a glywyd ac mae'r generadur yn dal i chwarae drostynt.
- Mae'r modifier Reverse yn gweithio gyda Freeze: mae'r gynffon wedi'i rhewi'n chwarae tuag yn ôl.

**Purge** (**Shift + Freeze**): mae'r gynffon yn pylu mewn 0.3 eiliad, heb glic, ac mae Freeze yn diffodd. Mae LED Freeze yn fflachio'n wyn ![](cores/freeze-purge.svg). Mae'r nodau nesaf yn swnio fel mewn atsain newydd ei throi ymlaen.

**Reset** (**daliwch Shift + Freeze am 3 eiliad**): mae Purge yn digwydd cyn gynted ag y byddwch yn pwyso; os daliwch ati, ar ôl 3 eiliad mae popeth nad yw'r bwlynnau'n ei ddangos yn mynd yn ôl i'r rhagosodiad:

- mae'r **hidlydd** yn mynd yn ôl i'r canol (i ffwrdd);
- mae'r **modifier** yn diffodd (mae'r modifier a ddewiswyd yn aros wedi'i ddewis);
- mae tempo **Pulse** yn mynd yn ôl i 15 BPM a thempo **Clock** i 60 BPM.

Mae'r tank yn aros yr un fath. Mae LED Freeze yn fflachio **3 gwaith yn felyn** ![](cores/freeze-reset.svg) i gadarnhau, ac mae'r arc yn ysgubo'n wyn o'r canol i'r pennau. Dyma'r ystum "dechrau o'r dechrau" heb ddiffodd y rac.

---

## 10. Y modifiers: Shift + Reverse

Mae'r modifiers yn gweithio ar y tank a ddewiswyd: maen nhw'n gwneud i'r gynffon ddisgyn, codi, anadlu, chwarae tuag yn ôl neu symud mewn amser. Maen nhw'n gweithio gyda phob tank. Mae'r botwm **Reverse** yn troi'r modifier a ddewiswyd ymlaen ac i ffwrdd.

I ddewis y modifier:

1. Daliwch **Shift**.
2. Pwyswch **Reverse**: mae pob pwysiad yn symud i'r modifier nesaf. Mae'r LED yn dangos y lliw.
3. Gollyngwch **Shift**. Mae'r LED yn fflachio ddwywaith i gadarnhau.

| Modifier | Lliw | Beth mae'n ei wneud |
|---|---|---|
| **Descend** | ![](cores/mod-descend.svg) coch | Mae'r gynffon gyfan yn llithro'n llyfn i lawr wythfed (dros 1.5 eiliad). Pan fyddwch yn ei ddiffodd, mae'n dod yn ôl yr un ffordd. Gyda'r shimmer, mae'n swnio fel cord o wythfedau, o'r isel i'r llachar |
| **Ascend** | ![](cores/mod-ascend.svg) melyn | Mae'r nodau'n ennill halo un a dau wythfed i fyny, ac mae'r gynffon yn ymestyn: mae'r sain yn codi i'r awyr. Dim ond ar nodau a chwaraewyd ar ôl i chi ei droi ymlaen mae'n gweithio |
| **Horizon** | ![](cores/mod-horizon.svg) gwyn | Descend ac Ascend gyda'i gilydd: mae'r halo'n codi a'r gynffon yn disgyn. Y llinell lle mae'r dyfnder yn cwrdd â'r awyr |
| **Pulse** | ![](cores/mod-pulse.svg) magenta | Mae'r gynffon yn anadlu i gloc (gweler [adran 11](#11-tempo-pulse-a-clock)) |
| **Reverse** | ![](cores/mod-reverse.svg) syan | Mae'r gynffon gyfan yn chwarae tuag yn ôl: mae pob sain yn chwyddo yn lle pylu. Mae **Time** yn dewis maint y tonnau (Time isel: darnau 0.5 eiliad, cyflym; Time uchel: tonnau 2 eiliad, araf a llydan) |
| **Clock** | ![](cores/mod-clock.svg) gwyrdd | Mae pob tank yn rhoi ei ddigwyddiadau mewn amser (gweler [adran 11](#11-tempo-pulse-a-clock)) |

Gyda'r modifier ymlaen, mae LED Reverse yn goleuo yn lliw'r modifier; i ffwrdd, mae'n aros yn dywyll. Mae'r modifier a ddewiswyd yn cael ei gadw.

---

## 11. Tempo: Pulse a Clock

Mae'r modifiers **Pulse** a **Clock** yn dilyn tempo. Mae tair ffordd o'i roi:

- **Cloc ar gât Reverse.** Mae pob pwls yn un curiad (1:1). Dim ond gosod y tempo mae'r cloc: dydy e ddim yn troi'r modifier ymlaen nac i ffwrdd. Os bydd y cloc yn stopio, mae'r modiwl yn parhau ar y tempo olaf. I rannu neu luosi'r tempo, defnyddiwch fodiwl arall o'i flaen.
- **Tap tempo ar y botwm Reverse**: mae tri thap neu fwy yn olynol (hyd at 4.5 eiliad ar wahân) yn gosod y tempo. Mae un neu ddau dap yn troi'r modifier ymlaen ac i ffwrdd, fel arfer.
- **Dim byd o gwbl**: mae Pulse yn rhedeg ar **15 BPM** (cylch 4 eiliad, cyflymder anadl wrth orffwys) a Clock ar **60 BPM**.

Dydy'r tempo ddim yn cael ei gadw: pan fyddwch yn gadael Pulse neu Clock (neu gyda Reset), mae'n mynd yn ôl i'r rhagosodiad.

### Pulse

Mae'r gynffon yn anadlu mewn ton ddi-dor, gynnil. Ar bob curiad mae'n suddo'n araf am draean o'r amser (i lawr i tua −3.7 dB) ac yn chwyddo'n ôl am y gweddill. Mae'r botwm yn anadlu gyda hi.

### Clock

Mae pob tank yn rhoi **mewn amser** pa bynnag ddigwyddiadau sydd ganddo eisoes. Ar y tanks generadur, mae hyn yn rhoi dwy ffordd i chi chwarae: **cynhyrchiol** (dim Clock: mae'r nodau'n cael eu geni ar hap, pan fydd y gerddoriaeth yn galw) a **mewn amser** (gyda Clock: mae'r nodau'n cael eu geni ar grid y tempo, wedi'u cydamseru â'ch cerddoriaeth).

| Tank | Gyda Clock |
|---|---|
| Halo | mae'r shimmer yn blodeuo ar y curiad |
| Aether | mae'r cwmwl yn chwyddo ar bob curiad |
| Abyss | mae adleisiau'r sonar yn cloi i'r tempo |
| Frost | un gronyn ar y curiad a rhaeadr ar ei ôl |
| Strings | mae'r tannau'n cael eu geni ar y curiadau (dim, un, neu gord wedi'i strymio) |
| Piano | mae'r nodau'n cael eu geni ar y curiadau |
| Chapel | mae'r adleisiau'n cloi i'r tempo (mae Reflect yn dewis rhaniad y curiad) |
| Relic | mae'r rhag-oedi'n cloi i'r tempo (mae Atmosphere yn dewis y ffracsiwn o'r curiad) |

Gydag Atmosphere ar sero, mae'r tanks yn aros yn atsain arferol gyda Clock hefyd, ac eithrio Abyss a Chapel, lle mae Clock yn gweithio ar yr adleisiau.

Mae'r botwm yn fflachio'n dyner: ar bob curiad hyd at 120 BPM, bob 2 guriad hyd at 180 BPM a bob 4 curiad uwchlaw hynny.

---

## 12. Yr hidlydd: Shift + Blur

Hidlydd tebyg i DJ ar gyfer "tôn" yr atsain, ar bob tank. Dim ond ar y sain wlyb mae'n gweithio: mae'r sain sych yn pasio heb ei chyffwrdd.

- **Yn y canol: i ffwrdd.** Mae'r sain yn aros yn union yr un fath.
- **I'r chwith: torri'r trebl.** Mae'r gynffon yn tywyllu, nes mai dim ond gwaelod cynnes sydd ar ôl (250 Hz ar ddiwedd y bwlyn).
- **I'r dde: torri'r bas.** Mae'r gynffon yn ysgafnhau, nes mai dim ond y disgleirdeb sydd ar ôl (2.5 kHz ar ddiwedd y bwlyn).

Does ganddo ddim cyseiniant: mae'n tywyllu neu'n ysgafnhau, byth yn chwibanu. Gallwch ei droi yng nghanol darn heb gliciau.

**Sut i'w ddefnyddio:**

1. Daliwch **Shift** a symudwch **Blur** ychydig. Mae'r arc nawr yn dangos yr hidlydd:
   - ![](cores/filtro-desligado.svg) **i ffwrdd**: y ddau LED canol mewn gwyn meddal;
   - ![](cores/filtro-agudos.svg) **yn torri'r trebl**: ambr, yn tyfu o'r canol i'r chwith, yn ddyfnach po fwyaf mae'n ei dorri;
   - ![](cores/filtro-graves.svg) **yn torri'r bas**: glas rhew, yn tyfu o'r canol i'r dde, yn oleuach po fwyaf mae'n ei dorri.

   Mae'r golau'n anadlu'n araf, fel y gallwch weld bod yr arc yn dangos yr hidlydd.
2. **Dal yr hidlydd.** Mae'r bwlyn lle gadawoch chi Blur, nid lle mae'r hidlydd. Mae dot gwyn gwan yn dangos lle mae'r bwlyn: trowch ef at olau'r hidlydd. Pan fydd yn cyrraedd, mae'r arc yn disgleirio ac mae'r hidlydd yn dilyn y bwlyn o hynny ymlaen. Felly dydy'r hidlydd byth yn neidio.
3. Gollyngwch **Shift**. Mae Blur yn aros ar ei hen werth nes i'r bwlyn basio drwyddo eto (codi, fel Mix).

**Manylion:**

- **Dydy'r hidlydd ddim yn cael ei gadw**: mae'n cychwyn i ffwrdd pan fyddwch yn troi'r rac ymlaen ac yn mynd yn ôl i ffwrdd pan fyddwch yn newid tank. Mae **Reset** hefyd yn ei ddiffodd (gweler [adran 9](#9-freeze-purge-a-reset)).
- Y tu allan i Shift does dim golau ar gyfer yr hidlydd: rydych chi'n ei glywed.
- Mae'r hidlydd yn anwybyddu CV Blur.

---

## 13. Y goleuadau

Mae'r arc o chwe LED yn dangos y tank a beth mae'r bwlynnau'n ei wneud, mewn ffordd dawel, gynnil.

- **Y lliw** yw lliw'r tank (gweler y tabl yn [adran 1](#1-beth-yw-e)). Ar sawl tank mae'n newid gyda Warp, Atmosphere neu Blur (gweler pob tank).
- **Mae'r disgleirdeb yn dilyn Mix**: sych = llinellau meddal; gwlyb = disgleirdeb llawn.
- **Mae'r anadlu'n dilyn Time**: cylch 2 eiliad gyda Time byr, 10 eiliad gyda Time hir.
- **Mae'r pefrio'n dilyn Reflect**: mewn gofod mwy, mwy o sêr yn pefrio, yn arafach.
- **Mae pob nodyn yn lansio pwynt o oleuni** sy'n rhedeg ar hyd yr arc o'r chwith i'r dde. Mae nodau uchel yn disgleirio'n fwy; os bydd y nodyn yn stopio, mae'r pwynt yn pylu. Gyda gât Reverse (y tu allan i Pulse a Clock), mae pob gât hefyd yn lansio pwynt.
- **Gyda Shift**: mae troi Mix yn dangos lliw'r tank sy'n cael ei ddewis; mae symud Blur yn dangos yr hidlydd (gweler [adran 12](#12-yr-hidlydd-shift--blur)).

Y botymau:

| LED | Beth mae'n ei ddangos |
|---|---|
| ![](cores/painel-freeze.svg) **Freeze** | ![](cores/freeze-ligado.svg) coch = wedi rhewi; ![](cores/freeze-purge.svg) fflach wen = Purge; ![](cores/freeze-reset.svg) 3 fflach felen = Reset |
| ![](cores/painel-reverse.svg) **Reverse** | ![](cores/mod-descend.svg) ![](cores/mod-ascend.svg) ![](cores/mod-horizon.svg) ![](cores/mod-pulse.svg) ![](cores/mod-reverse.svg) ![](cores/mod-clock.svg) lliw'r modifier pan fydd ymlaen; gyda Shift wedi'i ddal, y modifier sy'n cael ei ddewis |

---

## 14. Cychwyniadau arbennig

Daliwch fotwm wrth i chi droi'r rac ymlaen:

- **Shift**: mae'r modiwl yn cychwyn ar **Halo**. Allanfa frys yw hon, rhag ofn i ryw tank adael y modiwl heb ymateb. Nes i chi ollwng Shift, mae'n cael ei anwybyddu.
- **Freeze**: **modd diagnostig**. Mae'r arc yn dangos faint o'r prosesydd sy'n cael ei ddefnyddio: gwyrdd hyd at 70%, ambr hyd at 90%, coch uwchlaw hynny (yn agos at 100% efallai y clywch chi gracio). Gyda Shift wedi'i ddal, mae'r arc yn mynd yn ôl i'r arfer. I adael, diffoddwch y rac a'i droi ymlaen eto.

---

## 15. Ryseitiau

> *Bydd yr adran hon yn tyfu gyda hoff osodiadau'r bobl sy'n chwarae'r modiwl.*

- **Shimmer nefolaidd** (Halo): Time ar ddwy ran o dair, Atmosphere yn y canol, Warp ychydig i'r dde (mae'r wythfed i fyny'n mynd i mewn i'r gynffon), Blur ar sero. Nodau araf, unigol.
- **Yr awyr agored** (Halo): Atmosphere ar dri chwarter neu fwy, Time hir. Mae'r wythfedau'n cyrraedd yn araf a dydy'r gynffon byth yn gorffen.
- **Organ eglwys gadeiriol** (Halo): Warp i'r chwith (yr wythfed islaw), Atmosphere yn y canol, Time hir. Cordiau hir.
- **Nodau sy'n goleuo** (Halo): Blur ar ddwy ran o dair. Mae'r nodau'n colli eu hymosodiad ac yn blodeuo y tu mewn i'r halo, fel pad yn cael ei eni o bob nodyn.
- **Llwch sêr** (Frost): Mix i'r eithaf, Blur yn uchel, Warp yn y canol, Atmosphere yn y canol.
- **Telyn gynhyrchiol** (Strings): Atmosphere yn isel, Blur ar sero, Mix ar 75% a dilyniant araf o gordiau.
- **Sielo** (Strings): Warp i'r chwith, Blur i'r eithaf (â bwa), Reflect yn uchel.
- **Piano yn y niwl** (Piano): Blur ar ffelt (chwarter y bwlyn), Atmosphere yn isel, Time hir (y pedal), Mix ar 75%.
- **Capel marmor** (Chapel): Blur ar sero, Reflect yn uchel, Time hir.
- **Y plât clasurol** (Relic): Warp yn y canol, Time 2 i 3 eiliad, Atmosphere 20 i 40 ms.
- **Yr alaw sy'n anadlu** (Relic): Blur yn y canol. Mae'r plât yn cilio tra byddwch yn chwarae ac yn agor yn y seibiau.
- **Byd wedi rhewi** (Frost): y modifier Reverse (syan) + Freeze. Mae'r gronynnau'n chwarae tuag yn ôl, yn ddiddiwedd.
- **Ymhell i ffwrdd** (unrhyw tank): yr hidlydd ychydig i'r chwith (Shift + Blur). Mae'r gynffon yn tywyllu ac yn ymddangos fel pe bai'n dod o ystafell arall.

---

## 16. Manylebau

- Platfform: Qu-Bit Aurora (Daisy, STM32H750), sain ar 48 kHz.
- Mewnbwn stereo (mae'r atsain yn derbyn y swm mono); allbwn stereo.
- Wyth tank a chwe modifier; mae'r tank a'r modifier a ddewiswyd yn cael eu cadw yng nghof y modiwl.
- Hidlydd tebyg i DJ ar y gynffon (Shift + Blur), ar bob tank.
- CV ar bob bwlyn (yn adio at y bwlyn). Mae CV Warp wedi'i galibro mewn V/oct.
- Cyfyngydd meddal ar yr allbwn: dim ystumio digidol, hyd yn oed gyda mewnbynnau poeth.
