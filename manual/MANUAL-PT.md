# Celestial Reverb — Manual

*Firmware alternativo para o Qu-Bit Aurora, por Miguel Oliveira.*  
*Versão 1.0, lançada a 13 de dezembro de 2026.*

*[English](MANUAL-EN.md) · [Español](MANUAL-ES.md) · [Français](MANUAL-FR.md) · [Cymraeg](MANUAL-CY.md)*

![Os oito tanks](panels/oito-modos.png)

---

## Índice

1. [O que é](#1-o-que-é)
2. [Instalar](#2-instalar)
3. [O painel num relance](#3-o-painel-num-relance)
4. [Primeiros passos](#4-primeiros-passos)
5. [Escolher o tank: Shift + Mix](#5-escolher-o-tank-shift--mix)
6. [Os tanks do céu](#6-os-tanks-do-céu): Halo, Aether, Abyss, Frost
7. [Os tanks da terra](#7-os-tanks-da-terra): Strings, Piano, Chapel, Relic
8. [Os tanks com gerador: Frost, Strings e Piano](#8-os-tanks-com-gerador-frost-strings-e-piano)
9. [Freeze, Purge e Reset](#9-freeze-purge-e-reset)
10. [Os modifiers: Shift + Reverse](#10-os-modifiers-shift--reverse)
11. [Tempo: Pulse e Clock](#11-tempo-pulse-e-clock)
12. [O filtro: Shift + Blur](#12-o-filtro-shift--blur)
13. [As luzes](#13-as-luzes)
14. [Arranques especiais](#14-arranques-especiais)
15. [Receitas](#15-receitas)
16. [Especificações](#16-especificações)

---

## 1. O que é

O Celestial Reverb transforma o Aurora num reverb para música ambient: sons celestiais e etéreos, para tocar devagar, para música generativa ou para dar espaço a qualquer voz do rack.

Há duas famílias de escolhas, e convém conhecê-las pelo nome:

- **Os tanks** (Shift + Mix): o reverb em si. Oito espaços, cada um com o seu carácter, a sua cor e o seu papel para cada knob.
- **Os modifiers** (Shift + Reverse): seis maneiras de mexer no tank escolhido: fazê-lo descer, subir, respirar, tocar ao contrário ou andar em tempo. O botão **Reverse** liga e desliga o modifier escolhido.

Diz-se assim: *"no tank Halo, liga o modifier Horizon"*.

### Três tipos de tank

Os oito tanks dividem-se em três tipos, cada um com a sua maneira de tocar:

- **Reverbs longos** (Halo, Aether, Abyss): espaços enormes e caudas que podem durar até 30 s. O som que entra transforma-se em céu: oitavas que florescem, nuvens que crescem, um coro no fundo do mar.
- **Reverb + gerador de sons** (Frost, Strings, Piano): um tank de reverb com um **gerador** lá dentro. O módulo ouve as notas que tocas e **cria sons novos nessas notas**: partículas de luz, uma harpa e violinos, um piano de feltro. Tocam de forma **generativa** (sozinhos, ao acaso, quando a música pede) ou **em tempo**, com o modifier Clock (as notas nascem nas batidas). Nunca saem da tua harmonia. Com o Atmosphere a zero, o gerador cala-se e ficam um reverb normal (ver a [secção 8](#8-os-tanks-com-gerador-frost-strings-e-piano)).
- **Reverbs curtos e íntimos** (Chapel, Relic): espaços pequenos e próximos, que vestem o som sem o afogar. Uma capela de pedra com ecos que vão e vêm, e a placa e a mola dos estúdios antigos.

| Tipo | Tank | Subtítulo | Em poucas palavras | Cor |
|---|---|---|---|---|
| **Reverb longo** | **Halo** | *golden shimmer* | um hall largo e luminoso, com oitavas a florescer | ![](cores/tank-halo.svg) dourado |
| | **Aether** | *a palette of skies* | uma nuvem grande e clara, com cinco céus | ![](cores/tank-aether.svg) azul-céu |
| | **Abyss** | *voices from the deep* | o fundo do oceano, com um coro que se transforma | ![](cores/tank-abyss.svg) carmim |
| **Reverb + gerador** | **Frost** | *crystals of light* | um reverb longo que gera partículas de luz nas tuas notas | ![](cores/tank-frost.svg) prata-gelo |
| | **Strings** | *the singing strings* | uma sala que gera uma harpa (e violinos) nas tuas notas | ![](cores/tank-strings.svg) verde-esmeralda |
| | **Piano** | *a piano in the mist* | uma sala que gera um piano de feltro a improvisar sobre a tua harmonia | ![](cores/tank-piano.svg) âmbar |
| **Reverb curto** | **Chapel** | *stone echoes* | uma capela de pedra: ecos que vão e vêm | ![](cores/tank-chapel.svg) salmão rosado |
| | **Relic** | *an ode to classic studio reverbs* | a placa e a mola dos estúdios antigos | ![](cores/tank-relic.svg) champanhe |

No Shift + Mix, os tanks estão por esta ordem: Halo, Aether, Abyss e Frost na metade esquerda do knob (o **céu**: as caudas longas); Strings, Piano, Chapel e Relic na metade direita (a **terra**: os espaços curtos).

Algumas ideias que atravessam o módulo todo:

- **Nunca estridente.** Cada tank foi afinado para soar bonito em qualquer posição dos knobs. Se rodares tudo ao máximo, o som fica grande, mas não agressivo.
- **Cada knob muda alguma coisa que se ouve.** Os papéis mudam de tank para tank, mas a lógica é sempre parecida: o **Blur** mexe na textura, o **Atmosphere** acrescenta o "algo mais" do tank e o **Warp** muda a cor ou a altura.
- **As luzes contam o que se passa.** Cada nota lança um ponto de luz, cada tank tem a sua cor e cada knob tem um reflexo visual.

---

## 2. Instalar

1. Copia o ficheiro `.bin` do pacote (por exemplo, `CelestialReverb-1.0.bin`) para uma pen USB. **Tem de ser o único ficheiro `.bin` na pen.**
2. Com o rack desligado, liga a pen ao Aurora.
3. Liga o rack. O Aurora instala o firmware e arranca no Celestial Reverb.

O tank e o modifier escolhidos ficam guardados: depois de desligar o rack, o módulo volta como estava. O filtro não fica guardado: arranca sempre desligado.

**Para voltar ao firmware original da Qu-Bit**, faz o mesmo com o `.bin` oficial (por exemplo, a versão 1.4.4).

---

## 3. O painel num relance

![O painel (Halo)](panels/modos/1-Halo-escuro.png)

### Knobs (cada um com a sua entrada de CV, que soma ao knob)

| Knob | O que faz, em geral | Com o Shift |
|---|---|---|
| **Time** | Quanto dura o reverb. Nos tanks do céu, de 1 s a 30 s; nos da terra, cada tank tem a sua escala | — |
| **Reflect** | O tamanho do espaço (e, em alguns tanks, a largura do estéreo) | — |
| **Blur** | A textura. É o knob que mais muda de papel de tank para tank | **O filtro** (ver a [secção 12](#12-o-filtro-shift--blur)) |
| **Mix** | Seco/molhado | **Escolhe o tank** |
| **Atmosphere** | O "algo mais" de cada tank: shimmer, florescer, canto, partículas, cordas, notas de piano, distância, pré-delay | — |
| **Warp** | A cor ou a altura: oitavas, céus, materiais, vogais. A entrada de CV é **V/oct** (1 V = 12 meios-tons = um quinto do knob) | — |

### Botões

| Botão | Sozinho | Com o Shift |
|---|---|---|
| ![](cores/painel-freeze.svg) **Freeze** | Congela a cauda (e volta a soltá-la) | **Purge**: apaga a cauda em 0,3 s. Segurar 3 s: **Reset** |
| ![](cores/painel-reverse.svg) **Reverse** | Liga e desliga o modifier escolhido | **Escolhe o modifier** (ver a [secção 10](#10-os-modifiers-shift--reverse)) |
| **Shift** | — | Segura-o e roda o **Mix** (tank) ou o **Blur** (filtro), ou carrega no **Reverse** (modifier) ou no **Freeze** (Purge e Reset) |

### Entradas de gate

| Gate | O que faz |
|---|---|
| ![](cores/painel-freeze.svg) **Freeze** | Cada gate liga ou desliga o Freeze |
| ![](cores/painel-reverse.svg) **Reverse** | Nos modifiers **Pulse** e **Clock**, é o clock. Nos outros, cada gate lança um ponto de luz (para as luzes seguirem um sequenciador) |

### Áudio

- **Entrada estéreo.** O reverb recebe a soma das duas entradas (mono); o som seco continua estéreo.
- **Saída estéreo.** A soma do seco com o reverb passa por um limitador suave: o módulo não distorce, mesmo com entradas quentes e caudas longas.
- **Porta de ruído na entrada.** Sem som a entrar, o reverb fica em silêncio, em vez de transformar o ruído de fundo numa cauda contínua.

---

## 4. Primeiros passos

1. Liga uma voz (um oscilador com envelope, um sintetizador, uma guitarra) à entrada, e as saídas ao teu misturador.
2. O módulo arranca no **Halo** (ou no último tank que usaste).
3. **Para sentir o Halo logo à primeira:** põe todos os knobs ao meio-dia, exceto o **Warp**, às 10 horas. Carrega no **Reverse** para ligar o modifier **Descend** (é o que vem escolhido). Toca notas soltas.
4. Sobe o **Atmosphere**: as oitavas começam a florescer depois de cada nota. Passa dos 50% e o céu abre-se.
5. Roda o **Warp** devagar: para a direita, o halo sobe; para a esquerda, ganha uma oitava abaixo.
6. Carrega no **Freeze**: a cauda fica suspensa e podes tocar por cima dela.
7. **Shift + Freeze** apaga a cauda, para começares de novo.

Depois experimenta outros tanks com **Shift + Mix** (secção seguinte).

---

## 5. Escolher o tank: Shift + Mix

1. Segura o **Shift**.
2. Roda o **Mix**. O knob está dividido em oito zonas, pela ordem da tabela da [secção 1](#1-o-que-é): a metade esquerda é o **céu**, a direita é a **terra**.
3. Enquanto escolhes, o arco todo acende na cor do tank, e a cor desliza de um tank para o outro.
4. Larga o **Shift**. O arco faz um duplo pulso na cor do tank novo, a cauda antiga apaga-se em 0,3 s e o tank novo começa limpo. O Freeze desliga-se e o filtro volta a desligado.

Alguns pormenores:

- **Pick-up do Mix.** Enquanto escolhes, o Mix deixa de mexer no seco/molhado. Ao largar o Shift, o Mix fica parado no valor antigo até o knob voltar a passar por lá. Assim, o volume nunca salta.
- **Toques no Shift não mudam o tank.** O Mix tem de se mexer um pouco com o Shift seguro para contar como escolha. Podes usar o Shift para o Purge ou para os modifiers sem medo.
- **O tank fica guardado** e volta igual quando ligares o rack.

---

## 6. Os tanks do céu

Os quatro tanks de caudas longas: três reverbs longos (Halo, Aether, Abyss) e um reverb longo com gerador (Frost). O **Time** vai de **1 s a 30 s**, numa curva que dá mais resolução aos tempos curtos.

### 6.1 Halo — *golden shimmer*

![Halo](panels/modos/1-Halo-escuro.png)

**Um reverb longo.** Um hall largo e luminoso. As oitavas florescem depois da nota: a nota soa limpa primeiro e as oitavas chegam depois, uma a uma, como uma escada a subir. É o primeiro tank, aquele onde o Celestial Reverb começou, e a porta de entrada no módulo.

| Knob | No Halo |
|---|---|
| **Time** | O decay, de 1 s a 30 s |
| **Reflect** | O tamanho, de hall grande a hall enorme. Ao rodar, a afinação desliza um pouco, como numa fita |
| **Blur** | **A névoa.** A zero, desligada: o Halo nítido. Ao subir, as notas dissolvem-se: o ataque floresce numa nuvem e a nota acende devagar dentro do halo (até cerca de 1,5 s no fim do knob). No fim, os agudos ganham um brilho de cristal |
| **Mix** | Seco/molhado |
| **Atmosphere** | **O shimmer**: as oitavas sobem em cascata dentro da cauda. A zero, um hall limpo. **De 50 a 100%, o céu abre-se**: as oitavas florescem mais devagar (algumas chegam só depois de 0,7 s), a cauda fica mais longa e as oitavas mais macias. Mais vasto, nunca mais agudo nem mais alto |
| **Warp** | **O registo do halo.** Ao centro, o Halo puro. Para a direita, o halo sobe: primeiro uma oitava acima, depois a oitava e quinta, por fim duas oitavas acima, difusas e dentro da própria cauda. Para a esquerda, uma oitava abaixo, quente, como um órgão |
| **Freeze** | A cauda congela, estável para sempre. O shimmer deixa de criar oitavas novas: o brilho que já existia fica suspenso |

**As luzes:** dourado. O Atmosphere leva o dourado para um tom rosado (aurora). O Warp leva-o para um dourado-branco pálido à direita e para um âmbar fundo à esquerda.

**Com o Clock:** o shimmer floresce na batida. A oitava acende logo depois de cada batida e apaga-se até à seguinte.

### 6.2 Aether — *a palette of skies*

![Aether](panels/modos/2-Aether-escuro.png)

**Um reverb longo.** Uma nuvem grande e clara, inspirada no reverb do Clouds. O Warp percorre cinco céus diferentes.

| Knob | No Aether |
|---|---|
| **Time** | O decay, de 1 s a 30 s |
| **Reflect** | O tamanho da nuvem |
| **Blur** | **A matéria.** De 0 a 50%, de lisa a densa e brilhante. De 50 a 100%, a nuvem passa a tocar **ao contrário** |
| **Mix** | Seco/molhado |
| **Atmosphere** | **O florescer.** Depois da nota, a nuvem cresce durante alguns segundos antes de descer |
| **Warp** | **O céu**: **Limpo**, **Seda** (um coro), **Aurora** (uma oitava acima), **Abismo** (uma oitava abaixo), **Tempestade** (a nuvem balança). Um LFO lento no CV faz a nuvem viajar pelos céus |
| **Freeze** | A nuvem congela |

**As luzes:** azul-céu. O Warp leva-o para turquesa e o Atmosphere para um violeta suave. Ao mudar de céu com o knob, os primeiros LEDs pulsam: de 1 a 5, o número do céu.

**Com o Clock:** a nuvem incha a cada batida (cerca de 3 dB, subtil; com mais Atmosphere, mais).

### 6.3 Abyss — *voices from the deep*

![Abyss](panels/modos/3-Abyss-escuro.png)

**Um reverb longo.** O fundo do oceano: escuro, profundo, com um coro que se transforma à medida que se desce.

| Knob | No Abyss |
|---|---|
| **Time** | O decay, de 1 s a 30 s |
| **Reflect** | O tamanho (e o tempo entre os ecos do sonar) |
| **Blur** | **O sonar.** A nota volta em ecos escuros, de um lado para o outro, como os sinais do sonar de um submarino, e afunda-se na nuvem. De nenhum eco a muitos ecos desfocados |
| **Mix** | Seco/molhado |
| **Atmosphere** | **O canto.** A cauda ganha uma voz, sem afinação, que passa devagar de um "uuu" grave por "ooo" até "aaa" e volta (cerca de 11 s). O knob diz quanto da nuvem canta, sem mudar o volume |
| **Warp** | **A descida.** O coro à superfície, pleno; depois abre-se, afunda e dissolve-se. É contínuo: cada posição soa diferente |
| **Freeze** | O fundo congela |

**As luzes:** carmim (no fundo do mar, o vermelho é a primeira cor a desaparecer). O Warp escurece-o para cor de vinho. Com o canto, a cor respira com as vogais: mais clara e rosada no "aaa", mais escura no "uuu".

**Com o Clock:** os ecos do sonar ficam em tempo, e o pingue-pongue fica regular.

### 6.4 Frost — *crystals of light*

![Frost](panels/modos/4-Frost-escuro.png)

**Um reverb longo e um gerador de partículas de luz.** O tank é um reverb "constelação" (uma cauda feita de pontos que tremeluzem); dentro dele, o gerador cria partículas minúsculas a partir do último segundo de som, afinadas pelo Warp: poeira de estrelas a cintilar sobre as tuas notas. Toca de forma **generativa** (as partículas nascem ao acaso, mais ou menos densas conforme o Atmosphere) ou **em tempo**, com o modifier Clock (uma partícula na batida e uma cascata a seguir). Com o Atmosphere a zero, é só o reverb (ver a [secção 8](#8-os-tanks-com-gerador-frost-strings-e-piano)).

| Knob | No Frost |
|---|---|
| **Time** | O decay, de 1 s a 30 s |
| **Reflect** | O tamanho, e a abertura das partículas no estéreo |
| **Blur** | **O tamanho das partículas**: de purpurina minúscula, sem afinação, a gotas afinadas |
| **Mix** | Seco/molhado até 50%. De 50 a 100%, a tua nota sai do reverb e ficam as partículas |
| **Atmosphere** | **A densidade.** A zero, só o reverb. Depois, de partículas soltas (uma por segundo) a uma poeira contínua |
| **Warp** | **A altura das partículas**, com o centro na nota: oitava abaixo → metade uma oitava abaixo e metade na nota → **a nota** → oitava acima → oitava acima e oitava e quinta |
| **Freeze** | O reverb e a memória congelam; as partículas continuam a cintilar sobre o que ficou |

**As luzes:** prata-gelo. Cada partícula faz cintilar um LED em branco, como uma estrela. O Warp leva a cor para azul-aço à esquerda e para um lilás pálido à direita.

**Com o Clock:** uma partícula exatamente na batida, e uma cascata logo a seguir.

**Sítios bonitos:**
- **Mix no máximo, Blur alto e Warp ao centro**: fragmentos da nota original a cintilar entre as partículas.
- **Mix no máximo e Atmosphere baixo**: só os cliques, a purpurina e os cristais, sem a nota.
- **Frost + Freeze**: a nota congela na memória e as partículas continuam a nascer dela, sem fim.
- **Frost + o modifier Reverse + Freeze**: as partículas e a cauda congelada tocam ao contrário, sem fim. Os grãos crescem em vez de se apagarem.

---

## 7. Os tanks da terra

Os quatro tanks de espaços curtos: dois reverbs com gerador (Strings e Piano, cada um com a sua sala) e dois reverbs curtos e íntimos (Chapel e Relic). Cada um tem a sua escala de **Time**.

### 7.1 Strings — *the singing strings*

![Strings](panels/modos/5-Strings-escuro.png)

**Um reverb de sala e um gerador de cordas: uma harpa invisível.** O módulo ouve que notas a música está a tocar (e lembra-se dos últimos segundos) e toca cordas soltas nessas notas: dedilhadas (harpa, koto) ou com arco (violinos soltos no ar; violoncelos com o Warp em baixo). Toca de forma **generativa** (as cordas nascem ao acaso, quando a música pede) ou **em tempo**, com o modifier Clock (as cordas nascem nas batidas). Funciona em qualquer tom, sem configurar nada. Quando a música para, as cordas vão rareando e calam-se cerca de 3 s depois do silêncio. Com o Atmosphere a zero, o gerador cala-se e fica a sala, um reverb íntimo (ver a [secção 8](#8-os-tanks-com-gerador-frost-strings-e-piano)).

| Knob | Nas Strings |
|---|---|
| **Time** | Só reverb: o decay da sala, de 0,8 s a 8 s. Com gerador: quanto dura cada nota, de 0,4 s a 4 s (no arco, também quanto demora a crescer) |
| **Reflect** | O espaço: de uma sala pequena e próxima a uma sala grande onde as cordas se dissolvem; e a abertura no estéreo |
| **Blur** | **O gesto**: dedilhado (harpa, koto de nylon) → ataque suave → arco (a nota cresce, sustenta e desaparece, com o calor de uma caixa de violino) |
| **Mix** | Ver a [secção 8](#8-os-tanks-com-gerador-frost-strings-e-piano) |
| **Atmosphere** | A zero, só reverb. A partir de 2%, quantas cordas: de uma de vez em quando a uma nuvem densa |
| **Warp** | **A oitava das cordas**, com a nota ao centro: oitava abaixo → abaixo e a nota → **a nota** → a nota e acima → oitava acima |
| **Freeze** | Só reverb: a sala congela. Com gerador: as notas ouvidas ficam guardadas e as cordas continuam a nascer: uma harpa generativa sobre o acorde congelado |

**As luzes:** verde-esmeralda, de leitoso (dedilhado) a limpo (arco). Cada corda acende o LED da sua nota (Dó e Dó# no 1.º, …, Lá# e Si no 6.º): um acorde acende LEDs espalhados, e o desenho muda com a harmonia. No dedilhado há uma faísca branca.

**Com o Clock:** as cordas nascem nas batidas: nenhuma, uma, ou um acorde dedilhado de até três cordas.

**Sítios bonitos:** harpa solta (Blur a zero, Atmosphere baixo); dedos suaves (Blur ao meio); violinos (Blur no máximo, Reflect alto); violoncelo (Warp à esquerda, com arco).

### 7.2 Piano — *a piano in the mist*

![Piano](panels/modos/6-Piano-escuro.png)

**Um reverb de sala e um gerador de piano: um piano de feltro invisível**, gravado de perto, que improvisa devagar sobre o que tocas. Só toca as notas que ouve: nunca sai da tua harmonia, e sem música cala-se. Toca como uma pessoa: frases de 2 a 6 notas separadas por silêncios, a dinâmica a crescer ou a diminuir, às vezes duas notas juntas. Toca de forma **generativa** (as frases nascem ao acaso, quando a música pede) ou **em tempo**, com o modifier Clock (as notas nascem nas batidas). Com o Atmosphere a zero, o gerador cala-se e fica a sala de madeira, um reverb íntimo (ver a [secção 8](#8-os-tanks-com-gerador-frost-strings-e-piano)).

| Knob | No Piano |
|---|---|
| **Time** | Só reverb: o decay da sala, de 0,8 s a 8 s. Com gerador: **o pedal**, quanto tempo as notas ficam a soar, de 0,5 s a 8 s |
| **Reflect** | A sala: de pequena e próxima (paredes de madeira mesmo ao lado) a grande e aberta |
| **Blur** | **Uma palete de sons**: **sopro** (a nota entra devagar, sem ataque) → **feltro** (abafado, íntimo) → **piano aberto** (brilhante) → **piano com sino** → **celesta** (sinos doces de metal) |
| **Mix** | Ver a [secção 8](#8-os-tanks-com-gerador-frost-strings-e-piano) |
| **Atmosphere** | A zero, só reverb. A partir de 2%, quantas notas: de uma frase de vez em quando a uma chuva lenta |
| **Warp** | **O registo**, com a nota ao centro: oitava abaixo → abaixo e a nota → **a nota** → a nota e acima → oitava acima |
| **Freeze** | Só reverb: a sala congela. Com gerador: as notas ouvidas ficam guardadas e o piano continua a improvisar sobre elas |

**As luzes:** a cor segue o Blur: rosa empoeirado (sopro) → mel (feltro) → âmbar → marfim (aberto) → pérola (celesta). Cada nota acende um ponto cor de creme no LED da sua altura, com uma pequena faísca no toque do martelo.

**Com o Clock:** as notas nascem nas batidas. As frases e os silêncios ficam iguais, mas contados em batidas.

### 7.3 Chapel — *stone echoes*

![Chapel](panels/modos/7-Chapel-escuro.png)

**Um reverb curto e íntimo.** Bater palmas numa capela vazia: as paredes respondem. Um eco nítido de cada lado, que vai e volta entre elas; a cada volta fica mais escuro, mais largo e mais suave, até se derreter na cauda de pedra.

| Knob | Na Chapel |
|---|---|
| **Time** | Quanto dura tudo (a cauda e os ecos), de 0,2 s a 4 s |
| **Reflect** | **A distância às paredes**: de um eco rápido (45 ms, uma cela de pedra) a ecos separados (300 ms, uma capela grande: "olá… olá…") |
| **Blur** | **A fita**: limpo (mármore: ecos nítidos e brilhantes) → fita (os ecos ondulam e aquecem) → cassete gasta (ondulam muito, perdem graves e agudos e às vezes falham). Cada eco volta a passar pela fita: cada um mais gasto do que o anterior |
| **Mix** | Seco/molhado |
| **Atmosphere** | **A distância**: perto, ecos fortes e nítidos; longe, um silêncio antes, sem ataque, quase só cauda, como se o som viesse de outra sala |
| **Warp** | **A voz da capela**: os ecos cantam uma vogal, sem mudar a afinação. Ao centro, a capela normal. À esquerda, "ó" e depois "ú" (escuros e redondos); à direita, "á" e depois "é" (luminosos, um coro ao longe). Um LFO lento no CV passa de vogal em vogal |
| **Freeze** | Tudo congela: os ecos continuam a ir e vir para sempre |

**As luzes:** salmão rosado. Cada nota lança uma luz que salta entre as paredes ao ritmo dos ecos verdadeiros, cada vez mais para dentro. Com o Atmosphere, a luz afasta-se e fica uma vela ao fundo, a tremeluzir.

**Com o Clock:** os ecos ficam em tempo: a batida dividida por 2, 4, 8 ou 16 (o Reflect escolhe a divisão).

**Sítio bonito:** mármore (Blur a zero) com o Reflect alto: ecos separados que tocam muito tempo e se derretem na cauda.

### 7.4 Relic — *an ode to classic studio reverbs*

![Relic](panels/modos/8-Relic-escuro.png)

**Um reverb curto e íntimo**, uma homenagem aos reverbs clássicos de estúdio: a placa de aço, a folha de ouro e a mola. Começa logo, denso, sem ecos separados, com agudos sedosos e poucos graves: o reverb "honesto" para vozes, pads e notas soltas.

| Knob | No Relic |
|---|---|
| **Time** | O decay, de 0,5 s a 8 s |
| **Reflect** | O tamanho da placa e a largura do estéreo |
| **Blur** | **O ducking de estúdio.** A zero, desligado. Ao subir, a placa encolhe-se enquanto tocas e abre-se nas pausas: as melodias ficam limpas, mesmo com caudas longas. É um truque clássico das misturas. Com o Blur alto e o Mix no máximo, a placa baixa bastante enquanto tocas (cerca de 11 dB): é o efeito, não uma perda de volume |
| **Mix** | Seco/molhado |
| **Atmosphere** | **O pré-delay de fita**, de 0 a 150 ms (separa a nota da cauda), com um wow e um flutter muito leves |
| **Warp** | **O material**, contínuo: chapa de aço (à esquerda: larga e sedosa) → folha de ouro (ao centro: mais pequena, mais densa e mais brilhante) → mola (à direita: o "boing" escuro e cantado da mola, com a placa por baixo) |
| **Freeze** | A placa (e a mola) congelam |

**As luzes:** a cor segue o material: prata-champanhe (aço) → champanhe (ouro) → bronze rosado (mola).

**Com o Clock:** o pré-delay fica em tempo. O Atmosphere escolhe a fração da batida: 0, 1/16, 1/8, 3/16 ou 1/4.

**Para começar:** Warp ao centro (ouro), Time de 2 a 3 s, Blur a meio (a placa respira à volta da música), Atmosphere um pouco acima do zero (20 a 40 ms de pré-delay). É a placa clássica para vozes e pads. Com a mola e uma batida seca, o som de um amplificador antigo.

---

## 8. Os tanks com gerador: Frost, Strings e Piano

É, talvez, a parte mais bonita do módulo. Três tanks são **um reverb e um gerador de sons ao mesmo tempo**: o gerador ouve o que tocas e cria sons novos nessas notas. São as partículas do **Frost**, as cordas das **Strings** e as notas do **Piano**. Tocam de forma **generativa** (sozinhos, ao acaso, quando a música pede) ou **em tempo**, com o modifier Clock (na grelha da tua música). Nos três, o **Atmosphere** liga e desliga o gerador, e o módulo funciona de duas maneiras.

**1. Só reverb (Atmosphere a zero).** O gerador está desligado e o tank é um reverb normal: a tua música entra no espaço do tank e o Mix é um seco/molhado de 0 a 100%. Com o Mix no máximo ouves só o reverb, nunca silêncio.

**2. Reverb + gerador (Atmosphere acima de zero).** Logo no início do knob (a partir de 2%) nascem os primeiros sons gerados, raros; o resto do knob decide quantos. A tua música continua a passar pelo espaço do tank e os sons gerados juntam-se a ela. O Mix ganha uma segunda metade:

- **De 0 a 50%**: seco/molhado normal. O som seco, o reverb da tua música e os sons gerados.
- **De 50 a 100%**: a tua música sai do reverb aos poucos. A partir de 95% do knob ficam **só os sons gerados** (e o espaço à volta deles). É aqui que o módulo se torna um instrumento: uma harpa, um piano ou uma poeira de estrelas que tocam sozinhos sobre a tua harmonia.

| | Só reverb (Atmosphere a zero) | Reverb + gerador (Atmosphere acima de zero) |
|---|---|---|
| **Mix** | Seco/molhado de 0 a 100% | Seco/molhado até 50%; de 50 a 100%, a tua música sai do reverb e ficam os sons gerados |
| **Time** | O decay do reverb | Frost: o decay do reverb. Strings e Piano: quanto dura cada nota gerada |
| **Reflect** | O tamanho do espaço | O tamanho do espaço (nas Strings e no Piano, também o decay da sala) |
| **Freeze** | O reverb congela | O que o módulo ouviu fica guardado e o gerador continua a tocar sobre isso |

A passagem entre as duas maneiras é suave: podes rodar o Atmosphere a meio de uma música sem estalidos nem saltos.

**Ideias para tocar:**

- Começa com o Atmosphere a zero (um reverb íntimo) e vai abrindo o gerador devagar: as primeiras notas aparecem uma a uma.
- **Mix no máximo e Atmosphere a zero**: só o reverb, sem o som seco (útil num send).
- **Mix no máximo e Atmosphere alto**: só o gerador. O som seco e o reverb da tua música desaparecem, e fica a harpa, o piano ou as partículas.

---

## 9. Freeze, Purge e Reset

![](cores/painel-freeze.svg) **Freeze** (botão ou gate): a cauda fica suspensa, estável para sempre, e o que tocas por cima passa pelo som seco. O LED do botão fica vermelho ![](cores/freeze-ligado.svg). Carrega outra vez (ou manda outro gate) para a soltar.

- Nos tanks com gerador, o Freeze guarda as notas ouvidas e o gerador continua a tocar sobre elas.
- O modifier Reverse funciona com o Freeze: a cauda congelada toca ao contrário.

**Purge** (**Shift + Freeze**): a cauda apaga-se em 0,3 s, sem clique, e o Freeze desliga-se. O LED do Freeze faz um flash branco ![](cores/freeze-purge.svg). As notas seguintes soam como num reverb acabado de ligar.

**Reset** (**segurar Shift + Freeze durante 3 s**): o Purge acontece logo ao carregar; se continuares a segurar, aos 3 s volta ao de origem tudo o que não se vê nos knobs:

- o **filtro** volta ao centro (desligado);
- o **modifier** desliga-se (o modifier escolhido continua escolhido);
- o tempo do **Pulse** volta aos 15 BPM e o do **Clock** aos 60 BPM.

O tank fica o mesmo. O LED do Freeze pisca **3 vezes em amarelo** ![](cores/freeze-reset.svg) a confirmar, e o arco varre a branco do centro para as pontas. É o gesto de "começar do zero" sem desligar o rack.

---

## 10. Os modifiers: Shift + Reverse

Os modifiers mexem no tank escolhido: fazem a cauda descer, subir, respirar, tocar ao contrário ou andar em tempo. Funcionam com todos os tanks. O botão **Reverse** liga e desliga o modifier escolhido.

Para escolher o modifier:

1. Segura o **Shift**.
2. Carrega no **Reverse**: cada toque avança para o modifier seguinte. O LED mostra a cor.
3. Larga o **Shift**. O LED pisca duas vezes a confirmar.

| Modifier | Cor | O que faz |
|---|---|---|
| **Descend** | ![](cores/mod-descend.svg) vermelho | A cauda inteira passa suavemente para uma oitava abaixo (em 1,5 s). Ao desligar, volta da mesma forma. Com o shimmer, soa como um acorde de oitavas, do grave ao brilhante |
| **Ascend** | ![](cores/mod-ascend.svg) amarelo | As notas ganham um halo uma e duas oitavas acima, e a cauda alonga-se: o som sobe aos céus. Só atua nas notas tocadas depois de o ligares |
| **Horizon** | ![](cores/mod-horizon.svg) branco | O Descend e o Ascend juntos: o halo sobe e a cauda desce. A linha onde o fundo encontra o céu |
| **Pulse** | ![](cores/mod-pulse.svg) magenta | A cauda respira ao ritmo de um clock (ver a [secção 11](#11-tempo-pulse-e-clock)) |
| **Reverse** | ![](cores/mod-reverse.svg) ciano | A cauda inteira toca ao contrário: cada som cresce em vez de se apagar. O **Time** escolhe o tamanho das ondas (Time baixo: pedaços de 0,5 s, rápidos; Time alto: ondas de 2 s, lentas e largas) |
| **Clock** | ![](cores/mod-clock.svg) verde | Cada tank põe em tempo os seus acontecimentos (ver a [secção 11](#11-tempo-pulse-e-clock)) |

Com o modifier ligado, o LED do Reverse fica aceso na cor do modifier; desligado, fica apagado. O modifier escolhido fica guardado.

---

## 11. Tempo: Pulse e Clock

Os modifiers **Pulse** e **Clock** seguem um tempo. Há três maneiras de o dar:

- **Um clock no gate do Reverse.** Cada pulso é uma batida (1:1). O clock só dá o tempo: não liga nem desliga o modifier. Se o clock parar, o módulo continua ao último tempo. Para dividir ou multiplicar o tempo, usa outro módulo antes.
- **Tap tempo no botão Reverse**: três ou mais toques seguidos (até 4,5 s entre eles) marcam o tempo. Um ou dois toques só ligam e desligam o modifier, como sempre.
- **Sem nada**: o Pulse anda a **15 BPM** (um ciclo de 4 s, o ritmo de uma respiração em repouso) e o Clock a **60 BPM**.

O tempo não fica guardado: ao sair do Pulse ou do Clock (ou com o Reset), volta ao valor de origem.

### Pulse

A cauda respira numa onda contínua e subtil. Em cada batida, afunda devagar durante um terço do tempo (até cerca de −3,7 dB) e volta a crescer no resto. O botão respira com ela.

### Clock

Cada tank põe **em tempo** aquilo que já tem de acontecimento. Nos tanks com gerador, isto dá-te duas maneiras de tocar: **generativa** (sem Clock: as notas nascem ao acaso, quando a música pede) e **em tempo** (com Clock: as notas nascem na grelha do tempo, sincronizadas com a tua música).

| Tank | Com o Clock |
|---|---|
| Halo | o shimmer floresce na batida |
| Aether | a nuvem incha a cada batida |
| Abyss | os ecos do sonar ficam em tempo |
| Frost | uma partícula na batida e uma cascata a seguir |
| Strings | as cordas nascem nas batidas (nenhuma, uma ou um acorde dedilhado) |
| Piano | as notas nascem nas batidas |
| Chapel | os ecos ficam em tempo (o Reflect escolhe a divisão da batida) |
| Relic | o pré-delay fica em tempo (o Atmosphere escolhe a fração da batida) |

Com o Atmosphere a zero, os tanks continuam a ser um reverb normal também com o Clock, exceto o Abyss e a Chapel, onde o Clock atua nos ecos.

O botão pisca suavemente: em todas as batidas até 120 BPM, de 2 em 2 até 180 BPM e de 4 em 4 acima disso.

---

## 12. O filtro: Shift + Blur

Um filtro tipo DJ para o "tom" do reverb, em todos os tanks. Atua só no som molhado: o som seco passa intacto.

- **Ao centro: desligado.** O som fica exatamente igual.
- **Para a esquerda: corta os agudos.** A cauda escurece, até ficar só um fundo quente (250 Hz no fim do knob).
- **Para a direita: corta os graves.** A cauda fica leve, até ficar só o brilho (2,5 kHz no fim do knob).

Não tem ressonância: escurece ou aligeira, nunca assobia. Pode rodar-se a meio de uma música sem cliques.

**Como usar:**

1. Segura o **Shift** e mexe um pouco no **Blur**. O arco passa a mostrar o filtro:
   - ![](cores/filtro-desligado.svg) **desligado**: os dois LEDs do meio em branco suave;
   - ![](cores/filtro-agudos.svg) **a cortar agudos**: âmbar, a crescer do centro para a esquerda, mais fundo quanto mais corta;
   - ![](cores/filtro-graves.svg) **a cortar graves**: azul-gelo, a crescer do centro para a direita, mais claro quanto mais corta.

   A luz respira devagar, para se perceber que o arco está a mostrar o filtro.
2. **Apanhar o filtro.** O knob está onde deixaste o Blur, não onde está o filtro. Um ponto branco ténue mostra onde está o knob: roda-o até à luz do filtro. Quando lá chega, o arco brilha e o filtro passa a seguir o knob. Assim, o filtro nunca salta.
3. Larga o **Shift**. O Blur fica parado no valor antigo até o knob voltar a passar por lá (pick-up, como o Mix).

**Pormenores:**

- O filtro **não fica guardado**: arranca desligado quando ligas o rack e volta a desligado quando mudas de tank. O **Reset** também o desliga (ver a [secção 9](#9-freeze-purge-e-reset)).
- Fora do Shift, não há luz para o filtro: ouve-se.
- O filtro ignora o CV do Blur.

---

## 13. As luzes

O arco de seis LEDs mostra o tank e o que os knobs fazem, de forma calma e subtil.

- **A cor** é a do tank (ver a tabela da [secção 1](#1-o-que-é)). Em vários tanks muda com o Warp, o Atmosphere ou o Blur (ver cada tank).
- **O brilho segue o Mix**: seco = linhas suaves; molhado = brilho máximo.
- **A respiração segue o Time**: um ciclo de 2 s com o Time curto, de 10 s com o Time longo.
- **O cintilar segue o Reflect**: num espaço maior, mais estrelas a cintilar, mais devagar.
- **Cada nota lança um ponto de luz** que corre o arco da esquerda para a direita. As notas fortes brilham mais; se a nota parar, o ponto apaga-se. Com o gate do Reverse (fora do Pulse e do Clock), cada gate também lança um ponto.
- **Com o Shift**: ao rodar o Mix, a cor do tank a ser escolhido; ao mexer no Blur, o filtro (ver a [secção 12](#12-o-filtro-shift--blur)).

Os botões:

| LED | O que mostra |
|---|---|
| ![](cores/painel-freeze.svg) **Freeze** | ![](cores/freeze-ligado.svg) vermelho = congelado; ![](cores/freeze-purge.svg) flash branco = Purge; ![](cores/freeze-reset.svg) 3 piscas amarelos = Reset |
| ![](cores/painel-reverse.svg) **Reverse** | ![](cores/mod-descend.svg) ![](cores/mod-ascend.svg) ![](cores/mod-horizon.svg) ![](cores/mod-pulse.svg) ![](cores/mod-reverse.svg) ![](cores/mod-clock.svg) a cor do modifier quando está ligado; com o Shift seguro, o modifier a ser escolhido |

---

## 14. Arranques especiais

Segura um botão enquanto ligas o rack:

- **Shift**: o módulo arranca no **Halo**. É uma saída de emergência, caso algum dia um tank deixe o módulo sem resposta. Enquanto não largares o Shift, ele é ignorado.
- **Freeze**: **modo de diagnóstico**. O arco mostra quanto do processador está a ser usado: verde até 70%, âmbar até 90%, vermelho acima disso (perto de 100% podem ouvir-se estalos). Com o Shift seguro, o arco volta ao normal. Para sair, desliga e volta a ligar o rack.

---

## 15. Receitas

> *Esta secção vai crescer com as definições preferidas de quem toca o módulo.*

- **O shimmer celestial** (Halo): Time a dois terços, Atmosphere a meio, Warp um pouco à direita (a oitava acima entra na cauda), Blur a zero. Notas soltas e lentas.
- **O céu aberto** (Halo): Atmosphere a três quartos ou mais, Time longo. As oitavas chegam devagar e a cauda não acaba.
- **Órgão de catedral** (Halo): Warp à esquerda (a oitava abaixo), Atmosphere a meio, Time longo. Acordes sustentados.
- **Notas que acendem** (Halo): Blur a dois terços. As notas perdem o ataque e florescem dentro do halo, como um pad a nascer de cada nota.
- **Poeira de estrelas** (Frost): Mix no máximo, Blur alto, Warp ao centro, Atmosphere a meio.
- **Harpa generativa** (Strings): Atmosphere baixo, Blur a zero, Mix a 75% e uma sequência lenta de acordes.
- **Violoncelo** (Strings): Warp à esquerda, Blur no máximo (arco), Reflect alto.
- **Piano na névoa** (Piano): Blur no feltro (a um quarto do knob), Atmosphere baixo, Time longo (o pedal), Mix a 75%.
- **Capela de mármore** (Chapel): Blur a zero, Reflect alto, Time longo.
- **A placa clássica** (Relic): Warp ao centro, Time de 2 a 3 s, Atmosphere de 20 a 40 ms.
- **A melodia que respira** (Relic): Blur a meio. A placa encolhe-se enquanto tocas e abre-se nas pausas.
- **Um mundo congelado** (Frost): o modifier Reverse (ciano) + Freeze. As partículas tocam ao contrário, sem fim.
- **Ao longe** (qualquer tank): o filtro um pouco para a esquerda (Shift + Blur). A cauda escurece e parece vir de outra sala.

---

## 16. Especificações

- Plataforma: Qu-Bit Aurora (Daisy, STM32H750), áudio a 48 kHz.
- Entrada estéreo (o reverb recebe a soma mono); saída estéreo.
- Oito tanks e seis modifiers; o tank e o modifier escolhidos ficam guardados na memória do módulo.
- Um filtro tipo DJ na cauda (Shift + Blur), em todos os tanks.
- CV em todos os knobs (soma ao knob). O CV do Warp é calibrado em V/oct.
- Limitador suave na saída: sem distorção digital, mesmo com entradas quentes.
