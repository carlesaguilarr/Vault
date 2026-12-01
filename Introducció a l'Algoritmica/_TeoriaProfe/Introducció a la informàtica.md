## Introducció a la informàtica

Professor: Juan Carlos Sebastián Pérez Apunts

-- page 1 --

# <u>Taula de continguts</u>

0.Introducció ...................................................................................................................................................... 1
0.1-Sistemes de numeració ........................................................................................................................... 2
0.2-Sistemes de numeració posicionals ........................................................................................................ 2
0.3-sistema decimal ....................................................................................................................................... 3
0.4-Sistema binari .......................................................................................................................................... 3
0.5-Conversió decimal-binari ....................................................................................................................... 4
0.6-Conversió binari – decimal ...................................................................................................................... 5
0.7-Sistema hexadecimal ............................................................................................................................... 5
0.8-Conversió binari – hexadecimal ............................................................................................................... 6
0.9-Conversió hexadecimal – binari ............................................................................................................... 6
0.10-Conversió hexadecimal – decimal ......................................................................................................... 6
0.11-Conversió decimal – hexadecimal ......................................................................................................... 7
0.12-Operacions i Portes lògiques ................................................................................................................. 7
0.13-Mesures d’informació ........................................................................................................................... 10
1-Introducció al hardware i als centres de processament de dades ............................................................... 11

1.1-Estructura i components d’un sistema informàtic. Perifèrics i adaptadors ............................................ 11
1.2-Introducció als centres de processament de dades .............................................................................. 27
2-Introducció als sistemes operatius ............................................................................................................... 32

2.1-Història dels sistemes operatius ............................................................................................................ 32
2.2-Classificació dels sistemes operatius .................................................................................................... 33
2.3-Tipus de sistemes operatius .................................................................................................................. 34
2.4-Tipus d’aplicacions................................................................................................................................. 37
2.5-llicències i tipus de llicències ................................................................................................................. 38
2.6-Gestors d’arrencada .............................................................................................................................. 40
2.7-Consideracions prèvies a la instal·lació de sistemes operatius ............................................................ 43
3-Introducció a les xarxes per la transmissió d’informació .............................................................................. 45

3.1-Model OSI vs TCP/IP ............................................................................................................................. 45
3.2-Definició de xarxa d’ordinadors ............................................................................................................. 47
3.3-Cablatge i connectors ............................................................................................................................ 54
3.5-Configuració del protocol tcp/ip en un client de xarxa. adreces ip. màscares de subxarxa. ................. 61
3.6-Què és un sistema de resolució de noms? ........................................................................................... 66
3.7-Sistemes d'espais de noms plans i jeràrquics ....................................................................................... 69
3.8-Funcionament dels DNS-Procès de resolució de noms ...................................................................... 72
3.9-Servidors de noms ................................................................................................................................. 75
3.10-Què és un sistema de configuració automàtica de xarxa? .................................................................. 76
3.11-Funcionament del servei DHCP. ......................................................................................................... 77
3.12-Serveis web i transferència de fitxers .................................................................................................. 80
3.13-Protocols segurs i claus ....................................................................................................................... 87
3.14- servei de transferència de fitxers ........................................................................................................ 93
4-Seguretat a les xarxes: Tallafocs ................................................................................................................. 95

-- page 2 --

4.1-Sistemes tallafocs .................................................................................................................................. 96
4.2-Tipus de tallafocs ................................................................................................................................... 97
4.2.1-Encaminadors amb filtratge de paquets ............................................................................................. 98
4.2.2-Passarel·les en el nivell de circuit ....................................................................................................... 99
4.2.3-Passarel·les en el nivell D’aplicació.................................................................................................. 100
4.3-Arquitectures de tallafocs .................................................................................................................... 101
4.3.1-Arquitectures d’un sol punt ............................................................................................................... 102
4.3.2-Arquitectures amb xarxes perimetrals .............................................................................................. 103
4.4-Més enllà del filtratge de paquets ........................................................................................................ 105
4.4.1-Arquitectures amb xarxes perimetrals .............................................................................................. 105
4.4.2-Port knocking .................................................................................................................................... 106

-- page 3 --

#### Sistemes d’Informació

## <u>0.Introducció</u>

L’**ordinador** és l’eina que permet processar automàticament la informació, facilitant la seva organització, tractament, transmissió i emmagatzemament. El terme **informàtica** ha evolucionat al llarg del temps. Al principi es va definir com la ciència que s’encarregava d’estudiar el tractament automàtic de la informació à **infor**mació i auto**màtica**. A l’actualitat, aquesta paraula engloba molts conceptes, ja que s’aplica a tots els àmbits de la societat. Un **sistema informàtic** està format pels següents elements:

- El maquinari (**hardware**), que fa referència a la màquina física
- El programari (**software**), que fa referència al conjunt de programes que s’executen i que permeten treure profit de les prestacions que ofereix el sistema
Sense programari el computador és pràcticament un objecte sense cap utilitat. El programari permet emmagatzemar informació, processar-la i recuperar-la. En general, permet també fer una sèrie d’activitats molt diverses que justifiquen la inversió econòmica en el sistema computador.

Actualment, un sistema informàtic és un **sistema complex** que consta d’un **o més processadors,** **memòria, rellotge, terminals, discs, impressores**, mòdems, etc. Els dispositius que conté són de tipus divers i tenen un funcionament molt variat. A més a més, en general hi ha **més d’un usuari que utilitza** **alhora el sistem**a. Així, si un usuari vol fer servir el sistema de manera eficient i amb una **certa protecció** **de la seva informació** respecte de la resta d’usuaris, difícilment ho podrà aconseguir sense cap tipus d’ajuda. És evident que hi ha d’haver alguna manera d’aconseguir que els usuaris puguin accedir al sistema sense tenir en compte la complexitat del maquinari.

El problema s’ha resolt posant per sobre del maquinari una capa de programari amb l’objectiu de gestionar les diferents parts del sistema computador de manera eficient i, alhora, presentar a l’usuari una màquina virtual molt més senzilla de comprendre i utilitzar. Aquesta capa de programari és l’anomena’t **sistema** **operatiu (SO)**.

Juan Carlos Sebastián

-- page 4 --

### <u>0.1-SISTEMES DE NUMERACIÓ</u>

Un sistema de numeració és un conjunt de **símbols i regles de generació** que permeten construir tots els nombres vàlids en el sistema. Un sistema de numeració pot representar-se com N = S + R on:

- N és el **sistema de numeració** considerat
- S són els **símbols** permesos en el sistema. En el cas del sistema decimal són {0,1...9}; en el binari
són {0,1}; en l'octal són {0,1,...7}; en l'hexadecimal són {0,1,...9,A,B,C,D,E,F}

- R són les **regles de generació** que ens indiquen quins nombres són vàlids i quins no són vàlids en el sistema.
Aquestes regles són diferents per a cada sistema de numeració considerat, però una regla comuna a tots és que per a construir nombres vàlids en un sistema de numeració determinat **només es poden utilitzar els** **símbols permesos en aquest sistema** (per a indicar el sistema de numeració utilitzat s'afegeix com a subíndex al nombre). Exemples:

- El número 125(10 és un número vàlid en el sistema decimal, però el número 12A(10 no ho és ja que utilitza un símbol (A) no vàlid en el sistema.
- El número 35(8 és un número vàlid en el sistema octal, però el número 39(8 no ho és, ja que el 9 no és un símbol vàlid en aquest sistema.
### <u>0.2-SISTEMES DE NUMERACIÓ POSICIONALS</u>

Els sistemes de numeració usats en l'actualitat són posicionals. En aquests sistemes de numeració **el valor** **d'un dígit depèn tant del símbol utilitzat, com de la posició que el símbol ocupa en el número**. En aquest sistema exerceix un paper fonamental el 0. Un sistema de numeració de **base n** significa que tenim **n xifres** per a escriure els números (des de 0 fins a n-1) i que n unitats formen una unitat d'orde superior. Així en el sistema decimal els dígits per a escriure van des del 0 fins al 9 i quan tenim 9 unitats, afegim 1 i tindrem una unitat de segon ordre o desena i posarem les unitats a zero. Però estem massa acostumats que després del 9 segueix el 10 i després l'11, que no entenem bé el seu significat profund. Això és degut al fet que des de fa generacions (des que va ser desenvolupat i inculcat pels àrabs) hem vingut comptant en un sistema de base 10 o sistema decimal el qual és també conegut com a sistema aràbic. Així mateix al 99 el segueix el 100 perquè si afegim una unitat a les nou que tenim formem una desena que unida a les nou que tenim formem una centena. Tal és el costum de la comunitat civil el calcular en decimal que la gran majoria ni tan sols s'imagina que poden existir altres tipus de numeració que no són de base 10, com ara l'hexadecimal, l'octal, o el binari.

Tots els sistemes usats actualment usen una base n. En un sistema de numeració de base n existeixen n símbols. A l'escriure un número en base n, el dígit d en la posició i, de dreta a esquerra, té un valor

-- page 5 --

EL sistema decimal treballa amb deu dígits (0,1,2,3,4,5,6,7,8,9), el sistema de base vuit treballa amb vuit (0,1,2,3,4,5,6,7). El sistema binari, o de base dos, només utilitza dos (0 i 1).

Els sistemes de numeració més utilitzats són:

- Sistema binari
- Sistema octal
- Sistema decimal
- Sistema hexadecimal
- Sistema sexagesimal
Al treballar amb diferents sistemes de numeració, és molt important posar la base que es fa servir per representar el número.

### <u>0.3-SISTEMA DECIMAL</u>

Els nombres decimals o sistema decimal estan basats en els múltiples del número 10. La noció de número decimal és molt important en matemàtiques, doncs és la manera de representar els números, i només fa referència a la base. El sistema decimal està basat en la notació dels nombres en un sistema numeral en **base deu**, per la qual cosa s'usen uns símbols anomenats dígits: 0, 1, 2, 3, 4, 5, 6, 7, 8 i 9. (10 dígits à base 10). Exemple: 18510 à el subíndex indica el sistema de numeració que es fa servir per representar del número.

### <u>0.4-SISTEMA BINARI</u>

El codi binari és un sistema de numeració en el qual totes les quantitats es representen utilitzant com base dues xifres: zero i un (0 i 1). En altres paraules, és un sistema de numeració de **base 2**, mentre que el sistema que utilitzem més habitualment és de base 10, o decimal. Es solen representar amb un numero de dígits múltiple de 4. Exemple: 102 à el subíndex indica el sistema de numeració que es fa servir per representar del número.

-- page 6 --

La taula següent mostra la representació del 11 primers números en els sistemes decimal i binari:

#### DECIMAL BINARI

0 0000 1 0001 2 0010 3 0011 4 0100 5 0101 6 0110 7 0111 8 1000 9 1001 10 1010

### <u>0.5-CONVERSIÓ DECIMAL-BINARI</u>

Canviar de Base10 a Base2. El procés de conversió consisteix en agafar el número decimal i fer una divisió successiva per 2. Els residus de les diferents divisions seran els dígits que representaran el número en binari. Exemple: 1210 à 11002 <u>12</u> = 6,*residu* = 0 2

6 = 3,*residu* = 0 2

3 = 1,*residu* = 1 2

1 = 0,*residu* = 1 2 1 1 0 0

-- page 7 --

### <u>0.6-CONVERSIÓ BINARI – DECIMAL</u>

Canviar de Base2 a Base10. El procés de conversió consisteix en multiplicar cada dígit del número binari per la base (2) elevada a la posició que ocupa (començant per 0) i després fer la suma de tots els elements. Exemple: 010012 à 910

#### Número 0 1 0 0 1

**Posicions** 4 3 2 1 0 **Base elevada a la posició** 2<sup>4</sup> = 16 2<sup>3</sup> = 8 2<sup>2</sup> = 4 2<sup>1</sup> = 2 2<sup>0</sup> = 1 **Multiplicació** 0 · 16 = **0** 1 · 8 = **8** 0 · 4 = **0** 0 · 2 = **0** 1 · 1 = **1** **(dígit per base elevada a posició)** **Suma 0** + **8** + **0** + **0** + **1** = **9**

### <u>0.7-SISTEMA HEXADECIMAL</u>

En matemàtiques i informàtica, el sistema hexadecimal (abreujat hex) és un sistema numèric amb **base 16**. Es representa normalment utilitzant els símbols 0–9 i A–F o a–f. Exemple: 916 à el subíndex indica el sistema de numeració que es fa servir per representar del número. La taula següent mostra la representació del 16 primers números en els sistemes decimal, binari i hexadecimal:

|DECIMAL|BINARI|HEXADECIMAL|
|---|---|---|
|0|0000|0|
|1|0001|1|
|2|0010|2|
|3|0011|3|
|4|0100|4|
|5|0101|5|
|6|0110|6|
|7|0111|7|
|8|1000|8|
|9|1001|9|
|10|1010|A|
|11|1011|B|
|12|1100|C|
|13|1101|D|
|14|1110|E|

-- page 8 --

F

### <u>0.8-CONVERSIÓ BINARI – HEXADECIMAL</u>

Canviar de Base2 a Base16. El procés consisteix en dividir el número binari en grup de 4 bits (de dreta a esquerra) i calcular el corresponent número hexadecimal (consultant la taula anterior) de cada grup de 4 bits. Exemple: 010101112 à 5716 0101 0111

#### 5 7 57

### <u>0.9-CONVERSIÓ HEXADECIMAL – BINARI</u>

Canviar de Base16 a Base2. La conversió consisteix en fer el procés invers a l’anterior, és a dir, cada dígit en hexadecimal s’ha de transformar a un número binari de 4 dígits (seguint la taula del punt 4). Exemple: A416 à 101001002 A 4

#### 1010 0100 10100100

### <u>0.10-CONVERSIÓ HEXADECIMAL – DECIMAL</u>

Canviar de Base16 a Base10. El procés de conversió consisteix en multiplicar cada dígit del número binari per la base (16) elevada a la posició que ocupa (començant per 0) i després fer la suma de tots els elements.

#### Exemple: E516 à 22910

#### Número E 5

**Posicions** 1 0 **Base elevada a la posició** 16<sup>1</sup> = 16 16<sup>0</sup> = 1 **Multiplicació** E (14) · 16 = **224** 5 · 1 = **5** **(dígit per base elevada a posició)** **Suma** + =

-- page 9 --

### <u>0.11-CONVERSIÓ DECIMAL – HEXADECIMAL</u>

Canviar de Base10 a Base16. El procés de conversió consisteix en agafar el número decimal i fer una divisió successiva per 16:

- La part sencera del quocient d’una divisió serà la quantitat a dividir a la següent divisió.
- La part decimal del quocient es multiplicarà per 16 i serà un dels dígits del número en hexadecimal.
Exemple: 65010 à 28A16 650 = 40,625 → 0,625 ×16 = 10 → *A* 16

40 = 2,5 → 0,5 ×16 = 8 16

2 = 0,125 → 0,125 ×16 = 2 16

2 8 A

### <u>0.12-OPERACIONS I PORTES LÒGIQUES</u>

Els ordinadors treballen en binari. Aquest treball consisteix en realitzar operacions binàries per obtenir resultats. Les operacions binàries més importants són:

- Invertir
- Sumar
- Multiplicar
- Combinacions de les operacions anteriors
Aquest tipus d’operacions són molt importants de forma que s’ha realitzat un petit circuit que les realitza. Aquest tipus de circuit s’anomena portes lògiques i van associades a les operacions lògiques que es fan servir més.

### <u>A-INVERSOR</u>

L’inversor o porta NOT realitza la inversió del bit.

#### Taula de veritat

#### Entrada Sortida

0 1 1 0

-- page 10 --

### <u>B-AND</u>

Una porta AND realitza l’operació que es coneix com multiplicació lògica. Pot tenir 2 o més entrades.

#### Taula de veritat

|Entrada A|Entrada B|Sortida|
|---|---|---|
|0|0|0|
|0|1|0|
|1|0|0|
|1|1|1|

La sortida és 1 només quan totes les entrades són 1.

### <u>C-OR</u>

Una porta OR realitza l’operació que es coneix com suma lògica. Pot tenir 2 o més entrades.

#### Taula de veritat

|Entrada A|Entrada B|Sortida|
|---|---|---|
|0|0|0|
|0|1|1|
|1|0|1|
|1|1|1|

La sortida és 0 només quan totes les entrades són 0

### <u>D-NAND</u>

La porta NAND és una combinació d’una porta AND i una porta NOT. Pot tenir 2 o més entrades.

-- page 11 --

#### Taula de veritat

|Entrada A|Entrada B|Sortida|
|---|---|---|
|0|0|1|
|0|1|1|
|1|0|1|
|1|1|0|

La sortida està invertida respecte la porta AND.

### <u>E-NOR</u>

La porta NOR és una combinació d’una porta OR i una porta NOT. Pot tenir 2 o més entrades.

#### Taula de veritat

|Entrada A|Entrada B|Sortida|
|---|---|---|
|0|0|1|
|0|1|0|
|1|0|0|
|1|1|0|

La sortida està invertida respecte la porta OR.

### <u>F-OR-EXCLUSIVA (XOR)</u>

Una porta XOR és una combinació de les altres portes (NOT, AND, OR). Només pot tenir 2 entrades.

#### Taula de veritat

|Entrada A|Entrada B|Sortida|
|---|---|---|
|0|0|0|
|0|1|1|
|1|0|1|
|1|1|0|

La sortida és 0 quan les dues entrades són iguals i 1 quan les dues entrades són diferents.

-- page 12 --

### <u>G-NOR-EXCLUSIVA (XNOR)</u>

Una porta XNOR és una combinació d’una porta XOT i NOT.

#### Taula de veritat

|Entrada A|Entrada B|Sortida|
|---|---|---|
|0|0|1|
|0|1|0|
|1|0|0|
|1|1|1|

La sortida està invertida respecte la porta XOR.

### <u>0.13-Mesures d’informació</u>

El bit és la unitat mínima d’informació (0,1).

- NIBBLE o quartet: 4 bits
- BYTE o octet (B): 8 bits
- KILOBYTE (KB): 1024 bytes
- MEGABYTE (MB): 1024 KB
- GIGABYTE (GB): 1024 MB
- TERABYTE (TB): 1024 GB
- PETABYTE (PB): 1024 TB
- EXABYTE (EB): 1024 PB
- ZETTABYTE (ZB): 1024 EB
- YOTTABYTE (YB): 1024 ZB

-- page 13 --

## <u>1-Introducció al hardware i als centres de processament de dades</u>

En aquest nucli formatiu es tracta l’estructura i components dels sistemes informàtics. D’altra banda s’estudia els requisits dels diferents sistemes operatius i la seva instal·lació.

### <u>1.1-ESTRUCTURA I COMPONENTS D’UN SISTEMA INFORMÀTIC. PERIFÈRICS I ADAPTADORS</u>

### <u>1.1.1-Estructura i components físics d’un sistema informàtic.</u>

Els components físics d’un ordinador es poden classificar de la següent forma:

- **Unitat central de procés (CPU):** està formada per la unitat aritmètico-lògica (ALU) i la unitat de control (CU).
- **Memòria.**
- **Unitats d’entrada i sortida.**
- **Controladors.**
- **Busos.**
- **Perifèrics.**
**CPU CPU**

**CU CU**

**ALU ALU** **Memòria Memòria Controladors Controladors Unitats E/S Unitats E/S**

**BUS DE SISTEMA: dades + adreces + control BUS DE SISTEMA: dades + adreces + control** Components Components interns interns

**Perifèrics E/S Perifèrics E/S Memòria Memòria**

### <u>Unitat central de procés</u>

La unitat central de procés o CPU, també anomenada **processador**, és l’element encarregat del **control i** **execució de les operacions** que es fan dins de l’ordinador amb l’objectiu del tractament automàtic de la informació.

-- page 14 --

El processador és la **part fonamental** de l’ordinador: s’encarrega de controlar totes les **tasques i** **processos** que es fan dins d’ell. És la part que governa l’ordinador: **controla els perifèrics, la memòria, la** **informació que es processarà ...** Està format per la **unitat de control (CU)**, la **unitat aritmètico-lògica (ALU)** i els registres d’emmagatzemament temporal (**memòria interna**).

### <u>Unitat de control</u>

És el **cervell** de l’ordinador, s’encarrega del seu govern i funcionament. La seva tasca fonamental és rebre **informació per interpretar-la i processar-la**. Després envia els resultats als altres components de l’ordinador. A més a més :

- S’encarrega de portar a la memòria principal de l’ordinador (**RAM**) les **instruccions** necessàries per l’execució dels programes.
- Les **instruccions i dades** les treu dels elements **d’emmagatzemament externs**
- **Interpreta i executa** les instruccions en **l’ordre** adequat per a que cadascuna es processi quan toqui i correctament.
Per a realitzar aquestes operacions, la unitat de control disposa de petits espais d’emmagatzemament anomenats **registres**. D’aquest existeixen de dos tipus fonamentalment:

- Registre d’instrucció (**IR**): Conté la instrucció que s’està executant.
- Registre comptador de programes (**PC: Program Counter**): Conté l’adreça de memòria de la següent instrucció a executar.
A més a més dels registres la unitat de control també disposa d’un altre component important:

- **Rellotge**: Proporciona una successió d’impulsos elèctrics a intervals constants. A cada impuls s’executa una instrucció. La mesura del nombre d’impulsos que s’envien cada segon s’expressa en Megahertz. Per exemple un ordinador a **100 Mhz envia 100 milions d’impulsos cada segon**. Per tant executa 100 milions d’instruccions en un segon.
### <u>Unitat aritmetico-lògica</u>

És la part de la CPU encarregada de **realitzar les operacions de tipus aritmètic** (suma, resta,
multiplicació...), així com les de tipus **lògic** (comparacions ...). Està formada per:

- **Circuit combinacional** o operacional: realitza les operacions
- Registre d’adreces **MAR (Memory Address Register):** Especifica l’adreça de memòria on es troba la informació i on es guardarà
- Registre d’intercanvi **MBR (Memory Buffer Register):** Actua com a interfície entre la memòria i la CPU. Guarda informació que es copiarà a la memòria o que s’ha tret d’aquesta.
- **Registre acumulador (AC):** Guarda el resultat de les operacions
- **Registre d’estat (ST):** Registra les condicions de l’operació anterior
- **Registres d’entrada:** Contenen els operands de l’operació

-- page 15 --

Registre Registre Registre Registre Normalment serà Normalment serà una dada del MBR una dada del MBR d’entrada d’entrada d’entrada d’entrada

dada 1 dada 1 dada 2 dada 2

#### ST ST

#### <u>ALU ALU ALU</u>

#### IR IR

log log Instrucció/operació Instrucció/operació a executar a executar

resultat resultat

#### AC AC

Normalment un operand Normalment un operand estarà a l’acumulador estarà a l’acumulador

### <u>Memòria</u>

L’ordinador emmagatzema dins de la seva memòria els programes i les dades amb les que treballarà. Aquesta memòria pot ser de dos tipus:

- Memòria externa o secundària: Reben aquest nom els suports d’emmagatzemament massiu, ja que poden guardar gran quantitat d’informació de forma permanent. Per exemple: **Disc dur, CD, DVD’s** **Blue Ray**... Aquest tipus de memòria es més lenta que la memòria principal, ja que està formada per elements electrònics i mecànics. És memòria no volàtil, això vol dir que la informació roman en ella, fins i tot desprès d’interrompre el subministrament elèctric.
- Memòria interna o principal: La memòria principal està directament connectada a la CPU. Aquesta és significativament més ràpida que la memòria secundària, però en canvi, és molt més petita. Existeixen dos tipus de memòria interna:
-**RAM (Random Access Memory):** Memòria d’accés aleatori que pot emmagatzemar i modificar la informació.
-**ROM (Read Only Memory):** Memòria de només lectura que conté la informació que no es pot modificar, i serveix bàsicament per poder iniciar el sistema informàtic.
- Memòria caché: A més a més de la memòria principal, és habitual que els ordinadors incorporin un altre tipus de memòria, anomenada memòria caché, per tal d’agilitzar els càlculs que realitzen els programes. Acostumen a ser memòries **intermèdies entre la RAM i el processador**. Aquestes s’encarreguen **d’emmagatzemar temporalment la informació** que s’ha de processar i utilitzar amb freqüència. Estan ubicades físicament dins de la CPU i és una de les memòries més ràpides de l’ordinador.
### <u>Memòria RAM</u>

La memòria RAM és un component necessari per a que es pugui processar la informació. Pràcticament tot el que s’ha de processar dins de l’ordinador ha de passar tard o d’hora per la memòria principal. Aquesta es

-- page 16 --

l’encarregada de **emmagatzemar físicament el programes i les dades que s’han de processar** de la següent forma:

- Quan s’executa un programa, aquest passarà de la memòria externa o secundària (disc dur) a carregar-se a la memòria principal (RAM). Una vegada carregat a la RAM **s’anomena procés**.
- **Al tancar o finalitzar l’execució del procés** (programa), la memòria **RAM allibera l’espai** que el programa ocupava.
La memòria RAM està formada per components electrònics capaços de guardar informació en forma de zeros i uns (sistema binari). Cada informació d’aquest tipus és **un bit**. Aquests components electrònics anomenats **cel·les** funcionen com **condensadors**, de forma que si estan carregats s’interpreta com a 1 lògic i si no ho estan com a 0 lògic. La informació emmagatzemada a la memòria es sol referenciar per blocs de 8 cel·les (1 cel·la = 1 bit à 8 cel·les = 1 Byte). Al realitzar una operació d’escriptura a la memòria es carregaran o no cada una de les cel·les de cada byte. **Les cel·les**, que es poden entendre com condensadors, **després d’una estona es descarreguen**. Per no perdre la informació emmagatzemada en elles, el sistema informàtic ha de **carregar-les constantment**. Aquest procés rep el nom **d’actualització o refresc de memòria**. Segons això tenim:

- DRAM (Dynamic RAM): Memòria de gran capacitat que s’ha d’actualitzar periòdicament. L’actualització es fa a cada cicle de rellotge.
- SRAM (Static RAM): Memòria de menor capacitat que l’anterior, més ràpida, més cara, però no ha d’actualitzar les seves cel·les.
- SDRAM (Synchronous DRAM): Té la capacitat d’una DRAM però amb la velocitat d’una SRAM. S’ha d’actualitzar, però en un interval de temps superior.
- DDRAM (Double Data Rate RAM): Memòria de la família SDRAM que s’actualitza dues vegades a cada cicle de rellotge i és el doble de ràpida que qualsevol de les anteriors.
- DDR2 (Double Data Rate RAM): Memòria molt similar a la DDR, on per cada cicle de rellotge es treballa amb dos bits. Per tant és el doble de ràpida que la DDR.
- DDR3, DDR4, DDR5, DDR6 ... Actualment la tendència és reduir el consum, ampliar la capacitat em Gb i millorar les velocitats de transferències.

-- page 17 --

### <u>Memòria ROM</u>

La memòria **ROM o de només lectura**, es caracteritza fonamentalment per ser un tipus de memòria **no** **volàtil**. És a dir, que la informació que conté no desapareix al interrompre’s el corrent elèctric. Les memòries **ROM contenen programes especials** que serveixen per carregar i inicialitzar l’ordinador. Guarda tota la informació que fa referència als components hardware de l’equip. El software que integra la ROM forma la **BIOS** (Basic Input Output System).

- **Antigament la BIOS estava programada en memòries ROM** (Read Only Memory), és a dir que no havia possibilitat de modificació
- Posteriorment es van utilitzar memòries **PROM (**Programable ROM). Aquestes eren memòries programables una única vegada per part del fabricant al muntar-les sobre la placa.
- Més tard es van fer servir memòries **EPROM** (Erase Programable ROM), que eren memòries de només lectura que es podien esborrar amb la **llum ultraviolada**, per desprès tornar-les a programar.
- Actualment es fan servir memòries **EEPROM** (Electrically erasable PROM). Es caracteritza per poder ser programada, **esborrada de forma elèctrica i tornada a programar**.
A més a més de la ROM també es fa servir altra memòria anomenada **CMOS (Complementary Metal** **Oxide Semiconductor) que emmagatzema opcions de configuració lògiques**. Aquest tipus de memòria consumeix molt poca energia i la fa idònia per **guardar dades com la data i hora del sistema**, els tipus de discs durs instal·lats, la configuració dels perifèrics... Aquest tipus de memòria es **volàtil**, i per tant necessiten alimentació elèctrica, proporcionada per una pila situada a la placa base de l’ordinador. La pila es recarrega mentre l’ordinador esta encès i si l’ordinador esta molt de temps desconnectat de la xarxa elèctrica, aquesta es descarrega i es perden les dades emmagatzemades. + ràpid + ràpid-capacitat-capacitat

Registres Registres Memòria Caché Memòria Caché Memòria principal Memòria principal

|Memòria secundària Memòria secundària|||
|---|---|---|
|JERARQUIA DE MEMÒRIA JERARQUIA DE MEMÒRIA|+ lent + lent|+ capacitat + capacitat|

### <u>Unitat d’entrada i sortida. Busos</u>

#### La unitat d’entrada i sortida comunica el processador amb la resta de components interns de

#### l’ordinador, perifèrics i dispositius d’emmagatzemament externs.

Entre els elements bàsics que defineixen l’estructura d’un ordinador, a més de la memòria, la cpu, perifèrics... s’ha d’incloure els elements de comunicació entre aquests dispositius. L’element més habitual i important de comunicació és el bus. **BUS: Conjunt de fils físics utilitzats per la transmissió de dades entre els components d’un sistema** **informàtic.**

-- page 19 --

Els busos es divideixen fonamentalment en **bus de dades i bus d’adreces**. Existeix una estreta relació entre aquests tipus de busos, ja que per a cada dada o instrucció enviada per un dels busos, existeix una adreça que es transporta per l’altre bus que indica l’origen o destí d’aquesta dada o instrucció. Segons l’estructura d’interconnexió dels busos, es divideixen :

- BUS ÚNIC: Considera la **memòria i els perifèrics com a posicions de memòria** i funciona com les operacions de lectura i escriptura de memòria. **No permet controladors DMA**.
- BUS DEDICAT: Considera que la memòria i els perifèrics son components independents. Per tant, **permet controladors DMA (Direct Memory Acces).**
-BUS DE DADES: Transmet informació entre la CPU i els perifèrics
-BUS D’ADRECES: Identifica el dispositiu i la posició al que va destinada la informació que es transmet pel bus de dades.
-BUS DE CONTROL O SISTEMA: **Organitza i redirigeix la informació cap al bus que** **correspon segons la informació que s’ha de transmetre**. S’encarrega de fer l’adreçament de memòria.
La capacitat operativa d’un bus depèn del propi sistema, de **la velocitat d’aquest i de l’amplada del bus**. Es a dir, del nombre de dades que s’envien en **paral·lel** que coincideix amb el nombre de fils del bus (també anomenat paraula del sistema). El tipus de bus que incorpora un ordinador afecta directament a la seva velocitat. També és molt important la **velocitat que tenen els bits que circulen per cada fil del bus**.

- Nombre de fils del bus = nombre de bits en paral·lel (**Paraula**)
- Velocitat per un fil del bus = Mhz del bus
**La velocitat (o freqüència) del bus queda determinada pels impulsos del rellotge**. A més impulsos, més Mhz i per tant més velocitat el bus. El tipus de bus i la seva velocitat depenen del fabricant i del processador. Podem ampliar memòria, canviar disc dur i processador, però si no canviem el bus, la CPU serà més ràpida, però la transferència de dades serà la mateixa. Això es coneix com a coll d’ampolla. Bus d’adreces Bus d’adreces Bus de dades Bus de dades Bus de control Bus de control

L1 L1 L1 Mem. Mem. Mem. Mem. Mem. Mem.

|CPU CPU CPU||Principal Principal Principal|Secundària Secundària Secundària|Perifèrics Perifèrics Perifèrics|
|---|---|---|---|---|
|||(RAM) (RAM) (RAM)|(DISC) (DISC) (DISC)||
||L2 L2 L2||||

CPU CPU CPU Principal Principal Principal Secundària Secundària Secundària Perifèrics Perifèrics Perifèrics

Si una instrucció o dada que necessita la cpu no es troba als seus registres, el procés per cercar-la serà:

1. Buscar a la memòria caché de primer nivell, si no la troba
2. Buscar en caché de segon nivell, si no la troba
3. Buscar a la RAM, si no la troba
4. Buscar al disc dur
Quan una dada porta estona sense fer-se servir, es segueix el següent procés:

1. Dels registres de la CPU à caché de primer nivell
2. De la caché de primer nivell à caché de segon nivell

-- page 20 --

3. De la caché de segon nivell à a la RAM
4. Al guardar es quan les dades passen de la RAM al disc, però continuen a la RAM
### <u>Discs durs</u>

Un disc dur és un dispositiu que permet emmagatzemar gran quantitat de dades de forma relativament ràpida i segura. Les dades s’emmagatzemen al seu interior permanentment i poden ser llegits, esborrats i gravats tantes vegades com es vulgui. Les primeres unitats podien ser de 10 o 20 MB, però actualment es pot parlar de GB, TB o PT. Un disc dur rígid utilitzava el bus IDE, PATA, SCSI; actualment es connecten amb bus SATA, SATAII o III. Aquests discos estan formats per diferents plats d’alumini recoberts d’una capa de material amb propietats magnètiques per les dues cares. Inicialment es feia servir òxid de ferro, però actualment es fa servir cobalt, donat que té unes propietats magnètiques millors.

La mida d’un disc dur varia entre 2.5-3.5-5.5 polsades on normalment els de 2.5 polsades són per equips portàtils.

-- page 21 --

Els plats del disc estan muntats sobre un eix que gira sempre en el mateix sentit gràcies a un motor. Normalment cada plat disposa de dos capçals de lectura i escriptura, una per cada cara del plat. Els capçals es troben agrupats en una armadura en forma de pinta que les mou conjuntament sobre tota la superfície dels plats. Al girar a gran velocitat els plats originen una petita corrent d’aire que fa que els capçals es separin 3 o 4 micropolsades i no toquin el disc.

Les dades es graven en forma de fluxos magnètics escrits en cercles al voltant de l’anell central del disc, cadascun dels quals s’anomena **pista.** Cada pista està dividida en un nombre igual de segments, anomenats **sectors,** que són la unitat mínima de informació adreçable i d’una mida habitual de 512 bytes. Cada pista està dividida normalment en una quantitat de sectors que varia entre 100 i 300. Un **cilindre** està conformat per l’agrupació de varies pistes alineades verticalment, les quals simulen un cilindre. Un **cluster** es una porció de longitud de pista, normalment format per diferents sectors.

-- page 22 --

La densitat de gravació és la quantitat de dades que es poden emmagatzemar per unitat de superfície. Es mesura en bits per polsada (bpi- bits per inch) i la densitat de pistes en cada plat es mesura en pistes per polzada (tpi-tracks per inch).

Les característiques dels discs durs depenen d’una sèrie de factors físics, entre els quals cal destacar:

#### Característica Descripció

Varia entre 4500-7200-14400 revolucions per minut (rpm). Quan més alta Velocitat de rotació (**Vr**) sigui la velocitat de rotació, millor serà la velocitat de transferència. Encara que això impliqui més soroll i més escalfor Els discs durs fan servir diferents mides de pista. Les zones més externes Nombre de sectors per pista (**Spp**) del disc disposen de més espai pels sectors que les zones internes. Varia entre 1 i 2 mil·lisegons en el cas més favorable, es a dir en anar a la Temps de recerca següent pista i el més negatiu pot arribar a 12 milisegons si el capçal està a la pista més externa i ha d’anar a la pista més interna Una vegada el capçal està situat sobre la pista desitjada, ha d’esperar al Latència rotacional sector correcte per realitzar l’operació de lectura i escriptura i varia entre 2 i 4 milisegons i depèn de la velocitat de rotació És la velocitat en la que un disc dur pot llegir informació del plat i transferir-la a la controladora. Es mesura en Mbps i es pot calcular segons la següent fòrmula Taxa de transferència interna (**tti**) *vr* ( * *spp* * 512 * 8) <u>60</u> *Tti* = 100000 Representa el temps que ha de transcòrrer per a que es produeixin dos Temps mitjà entre errors errors aleatoris en un disc dur. Aquest factor oscil·la entre 200.000 i

500.000 hores.
Els discos durs més actuals són discos durs sòlids SSD connectats amb un bus SATAII o SATAIII i fins i tot PCIExpress, aquests no estan formats per discos sinó per bancs de memòria no volàtil com la memòriaFlash.No contenen parts mecàniques per tant eviten tots els errors propis del desgast per fregament que es produeixen en els discos durs rígids. A més són molt més ràpids d’accés.

-- page 23 --

#### Discs NVMe

### <u>Interfície d’un disc dur</u>

Per llegir i escriure correctament la informació en els suports d’emmagatzemament externs, és necessari un connector amb el qual unir el perifèric al bus del sistema. Se l’anomena Port de comunicacions o controlador de disc. S’encarrega de:

- Administrar la transferència de dades
- Controla operacions d’entrada i sortida
- Establir connexió entre els perifèrics i el bus à Ha de ser compatible amb el bus i el perifèric.
Es troba instal·lat a la pròpia placa base o al propi disc dur. Existeixen diversos estàndards principals d’interfície: IDE, SATA, SCSI, SATA, SAS Els primers es fa servir en ordinadors personals, SCSI es va fer servir normalment en ordinadors professionals o servidors, actualment tots els discos són SATA en les versions I, II o III s’utilitzen en ambients personals i SAS en servidors o ambients professionals.

-- page 24 --

El disc dur incorpora una placa de circuit imprès integrat o controladora. Aquesta s’encarrega de controlar tot el funcionament del disc, així com funcions addicionals (control del motor de gir, funcions de gestió d’energia, control del temps d’operacions de lectura i escriptura). La circuiteria de la controladora incorpora un microprocessador i una memòria interna i cache per agilitzar les operacions de lectura i escriptura. També incorporen un firmware gravat en memòria ROM que permet gestionar la resta del disc dur.

### <u>Tipus d’interfícies</u>

- IDE (Parallel ATA (Advanced technology attachment))**:** Intelligent Drive Electronics, Electrònica d’unitat intel·ligent. La seva característica més representativa era la integració de la controladora en el propi disc dur. Des d’aquest moment únicament es necessita una connexió entre el cable IDE i el bus del sistema, es possible integrar-la a la placa base o en una targeta. La controladora IDE també se la coneix com ATA. En molts casos veurem la denominació IDE-ATAPI. Una placa base habitual (fa uns anys) contenia dos connectors IDE. De forma que permeten la connexió de fins a quatre dispositius a la placa, dos en cadascun. El cable IDE té tres punts d’interconnexió:
1. Placa base
2. Disc dur / CD / DVD
3. Disc Dur2 / CD / DVD
Si en cable IDE es connecten 2 dispositius, un s’ha de configurar com a Mestre (Master) i l’altre com a Esclau (Slave). Els dispositius IDE incorporen a la part del darrera uns jumpers que permeten canviar un discs de Master a Slave.

- SATA (Serial ATA (Advanced technology attachment))**:** És un estàndard recent successor del IDE. La diferència fonamental es troba en la interfície de transmissió des de i fins al disc dur. Es passa del cable tradicional de 40 fils paral·lel, a un en sèrie que inclou 2 cables, un per transmissió i altre per la recepció, a més a més d’uns altres 5 que fan servir el control de la transmissió. Una altra diferència és que es tracta d’una connexió punt a punt, cada disc dur ha d’anar connectat amb un cable serial ATA a la placa i ja no s’han de configurar com a Master-Slave. D’altra banda també permet cables més grans dels 40 cm del IDE, ara amb SATA pot arribar fins al metre. Aquest sistema de bus proporciona molta més velocitat que el IDE.
- SCSI (Small computer System Interface, Interface de sistemes d’ordinadors personals): La interficie SCSI va estar relegada a tasques i àmbits professionals, en els quals primava el rendiment, la flexibilitat i la fiabilitat. SCSI era una estructura de bus independent del bus del sistema, així evita les limitacions pròpies del bus de l’ordinador. A més a la seva versió més senzilla permetia connectar 7 dispositius a la vegada de tipus SCSI (scanner, impressora, CD, DVD). Un altre avantatge era la portabilitat, això vol dir que podiem connectar el dispositiu SCSI en qualsevol altre tipus d’arquitectura (PC-MAC), sempre que faci servir l’estàndard SCSI. Els perifèrics SCSI eren intel·ligents, ja que cadascun d’ells tenia la seva pròpia ROM on emmagatzemava els

-- page 25 --

paràmetres de funcionament. La controladora SCSI era el dispositiu més important i fins i tot tenia la seva pròpia BIOS. El que feia destacar a SCSI era el seu rendiment, donat que era molt superior a IDE, perquè no depenia del sistema, en contraposició SCSI era més car i més difícil de configurar. Els discs durs SCSI es feien servir normalment en servidors, per la seva velocitat i la capacitat de connectar 7 (15 si es disposava de wide SCSI). Amb un disc SCSI no augmentava significativament les prestacions, però al connectar 2 o més sí que l’augment es fa patent, fonamentalment perquè als dispositius SCSI es podia accedir simultàniament, mentre que els IDE s’havia d’alternar l’ús del BUS. Cada dispositiu de la cadena SCSI s’identificava d’una manera única mitjançant un identificador en binari(ID). Per això es feien servir 3 jumpers. El dispositiu al final de la cadena SCSI havia d’estar terminat per a que el bus SCSI funciones adequadament. Si l’últim era un disc dur, s’havia d’activar un jumper per a que el disc dur actues com a terminador. Actualment aquesta tecnologia ha estat substutida per la tecnologia SAS ( any d’aparició 2004), que proporciona totes les avantatges de SCSI però amb velocitats molt més altes, actualment les tases de transfència son de 12GBits/s en la versió SAS3, a més més SAS elimina el límit de 16 dispositius que tenia SCSI i controlant cada disc de forma independent. Més informació : [https://computerhoy.com/noticias/hardware/discos-sata-sas-ssd-cual-es-mejor-](https://computerhoy.com/noticias/hardware/discos-sata-sas-ssd-cual-es-mejor-) servidor-67203

- NVMe – Non Volatile Memory Express: Interfície de connexió i transferència de dades per als nous discs NVM. Es poden connectar als busos pci express de la placa base. ([https://en.wikipedia.org/wiki/NVM_Express](https://en.wikipedia.org/wiki/NVM_Express))
### <u>Evolució del sistema d’entrada sortida</u>

Segons han anat evolucionant els computadors, ha hagut una tendència a una sofisticació i complexitat dels components individuals, especialment de les interfícies dels discs durs. Les etapes d’aquesta evolució es poden resumir en:

1. El processador controla directament als perifèrics
2. S’afegeix un controlador o mòdul d’entrada sortida. D’aquesta forma el processador s’independitza dels detalls dels dispositius externs.
3. Es fa servir la mateixa arquitectura anterior però fent servir interrupcions
4. Al mòdul d’entrada sortida se li dona control directe de la memòria fent servir DMA, amb això pot moure blocs de memòria al processador sense involucrar a la cpu.
5. Es milloren els mòduls d’entrada sortida per tal de convertir-se en un processador independent, amb instruccions específiques adaptades a la E/S.
6. Els mòduls d’entrada sortida tenen la seva memòria local i per tant és un computador propi, normalment utilitzat per a controlar la comunicació entre terminals interactius.

-- page 26 --

### <u>DMA: Direct Memory Access</u>

La unitat DMA es capaç d’imitar al processador, agafant el control del bus del sistema tal com ho fa un processador. La unitat de DMA necessita fer-lo per transferir les dades des de i cap a memòria fent servir el bus del sistema. Quan el processador vol llegir o escriure un bloc de dades, envia una petició al mòdul DMA especificant la següent informació:

1. Especificar si el processador vol llegir o escriure una dada.
2. L’adreça del dispositiu E/S involucrat, especificat a la línia de dades
3. L’adreça inicial de memòria que es pretén llegir o escriure, especificat a la línia de dades i emmagatzemant-se en el registre d’adreces del mòdul DMA
4. El nombre de paraules que es van a llegir o escriure, especificat a les línies de dades i emmagatzemant-se en el registre contador de dades.
A continuació el processador continua amb altres feines. Ha delegat l’operació de E/S al mòdul DMA. Quan es completa la transferència, el mòdul DMA envia una senyal d’interrupció al processador.

### <u>Perifèrics i adaptadors per la connexió de dispositius</u>

Els perifèrics són dispositius hardware mitjançant els quals podem interactuar amb l’ordinador, emmagatzemar o llegir dades i programes, imprimir resultats... Els perifèrics poden ser:

- ENTRADA: S’utilitzen per introduir informació a l’ordinador. La informació circula des del perifèric fins la memòria pel bus de dades. Uns exemples de perifèrics d’entrada serien: Teclat, escàner, DVD, ratolí...
- SORTIDA: S’utilitzen per mostrar dades de l’ordinador. La informació que circula pel bus de dades ho fa des de la memòria central al perifèric. Uns exemples de perifèrics de sortida serien: Impressora, monitor...
- E/S: S’utilitzen per introduir o extreure dades des de i cap a l’ordinador. La informació circula pel bus en els dos sentits. Uns exemples de perifèrics de E/S serien: Disc dur, CD/DVD RW, routers, memòries Flash...
També es poden classificar segons la funció que realitzen en 3 tipus:

1. Interfaces: Permeten la comunicació entre l’usuari i una part de l’ordinador, en concret amb la CPU
i. **Exemple:** Ratolí
2. Suport d’emmagatzemament: Conté informació que serà processada passant primer per la memòria principal.
i. **Exemple:** Memòria pen drive, disc dur usb.
3. Components de transmissió: Permeten la comunicació amb dispositius remots i són els encarregats de la transmissió de la informació.
i. **Exemple:** targetes de xarxa, routers.

-- page 27 --

Els perifèrics es connecten a l’ordinador a traves dels **ports**. Aquesta gestió la fa la unitat d’entrada/sortida. Aquests ports són connectors que permeten que les dades entrin/surtin de l’ordinador. Els **connectors** es fan servir per a unir els dispositius perifèrics a l’ordinador. El connector pot estar situat en l’extrem de cable del dispositiu perifèric o unit a aquest i es fica dins d’un port per tal de fer la connexió entre l’ordinador i el perifèric.

S’ha de tenir en compte que l’ordinador pot funcionar perfectament sense perifèrics d’E/S, però no podríem introduir ni extreure dades d’ell (al apagar perdríem tots els canvis /operacions). No hem de confondre perifèric amb els suports d’informació. Un perifèric és la unitat de DVD, mentre que el DVD s’anomena suport d’informació. El perifèric no emmagatzema informació, sinó que és el mitjà físic que s’utilitza per poder emmagatzemar-la en un suport. Per tant el suport d’informació és el mitjà físic on s’emmagatzema la informació.

-- page 28 --

### <u>1.2-INTRODUCCIÓ ALS CENTRES DE PROCESSAMENT DE DADES</u>

### <u>1.2.1-Què és un CPD?</u>

Un Centre de Processament de dades (CPD, o “Data Center” en anglès) és aquella **ubicació on es** **concentren tots els recursos necessaris per al processament d'informació d'una organització.**

Un CPD ve a ser bàsicament un edifici o sala de gran mida usada per a mantenir en ella una gran quantitat d'equipament electrònic (servidors, sistemes d'emmagatzematge de dades, equips de comunicacions, ...). Són creats i mantinguts per les organitzacions per tal de tenir accés a la informació necessària per a les seves operacions. Per exemple, un banc pot tenir un CPD amb el propòsit d'emmagatzemar totes les dades dels seus clients i les operacions que aquests realitzen sobre els seus comptes. Pràcticament totes les companyies que són mitjanes o grans tenen algun tipus de CPD, mentre que les més grans arriben a tenir varis.

Entre els factors més importants que motiven la creació d'un CPD es pot destacar el **garantir la continuïtat** **i disponibilitat del servei** a clients, empleats, ciutadans, proveïdors i empreses col·laboradores, perquè en aquests àmbits és molt important la protecció física dels equips informàtics o de comunicacions implicats, així com servidors de bases de dades que puguin contenir informació crítica. **Si no hi ha CPD, no hi ha** **informació. Si no hi ha informació, no hi ha coneixement. Sense coneixement, no s'existeix**.

Un CPD és **una inversió estratègica per a l'organització**. Per això el seu disseny és molt important. Un CPD requereix un esforç de disseny multidisciplinari, promovent la cooperació en el disseny i en les fases de construcció. Les consideracions bàsiques que cal tenir en compte a l'hora de dissenyar un CPD són:

- L'espai, el dimensionament.
- A Espanya, la majoria de les sales destinades a CPD per les pimes no superen els 30 metres quadrats.
- Els CPD de 100 metres quadrats es consideren de grandària mitjana.
- Pocs centres privats aconsegueixen els 200 metres quadrats.
- Estructures constructives.
- La **ubicació geoestratègica**.
- **L'energia elèctrica** del CPD a una capacitat màxima.
- **Refrigeració del CPD** a una capacitat màxima.
- Fluid de gasos.
- Escomeses elèctriques.
- Cablejat de dades: coure, fibra, ...
- Safates portacables distribuïdores.
- Canalitzacions per a proveïdors de serveis de Telecomunicacions.
- Sistemes anti-incendi. Elements ignífugs.
- Sistema de seguretat: CCTV, control accessos, detectors de moviments, ...
- Sòls tècnics flotants enregistrables.
- Generadors i quadres de distribució elèctrica. Dipòsit de combustible.

-- page 30 --

- **Sistemes d'Alimentació Ininterrompuda** redundants en paral·lel i doble paral·lel.
- Instal·lació d'alarmes, control de temperatura i humitat.
- Disseny hidròfug davant recorreguts de lampisteria o filtracions d'aigua.
- Els pisos, parets i sostres han d'estar segellats, pintats o construïts amb un material que redueixi al màxim l'aparició de pols.
- Portes amb protecció antiincendi.
- Càrrega del sòl: capacitat de càrrega suficient per a suportar tant la càrrega concentrada com la càrrega distribuïda dels equips instal·lats.
- Senyalització.
- Protecció de contaminants.
- **Equips de comunicacions en alta disponibilitat**.
- **Sistemes de còpies de seguretat**.
### <u>1.2.2-Nivells de l’estructura d’un CPD</u>

Un CPD es dissenya per a estar operatiu les 24 hores tots els dies de l'any (**24/7**). A major disponibilitat, millor servei, més producció. Però la disponibilitat no és gratis. Per què la **disponibilitat** és tan important? Perquè perdre la informació significa perdre l'empresa. Però a més, no tenir la informació disponible durant un període de temps, també pot implicar greus pèrdues.

En el disseny d'un CPD es persegueix eliminar els punts únics de fallada per a obtenir una millor **redundància** i **fiabilitat** tant en el CPD i la seva infraestructura, com en els serveis externs i subministrament elèctric. La redundància augmenta la **tolerància a fallades** i la manejabilitat.

Actualment, l'estàndard més estès per a valorar el nivell de disponibilitat d'un CPD és el **TIA-942**. Aquest estàndard inclou quatre nivells per a diferents graus de disponibilitat de la infraestructura d'instal·lacions del CPD. El concepte de nivell serveix per a estratificar els **graus de redundància** en els sistemes del CPD. Els quatre nivells de CPD (denominats nivells TIER) són els següents:

#### CPD de nivell 1 - bàsic

Un CPD de nivell 1 és un CPD bàsic **sense redundància**. Té una sola ruta per a la distribució d'energia elèctrica i refrigeració sense components redundants. Un CPD de nivell 1 és susceptible de ser interromput tant per les activitats que han estat planificades com per les quals no. Els SAI i grups electrògens són sistemes d'un únic mòdul i tenen molts punts únics de fallada. Les càrregues crítiques poden estar exposades a talls durant el manteniment preventiu i treballs de reparació. Els errors d'execució o fallades imprevistes dels components de la infraestructura de l'edifici ocasionarien la interrupció del CPD.

-- page 31 --

#### CPD de nivell 2 - components redundants

Un CPD de nivell 2 té una **única ruta per a la distribució de l'energia elèctrica, refrigeració, i** **components redundants** en aquesta ruta de distribució. Les instal·lacions de nivell 2 amb components redundants són una mica **menys susceptibles de sofrir** **interrupcions a causa de les activitats planificades** o no planificades, en comparació amb un CPD bàsic. El manteniment de la ruta d'energia crítica i altres parts de la infraestructura constituirien un motiu de tancament temporal.

#### CPD de nivell 3-de manteniment simultani

Un CPD de nivell 3 **té múltiples rutes de distribució d'energia elèctrica i refrigeració**, però només una ruta activa. Pel fet que els components redundants no es troben en una ruta de distribució principal, el sistema és de manteniment simultani.

La capacitat del nivell 3 permet dur a terme qualsevol activitat planificada en la infraestructura de l'edifici sense interrompre el funcionament del maquinari informàtic en absolut. Aquestes activitats **inclouen, entre** **altres, el manteniment preventiu o programat, la reparació o substitució de components**, la inclusió o supressió de components, les proves dels components i sistemes, etc. Hauria d'haver-hi suficient. La fallada o manteniment de qualsevol unitat, mòdul, o ruta no interromprà les operacions.

Les activitats no planificades, com poden ser els errors d'execució o fallades imprevistes dels components de les instal·lacions, continuaran sent un motiu d'interrupció del CPD.

#### CPD de nivell 4 - tolerant a fallades

Un CPD de nivell 4 **té múltiples rutes actives de distribució d'energia elèctrica i refrigeració**. Pel fet que **almenys dues rutes estan normalment actives en un CPD de nivell 4**, la infraestructura té un índex més alt de tolerància a fallades.

Els CPD de nivell 4 disposen de múltiples alimentadors d'energia elèctrica per a tot l'equip informàtic i de telecomunicacions, per la qual cosa és necessari que aquest tingui múltiples entrades de potència. L'equip hauria de continuar funcionant amb una d'aquestes entrades de potència condemnada. El nivell IV requereix que tot el maquinari informàtic tingui dues entrades de potència.

El nivell IV proporciona **capacitat a la infraestructura del CPD per a permetre qualsevol activitat** **planificada sense que s'interrompi la càrrega crítica**. La funcionalitat tolerant a fallades també proporciona **la capacitat de la infraestructura del CPD per a suportar almenys una fallada o incident** **no planificat**, en el pitjor dels casos, sense causar impacte en la càrrega crítica. Això requereix, rutes de distribució simultàniament actives. Segons els codis de seguretat contra incendis i d'electricitat, continuarà havent-hi un període d'inactivitat si s'activen les alarmes contra incendis o s'inicia una desconnexió d'emergència.

-- page 32 --

### <u>1.2.3-Hosting vs housing</u>

Posar en producció i mantenir un CPD no és tasca fàcil. Requereix diners, coneixements i gestió. Per això, en organitzacions de grandària limitada, pot no resultar rendible muntar un CPD per a albergar un nombre reduït de servidors. Per a satisfer aquestes necessitats sorgeixen nous models de negoci, el “hosting’ i el “housing”

#### 1.2.3.1-Housing

El “housing”consisteix bàsicament a vendre o **llogar un espai físic d'un centre de dades** perquè el client col·loqui aquí el seu propi servidor. L'empresa propietària del CPD proporciona espai, subministrament elèctric, refrigeració, connexió a Internet, etc., però el servidor és propietat del client. Dit d'una altra forma, és com si lloguéssim un espai en un CPD per a allotjar els nostres servidors, proporcionant-los a aquests unes condicions ambientals i físiques suficients per a dotar d'alta disponibilitat el servei que es vulgui prestar.

#### 1.2.3.2-Hosting

El “hosting’ o allotjament web (en anglès web hosting) és el servei que consisteix a p**roveir als clients d'un** **sistema per a poder emmagatzemar informació, imatges, vídeo, o qualsevol contingut accessible via** **Web**. En altres paraules, els Web Host són companyies que proporcionen espai d'un servidor als seus clients. Un exemple és quan contractem a una empresa un espai per a albergar una pàgina web o una aplicació. Tant el “housing” com l'allotjament web es poden complementar amb serveis addicionals com a còpies de seguretat, connexions redundants, antivirus, etc.

### <u>1.2.4-El cpd verd</u>

És tal la velocitat del canvi tecnològic, que encara quan han transcorregut més de 30 anys des de l'aparició del microprocessador, persisteix el desenvolupament vertiginós de les tecnologies de la informació; permetent una dràstica disminució en les dimensions de les computadores i el sorgiment d'equips més simplificats i ràpids.

Recordem-nos de la **llei Moore**, que expressa que aproximadament **cada 18 mesos es duplica el nombre** **de transistors en un circuit integrat**. Això implica major potència, a menor grandària, a meitat de preu. Un equip nou és 5 vegades més potent que el seu antecessor, requereix només 2 vegades l'energia que consumia aquest últim i ocupa la meitat d'espai.

Des d'un punt de vista de prestacions, el nou equip és molt més eficient que el primer ja que per a la mateixa energia ofereix un major rendiment, però des del punt de vista energètic es produeix el fenomen que, on abans hi havia un servidor, ara es poden instal·lar 2 servidors, i per tant es necessitaria una potència 4 vegades superior a la situació anterior.

-- page 33 --

Òbviament, això és un gran avantatge. En menys espai, i al mateix preu, tenim major potència de processament. Però ens trobem amb un problema afegit. Equips que solien omplir un local sencer estan actualment situats en un únic bastidor, concentrant una potència extrema i grans densitats calorífiques. Aquest augment de la densitat condueix a una generació major de calor, la qual cosa requereix de solucions de refrigeració que evitin sobrecàrregues tèrmiques.

Si bé la indústria maquinari ha aconseguit que, a majors prestacions tècniques l'increment unitari del consum d'energia per equip només hagi estat de un 5% i un 8%, ha estat la proliferació en el nombre de servidors la que ha generat un 90% del creixement en el consum d'energia. Actualment el nombre de servidors a nivell mundial que resideixen en CPD’s ascendeix a una quantitat superior als 30 milions.

Conseqüència, els **CPD consumeixen cada vegada major energia**, fins a multiplicar el seu consum en l'última dècada. Estudis manejats per Hewlett-Packard adverteixen que en 1992 es registrava una mitjana de 2.1 kW per rack en els Centres de processament de Dades (CPD), enfront dels 14 kW per rack que es van aconseguir en 2006. **Entre els anys 2000 i 2005, la quantitat d'energia elèctrica consumida en els** **CPD's a tot el món s'ha duplicat**, i aquesta tendència ha anat creixent en els últims anys. Aquest creixement ve provocat per una demanda cada vegada major en els serveis web, els vídeos sota demanda, les descàrregues de vídeo i música, i un ús cada vegada més estès socialment de les noves tecnologies Internet.

#### L'increment del consum energètic al nostre país comença a considerar-se un tema de magnitud

**nacional** (i en tots els països del nostre entorn), no ja només per l'anunci del Govern d'aplicar fortes pujades en el rebut de la llum en les llars i en el sector industrial, sinó també per la demanda progressiva d'energia per part de les infraestructures de les empreses.

-- page 34 --

## <u>2-Introducció als sistemes operatius</u>

El **sistema operatiu** és el software bàsic de l’ordinador. Aquest software gestiona tots els recursos hardware del sistema informàtic i proporciona la base per la creació i execució del software d’aplicació. Es defineix com a **sistema operatiu al conjunt de programes, serveis i funcions que gestionen i** **coordinen el funcionament del hardware i software**. El sistema operatiu identifica i reconeix al hardware, i el sistema informàtic comença a funcionar. Posteriorment, gràcies als programes i aplicacions del propi sistema operatiu, l’usuari podrà realitzar determinades funcions. Amb el software d’aplicacions funcionant damunt del sistema operatiu, l’usuari completarà les necessitats d’utilització del sistema informàtic.

### <u>2.1-HISTÒRIA DELS SISTEMES OPERATIUS</u>

Els primers sistemes operatius es van anomenar **monolítics**, era **un software bàsic, pràcticament** **impossible de modificar un cop creat e instal·lat en un sistema informàtic.** Quan es volien introduir modificacions, la feina era realment complicada, donat que s’havia de tornar a configurar tot el sistema operatiu. Actualment la majoria de sistemes operatius són **oberts i segmentats**. Això vol dir que es poden **modificar** **fàcilment i el conjunt de programes que el formen estan dividits per blocs**. D’aquesta forma, si es necessari modificar, ampliar o canviar el sistema operatiu per l’aparició de nous sistemes d’emmagatzemament, només s’hauria de modificar el conjunt de programes relacionats amb això i res més. La primera computadora va ser dissenyada pel matemàtic anglès **Charles Babbage** i tenia clara la seqüència a seguir **pel tractament automàtic de la informació**: **Entrades à processament à Sortida** En general es possible parlar de diferents generacions de computadors, relacionant-les amb l’evolució dels sistemes operatius.

#### Primera generació (1945-1955):

1. Es feien servir **vàlvules de buit** (antigues resistències electròniques).
2. Es programaven en baix nivell (llenguatge màquina)
3. Gran Mida
4. Gran consum
5. Lentes (pitjor que les actuals calculadores)
6. Per introduir dades es feien servir les targetes perforades
#### Segona generació (1956-1965):

1. Introducció dels **transistors**
2. Desapareixen les vàlvules de buit
3. Reducció de la mida i del consum
4. apareix el processament per lots
a. Introduir dades en suport hardware específic
b. Introduir el suport amb les dades a la computadora
c. S’introdueix altre suport físic per treure els resultats

-- page 35 --

d. Apareix el concepte de perifèric
#### Tercera generació (1966-1970):

**1.** Introducció dels **circuits integrats**
2. Es redueix molt la mida i el consum
3. Es permet realitzar diversos processos a la vegada
#### Quarta generació (1981-Actualitat):

1. Es fan servir tècniques complexes **d’integració i miniaturització** dels components electrònics
2. Apareixen memòries amb semiconductors
3. Apareixen dispositius d’emmagatzemament extern petits, econòmics
En la última generació o l’actual de sistemes operatius la formen aquells que es denominen sistemes operatius de màquina virtual. Aquest sistemes operatius, a diferència dels anteriors, tenen un nucli que permet emular el hardware. D’aquesta forma cada procés o programa que s’inicia s’executa en una part de memòria totalment independent.

### <u>2.2-CLASSIFICACIÓ DELS SISTEMES OPERATIUS</u>

Un sistema operatiu es un software molt complicat i per tal de simplificar la seva feina s’ha fet servir la tècnica del “Divide And Conquer”. Es a dir, dividir les tasques per tal de simplificar la seva solució. Per tant, Actualment els sistemes operatius s’organitzen en capes i cada capa realitza unes funcions determinades. Una primera classificació seria segons les següents capes:

#### Capa 1 – Gestió del processador

Aquesta és la part del sistema operatiu encarregada de la **gestió de la CPU**. En aquest nivell el sistema operatiu s’encarrega d’assignar les prioritats d’execució a processos o programes, especialment en sistemes operatius multiusuari i multi tasca.

#### Capa 2 – Gestió de memòria

Aquesta part del sistema operatiu s’encarrega de **l’assignació de memòria als processos i programes**, així com de protegir la zona de memòria ocupada per un programa per tal que no sigui ocupada per un altre diferent. Aquesta funció es realitza fonamentalment en sistemes operatius multiusuari i multi tasca.

-- page 36 --

#### Capa 3 – Gestió de processos

Part del sistema operatiu encarrega de **d’iniciar, parar i finalitzar els processos** en funció de les ordres de les altres parts del SO o del propi usuari. També s’aplica fonamentalment en sistemes operatius multiusuari i multi tasca.

#### Capa 4 – Gestió de dispositius d’emmagatzemament i perifèrics d’entrada sortida

Aquesta part s’encarrega de gestionar tots els processos iniciats per tal **d’interactuar amb els dispositius** **d’emmagatzemament extern i els perifèrics d’entrada i sortida.**

#### Capa 5 – Gestió de la informació

En aquest nivell, el sistema operatiu gestiona **noms lògics d’arxius, directoris, atributs** i altres característiques que identifiquen la informació en un sistema informàtic. Es creen, destrueixen i modifiquen arxius i programes

### <u>2.3-TIPUS DE SISTEMES OPERATIUS</u>

En termes generals un sistema operatiu es pot definir com el **component software encarregat de la** **interrelació dels programes amb la màquina i d’aquest conjunt amb l’usuari**. Aquesta definició es apropiada per donar una idea de la importància d’un sistema operatiu i de la seva necessitat.

Les formes d’explotar un sistema operatiu responen a com l’usuari fa servir els recursos hardware i software que composa un sistema informàtic. **Explotar un sistema informàtic significa utilitzar-lo**. De forma general **un SO es pot explotar de dues formes**:

- Processament per lots: Sense intervenció de l’usuari
1. Introducció de les dades a processar a un component hardware (suport d’emmagatzemament extern).
2. Introducció del suport amb les dades a l’ordinador. Es processa la informació i els resultats s’emmagatzemen en un altre suport d’informació extern.
3. Aquest últim suport, connectat al corresponent perifèric de sortida, permet mostrar els resultats.
Aquest processament està en desús; el tractament de la informació passa per diferents fases, on cadascuna requereix un temps determinat, existeix la possibilitat que es produeixin errors i, per tant, es possible que s’interrompi aquest tractament. El programa que s’encarrega del procés és el sistema operatiu. D’aquesta forma, s’aconsegueix que el processador només s’encarregui de processar informació. Els 3 processos es fan seqüencialment.

- Processament en temps real:
És similar a l’anterior, però la diferència està en que l’usuari que introdueix les dades, és el que inicia el programa per processar les dades i generar un resultat, tot a un mateix sistema informàtic i en un temps curt. Les 3 fases es fan sense que hi hagin diferents components. La resposta és

-- page 37 --

immediata, només s’ha d’esperar el temps de procés. La majoria dels ordinadors actuals funcionen en temps real.

### <u>Tipus 1-Sistemes operatius per nombre d’usuaris</u>

- Sistema Operatiu Monousuari: En aquest sistema, només un usuari treballa amb l’ordinador. Tots els dispositius hardware estan a disposició d’aquest usuari i no poden fer-los servir altres usuaris fins que el primer no finalitzi el seu ús. **Exemples:** Windows 10, Windows 11
- Sistema Operatiu Multiusuari**:** En aquest sistema, diferents usuaris poden fer servir els recursos del sistema simultàniment. Poden fer servir l’ordinador de la següent forma:
- Mitjançant terminals
- Ordinadors client connectats al servidor **Exemples:** Unix, Linux, win 10, win11, Família de servidors de Windows 2012/2016 server, IBM AS
400.
### <u>Tipus 2- Sistemes operatius per nombre de processos</u>

- Sistemes Operatius Monoprogramats o Monotasca**:** Aquest tipus de SO **només pot executar un** **programa o procés a la vegada**, els recursos del sistema estaran dedicats al programa fins que acabi la seva execució. Per exemple MS-DOS i Win 3.x i 9x. Un SO monotasca pot ser multiusuari, de forma seqüencial, de forma que cada usuari esperarà a que el seu procés s’executi desprès de finalitzar un altre procés d’altre usuari. No és un SO molt habitual i ha de disposar de cues o llistes de processos a executar atenent a prioritats indicades per l’administrador del sistema, que utilitzarà algoritmes de planificació.
- Sistemes Operatius Multiprogramats o Multitasca**:** Pot executar **diversos processos de forma** **concurrent o simultània**. El processador comparteix el temps d’ús del processador entre els diferents programes que volen executar-se. Així tots els processos trigaran individualment més temps a executar-se, però en comparació amb la monotasca, el temps d’espera es menor. Per exemple: Win NT, Win 2000/2003/2008, Unix. Aquesta classificació és independent del nombre de processadors que tingui l’ordinador, però la multitasca real només s’aconsegueix amb més d’un processador.
### <u>Tipus 3- Sistemes operatius per nombre de processadors</u>

- <u>Sistema Operatiu Monoprocés:</u> Sistema operatiu que només té en compte **un processador** i totes les tasques a realitzar passen per ell. Un SO d’aquest tipus pot ser mono/multi usuari i mono/multi tasca. En funció d’això, qualsevol sistema operatiu instal·lat a un ordinador amb 1 processador serà sempre monotasca, però el fet que pugui executar diversos programes a la vegada, li dóna la

-- page 38 --

catalogació de multitasca, encara que realment només farà un procés a cada instant. Per exemple: DOS, Win 9x, windows en les versions home ...

- <u>Sistema Operatiu Multiprocés:</u> Té **2 o més processadors**: Sistema operatiu que té en compte 2 o més processadors. Per exemple: win NT4, Win 2000/2003, win XP, Linux. La forma de fer servir els diferents processadors es pot resumir en :
- Multiprocés simètric (SMP: Symetrical multiprocessing): El SO farà **servir els processadors** **per igual**, alternarà l’ús dels processadors amb els quals conti de forma simultània.
- Multiprocés asimètric (AMP: Asymetrical Multiprocessing): El SO **reparteix les tasques als** **processadors**. Determinats processos els farà sempre el mateix processador mentre que l’altre es dedicarà als processos d’usuari... Pot donar-se el cas que hi hagi un processador treballant i un altre no.
### <u>Tipus 4- Sistemes operatius segons els temps de resposta</u>

El temps de resposta és el temps que triga l’usuari del sistema a obtenir els resultats després d’iniciar l’execució d’un programa. Existeixen dos tipus fonamentalment:

- Temps Real: La resposta és immediata (o casi) desprès d’iniciar el procés.
- Temps Compartit: Cada procés utilitzarà cicles de la CPU fins que acabi.

-- page 39 --

### <u>2.4-TIPUS D’APLICACIONS</u>

### <u>2.4.1-Components lògics</u>

Es necessari diferenciar clarament els 3 tipus de software que pot incloure un sistema informàtic:

- APLICACIONS INFORMÀTIQUES: No formen part del SO i s’utilitzen per processar informació.
- DADES: Informació introduïda per un usuari i processada per les aplicacions informàtiques.
- SISTEMA OPERATIU: S’utilitza per a que les dades puguin ser processades mitjançant la utilització dels components hardware. Consta dels seus propis programes de control, gestió de dades, gestió del sistema... (Actualment també incorporen aplicacions informàtiques).
Un ordinador que només tingui SO estarà molt limitat fins que no s’instal·li alguna aplicació. Per això molts SO actuals ja contenen aplicacions informàtiques bàsiques (jocs, processador de text...).

### <u>2.4.2-Dades i tipus de dades</u>

Tenim diferents classificacions. Segons l’origen:

- DADES D’ENTRADA: Les subministren els perifèrics d’entrada. Formen la primera fase del tractament automàtic de la informació = ENTRADA
- DADES INTERMÈDIES: S’obtenen en la segona fase del tractament automàtic de la informació = PROCESSAMENT.
- DADES DE SORTIDA: També anomenats resultats. Completen el procés de tractament automàtic de la informació = SORTIDA. Es poden mostrar mitjançant els perifèrics de sortida.
Segons la seva variació:

- DADES FIXES: Són dades que no canvien durant el procés d’un programa. S’anomenen **constants**.
- DADES VARIABLES: Són dades que es modifiquen segons condicions o accions realitzades pels programes.
Segons com s’utilitzen:

- DADES NUMÈRIQUES: Dígits del 0 al 9.
- DADES ALFABÈTIQUES: Lletres de la a-z tant majúscules com minúscules.
- DADES ALFANUMÈRIQUES: Combinació de les anteriors més caràcters especials.

-- page 40 --

### <u>2.5-LLICÈNCIES I TIPUS DE LLICÈNCIES</u>

Una llicència de software és **un contracte entre el llicenciant (autor o titular dels drets d’explotació o** **distribució) i el llicenciatari del programa informàtic**, per tal de fer servir el software acomplint una sèrie de termes i condicions establertes dins de les seves clàusules. Les llicències de software poden establir entre d’altres coses, la cessió de determinats drets del propietari a l’usuari final sobre una o diferents còpies del programa informàtic, els límits en la responsabilitat per errades, el plaç de cessió de drets, l’àmbit geogràfic de validesa del contracte o fins i tot poden establir determinats compromisos de l’usuari final cap al propietari, com poden ser la no cessió del programa a tercers o la no reinstal·lació del programa en equips als que no es va instal·lar originàriament.

Hi ha un gran munt de llicències i diferents tipus dels quals caldria destacar: les llicències fonamentals de Microsoft. Les llicències Creative commons i les basades en GNU.

### <u>2.5.1-Microsoft</u>

Les llicències a Microsoft poden ser de diferent tipus. Cal destacar només les més habituals.

**1-Llicències individuals (en caixa):** Aquest tipus de llicències donen dret a fer una instal·lació en un ordinador. Aquestes llicències agrupen les dades i la documentació en una sola caixa. Aquest tipus es especialment convenient per usuaris finals o petites empreses que tinguin entre 1 y 3 ordinadors com a màxim. **2-Software preinstal·lat o en servidor nou (OEM-Original Equipment Manufacturer):** Es pot comprar un pc o servidor amb un software preinstal·lat pel fabricant o pel distribuïdor. Aquesta és una de les formes més senzilles i econòmiques d’obtenir el software. Les llicències OEM proporcionen als usuaris els mateixos drets que les llicències obtingudes en caixes. **3-Llicències per volum:** Els acords de llicència per volum de Microsoft són la forma més senzilla de comprar llicències per organitzacions que tenen des de 2 fins milers d’ordinadors. Les opcions de llicències per volum satisfan les diverses necessitats de les empreses, institucions acadèmiques i altres usuaris que facin servir un gran volum de llicències.

### <u>2.5.2-Creative Commons</u>

Creative commons (CC) **és una organització no governamental sense ànim de lucre que desenvolupa** **plans per tal d’ajudar a reduir les barreres legals de la creativitat**, fent servir una nova legislació i les noves tecnologies. Va ser fundada per **Lawrence lessig**, professor de dret en la universitat de Stanford i especialista en ciberdret. **Creative commons es també el nom donat a les llicències desenvolupades** **per aquesta organització.**

Posar unes obres sota aquest tipus de llicències **no significa que no tinguin copyright**. Aquest tipus de llicencies ofereixen alguns drets a terceres persones sota certes condicions. Hi ha un total de 4 llicencies Creative commons per triar:

-- page 41 --

1. **Reconeixement:** En qualsevol explotació d’una obra autoritzada per la llicència cal reconeixer l’autor.
2. **No comercial:** L’explotació de l’obra queda limitada a usos no comercials
3. **Sense obres derivades:** L’autorització per explotar una obra no inclou la transformació per crear una altra derivada.
4. **Compartir igualment:** L’explotació inclou la creació d’obres derivades sempre que mantinguin la mateixa llicència al ser divulgades.
### <u>2.5.3-GNU i GPL</u>

El programari que es publica de forma gratuïta hauria de ser programari lliure. Per a què sigui lliure cal difondre'l sota els termes d'una **llicència de programari lliure**. Normalment s’utilitza la **Llicència Pública General de GNU (GNU GPL)**, però de manera ocasional es pot utilitzar altres llicències de programari lliure. Per als programes del Projecte GNU només s’utilitzen llicències compatibles amb la Llicència Pública General de GNU. La **documentació pel programari lliure ha de ser documentació lliure**, de manera que tothom pugui distribuir-la i millorar-la, igual que el programa que descriu. Per a què sigui lliure cal difondre-la sota els termes d'una llicència de documentació lliure. Normalment s’utilitza la Llicència de Documentació Lliure de GNU (**GNU FDL).**

"Programari Lliure" (Free software) és un afer de llibertat, no de preu. Per a comprendre el concepte, heu de pensar en "free" com a lliure, "discurs lliure" (free speech) i no com a gratuït (free beer).**Els usuaris poden** **executar, copiar, distribuir, estudiar, canviar i millorar el programari. Un programa és programari** **lliure si els usuaris tenen totes aquestes llibertats**. D'aquesta manera, hauríeu de ser lliures de redistribuir còpies, modificades o no, de manera gratuïta o cobrant un preu per la distribució, per a qualsevol a qualsevol lloc. Ser lliure per a fer aquestes coses significa (entre d'altres) que no has de preguntar o pagar pel permís.

La Llicència Pública General (GPL, de l'anglès **General Public License**) **és un tipus de llicència per a** **programari que permet la còpia, distribució (comercial o no) i modificació del codi, sempre que** **qualsevol modificació es continuï distribuint amb la mateixa llicència GPL. La llicència GPL no** **permet la distribució de programes executables sense el codi font corresponent o una oferta de com** **obtenir-lo gratuïtament.**

Aquesta llicència va ser dissenyada originalment per **Richard Stallman** i el grup GNU, principalment Eben Moglen, com a alternativa al model de programari propietari predominant. Actualment, Linux és el programa sota llicència GPL amb mes difusió.

-- page 42 --

### <u>2.6-GESTORS D’ARRENCADA</u>

La seqüència d’arrencada o *booting* en anglès és el procés que inicia el sistema operatiu quan l’usuari engega el pc. S’encarrega de la inicialització del sistema i dels dispositius.

### <u>2.6.1-Boot Loader</u>

Un **Boot loader o carregador d’arranc és un programa senzill que no te la totalitat de les** **funcionalitats d’un sistema operatiu, dissenyat exclusivament per preparar tot el que el que** **necessita el sistema operatiu per funcionar**. Un cop escollit el dispositiu d’arrencada (segons la configuració de la BIOS, disc dur, cd, dvd, usb), **si el dispositiu és un disc dur s'executa un programa** **que es troba al primer sector del dispositiu.** El programa s'anomena **Boot Loader** i el primer sector del disc és el **MBR o Master Boot Record** del que es parlarà més endavant.**.**

Els programaris carregadors del sistema operatiu més coneguts són:

- Gnu/Linux: GNU Grub Grub2 (Grand Unified Bootloader) i LILO (LInux LOader) [antic].
- Windows: Windows XP utilitza NTLDR (NT Loader). Per editar el carregador de windows 10 es fa servir bcdedit.
Tots ells permeten en major o menor mida, configurar la càrrega del SO. El més habitual és poder escollir entre múltiples sistemes operatius en sistemes duals, o poder configurar el pas de paràmetres al nucli del sistema operatiu. **Alguns carregadors del sistema com Grub, per poder suportar diferents sistemes de fitxers** **necessiten més espai que el proporcionat pel MBR. En aquest cas el gestor esta dividit en parts o** ***stages***. La primera part té la part bàsica de l’arrencada (menús) i les altres parts es troben al primer sector de la partició de carrega del sistema operatiu o en espais com l'espai de compatibilitat de DOS.

### <u>2.6.2-MBR</u>

El Master Boot Record (MBR) o en català registre principal d’arrencada **és un sector anomenat el sector 0** **(els sectors són normalment de 512 bytes) situat a l'inici del disc dur.** Conté una seqüència de comandes necessàries per carregar els sistemes operatius del PC. És a dir**, és el primer registre del disc** **dur i conté un programa executable i una taula on estan definides les particions dels disc dur**. Té una limitació amb discos de 2TB i de 4 particions coma a màxim. La alternativa més moderna és GPT ( tabla de particions GUID) que treballa amb UEFI en sistemes Windows 10, 8, 7, vista i servers de 64 bits, les versions més modernes de Linux, inclús Apple està canviant la seva APT per GPT. GPT permet crear fins a 128 particions ( de fet GPT no estableix cap límit l’estableix el propi SO, 128 és el màxim de particions que accepten el sistemes Windows) i accepta discos molt més grans. La principal característica és que utilitza un identificador únic global per a cada partició. Les dades de cada partició i l’arrancada és troba al mateix espai per això és fa una còpia que podrà ser recuperada si es corromp aquesta informació.

-- page 43 --

### <u>2.6.3-IPL (Initial Program Loader)</u>

El IPL (Initial Program Loader) d'un gestor d'arrancada són els **446 bytes que es col·loquen al MBR d'un** **disc dur i que contenen el codi (petit programa en hexadecimal) que fa que el MBR apunti(executi)** **cap a la resta de codi del gestor d’arrencada**. Els 446 bytes són massa petits per incloure realment cap gestor d’arrencada mínimament decent. Per tant només conté el codi just i necessari per executar (en una altre zona de disc) el veritable gestor d’arrencada. Un altre nom que s'utilitza el IPL és el de primer estadi o **first stage o stage1**.

Tot el que fan els IPL és llegir la **taula de particions** (que es troba al mateix MBR) **i dir-li a la BIOS on del** **disc dur s'ha d'anar per executar la resta del procés d’arrencada**. Aquesta resta de procés és el que s'anomena **stage2** La **taula de particions esta situada al MBR** a partir del byte 446 i **ocupa 64 bytes**, contingudes en registres de 16 bytes, els quals defineixen les particions primàries. En ells s’emmagatzema tota la informació bàsica sobre la partició, si és arrencables, si no ho és, el format, la mida i el sector d’inici.

-- page 44 --

#### Taula de particions

A Windows amb NTLDR el que fa es apuntar al sector d'arrencada de la partició on està instal·lat Windows i s'acaba d'executar NTLDR.

Sí el IPL és de GRUB la BIOS va a la primera pista del disc dur. Aquesta pista acostuma a estar buida i alguns bootloaders com GRUB i posen codi extra (conegut com stage1.5). **Grub utilitza només els primers** **21 sectors d'aquesta pista per col·locar el stage 1.5**. Aquest stage és opcional però ajuda a GRUB a entendre múltiples sistemes de fitxers i poder mostrar segons quins tipus d'errors que no es podrien mostrar en aquesta fase de l’arrencada sense aquest codi. El **stage 2 és el que interpreta el fitxer de configuració /boot/grub/menu.lst** i mostra el menú.

Tutorial amb pràctiques [http://www.dedoimedo.com/computers/grub.html#mozTocId616834](http://www.dedoimedo.com/computers/grub.html#mozTocId616834)

-- page 45 --

### <u>2.7-CONSIDERACIONS PRÈVIES A LA INSTAL·LACIÓ DE SISTEMES OPERATIUS</u>

Abans de fer la instal·lació d’un sistema operatiu lliure o propietari s’ha de verificar que l’ordinador acompleix els requisits de hardware mínim necessari. També s’ha de tenir preparat certa informació específica relacionada amb el monitor, tarja de video, mouse i unitats de cd/dvd. Durant la instal·lació normalment es demana respondre a preguntes relacionades amb la configuració de l’ordinador.

Requisits de hardware: Són els requisits mínims per la instal·lació. En el cas de Linux tenim:

1. Equip de 32 o 64 bits amb microprocessador intel o compatible
2. Un mínim de 32 MB de memòria RAM, encara que es recomana 64 MB
3. 2GB d’espai lliure al disc dur, però es recomanen 4 GB
4. Entre 32 i 64 MB per espai d’intercanvi
5. Una unitat de CDRom
6. Si es vol fer servir interfície gràfica d’usuari X-windows es necessitarà també:
a. Una targeta gràfica
b. Un mouse u altre dispositiu per fer servir un punter
Requisits de software: software necessari per fer la instal·lació

1. Si es vol fer servir disquettes cal un sistema operatiu DOS per accedir al CDRom i crear els discs
2. Si es vol preparar el disc amb altre sistema operatiu caldran fer servir utilitats de disc com defrag i fips, fdisk o qualsevol altre software d’administració de discs (partition magic).
Requisits d’informació: Per tal d’aprofitar al màxim el hardware de l’ordinador el sistema operatiu necessita un conjunt d’informació específica dels components de l’equip. Abans de realitzar la instal·lació cal tenir a ma aquesta informació que acostuma a venir amb l’equip o el perifèrics.

1. Informació sobre el USB, el disc dur i el ratolí
a. Per a unitats antigues de CDROM es necessitarà el model i nom del fabricant
b. Cal determinar l’espai que es vol fer servir per instal·lar el sistema operatiu en Megabytes i si s’ha de compartir cal especificar quan espai per cada sistema operatiu.
c. Cal determinar l’espai per la partició d’intercanvi (Linux) com a mínim entre 32 y 64 MBytes. Aquesta partició es fa servir com una extensió de la memòria RAM.
d. Marca i model del mouse
e. Esbrinar la franja horària que es vol fer servir
2. Informació sobre el vídeo i monitor: Normalment es configuren de forma automàtica però en algun cas pot haver-hi problemes per això caldrà:
a. Model, fabricant del monitor i de la tarja de vídeo
b. Chipset i memòria de la tarja de vídeo
c. Velocitat de refresc horitzontal i vertical del monitor en Hz
3. Informació de la configuració de la xarxa
a. Nom de l’ordinador

-- page 46 --

b. Assignació de IP dinàmica (dhcp) o estàtica
c. Nom del domini
d. Màscares de subxarxa, gateway, DNS...
4. Informació d’actualització del sistema
a. Si es vol fer uns actualització enlloc d’una instal·lació nova els fitxers de configuració es guarden amb extensió rmpsave en el cas de linux.
b. Fer còpia de seguretat dels fitxers que es vulguin restaurar
5. Informació de llicències, tipus de llicències i activació de productes

-- page 47 --

## <u>3-Introducció a les xarxes per la transmissió d’informació</u>

El sistema que governa les comunicacions informàtiques arreu del mon és un sistema complex. Per poder solucionar aquest problema s'ha dividit en diferents parts. Aquestes parts són les capes o nivells en les que es divideix el model TCP/IP (Estàndard de facto) o el model OSI (Estàndard de Dret).

### <u>3.1-MODEL OSI VS TCP/IP</u>

En concret el model OSI es divideix en un total de 7 capes que es comenten a continuació:

#### <u>1. Capa Física:</u>

#### Unitat: Bits.

#### Dispositius que treballen (com a màxim) en aquesta capa: Hub i repetidor

El nivell físic s’encarrega de les tasques de transmissió física dels senyals elèctrics (o electromagnètics) entre els diferents sistemes. Abasta la interfície física entre els dispositius i les regles per les quals es passen els bits els uns als altres. Característiques:

- Mecànica: relaciona les propietats físiques de la interfície amb el mitjà de transmissió.
- Elèctrica: relaciona la representació dels bits i la taxa de transmissió de dades.
- Funcional: especifica les funcions realitzades pels circuits individuals de la interfície física entre un sistema i el mitjà de transmissió.
- De procediment: especifica la seqüència d’esdeveniments pels que s’intercanvia un flux de bits a través del mitjà físic.
#### <u>2. Capa d’enllaç de dades</u>

**Unitat: Trames**. **Adreça : MAC a ethernet** **Dispositius que treballen (com a màxim) en aquesta capa: Switch (de capa 2)** El nivell d’enllaç de dades és el primer a la pila OSI que es basa en algoritmes. La seva missió principal es donar fiabilitat a la transmissió dels senyals elèctrics o electromagnètics que proporciona el nivell físic. Es a dir, **realitza un control de flux de la informació i un control d’errors entre dispositius adjacents**. Per a fer això, afegeix bits addicionals als que formen el missatge per poder detectar errors de transmissió i demanar la seva retransmissió. Als bits se’ls dóna una estructura (s’agrupen en petits blocs anomenats trames). Contenen:

- Els bits del missatge.
- Bits per detectar errors.
Camps de control (com per exemple el número de trama).

Els serveis DNS (Domain Name System) i DHCP (Dinamic Host Configuration Protocol)

-- page 48 --

<u>3. Capa de xarxa</u> **Unitat: Paquets.** **Adreça: IP** **Dispositius que treballen (com a màxim) en aquesta capa: Router i Switchs (de capa 3)** EL nivell de xarxa és el que permet que puguin haver més de 2 màquines involucrades a les interconnexions. Si només es tingués el nivell d’enllaç de dades, això no seria possible. El nivell d’enllaç de dades s’encarrega de que els bits arribin d’un costat a l’altre à només permet interconnectar 2 màquines. Per poder interconnectar més de 2 màquines, es necessita identificar-les i connectar-les d’alguna forma à aquesta és la tasca del nivell de xarxa. Així doncs, **el nivell de xarxa s’encarrega fonamentalment de** **l’adreçament de les màquines i de l’encaminament dels paquets per la xarxa.** El model OSI utilitza la xarxa de commutació de paquets, que és el tipus de xarxa més eficient per transmetre dades.
<u>4. Capa de transport</u> **Unitat: T-pdu o segment (TCP) o Datagrama (UDP)** **Adreça: Port** **Dispositius que treballen (com a màxim) en aquesta capa: Dispositius que discriminen trànsit** **segons qualitat de servei** El nivell de transport permet una connexió fiable sobre qualsevol tipus de xarxa (fiable o no fiable). A les xarxes de commutació de paquets en mode datagrama és on aquest nivell revela la seva importància, ja que és el responsable de controlar les possibles deficiències de les transmissions. **La funció principal d’aquest nivell consisteix en assegurar la qualitat de la transmissió d’extrem a** **extem:**
- Recuperació d’errors (control d’errors).
- Ordenar correctament la informació.
- Ajustar la velocitat de la transmissió (control de flux).
La mida i la complexitat de la capa/nivell de transport depèn de com de segures i insegures són les xarxes subjacents i els serveis de xarxa.

#### <u>5. Capa de sessió</u>

#### Unitat: S-pdu

Proporciona el control de la comunicació entre les aplicacions:

- Estableix, gestiona i tanca les connexions (sessions) entre les aplicacions cooperadores.
- Recupera les caigudes de la xarxa de forma transparent.
- Gestiona els protocols de sincronia entre aplicacions.
#### <u>6. Capa de presentació</u>

#### Unitat: P-pdu

El nivell/capa de presentació defineix el format de les dades que s’intercanvien entre les aplicacions i ofereix als programes d’aplicació un conjunt de serveis de transformació de dades.

-- page 49 --

Així defineix la sintaxi i la semàntica utilitzada entre entitats d’aplicació. Alguns exemples d’aquests serveis:

- Compressió à Eficiència.
- Xifrat à Confidencialitat.
#### <u>7. Nivell d’aplicació</u>

#### Unitat: A-pdu

#### Dispositius que treballen (com a màxim) en aquesta capa: Proxy's

En aquest nivell/capa es defineixen els protocols que utilitzaran les aplicacions i processos dels usuaris. Es considera que resideixen en aquesta capa les aplicacions generals com:

- Transferència de fitxers.
- Correu electrònic.
- Accés terminal remot.
- ...
A la següent figura es poden veure la relació entre el model TCP/IP i el model OSI explicat anteriorment.

A més a més es poden veure una conjunt de protocol relacionats amb les capes a les que treballen.

### <u>3.2-DEFINICIÓ DE XARXA D’ORDINADORS</u>

Una xarxa d’ordinadors o xarxa informàtica és un conjunt d’equips (ordinadors i/o altres dispositius) connectats mitjançant un medi de cable, ones electromagnètiques o qualsevol altre mètode de transport de dades, amb la finalitat de compartir informació (arxius), recursos (impressores...) i serveis (jocs, Internet).

-- page 50 --

### <u>3.2.1-Tipus de xarxes</u>

Les xarxes es poden classificar en funció de 3 característiques

#### a-Classificació segons la tecnologia de transmissió

**a1-Xarxes de difusió (broadcast):** tenen un únic canal de comunicació compartit per totes les màquines de la xarxa.

- Els paquets que envia una màquina (ordinador) són rebuts per totes les altres.
- Un camp d’adreça dins del paquet especifica a qui està adreçat.
- La màquina que identifica la seva adreça processa el paquet. **a2-Xarxes punt a punt:** consisteixen en moltes connexions entre parells individuals de màquines.
- Cada ordinador que participa en una xarxa d’enllaços punt a punt és un node de la xarxa.
- Cada node entremig ha de prendre la decisió sobre per on ha de dirigir els paquets que rep, és a dir, en realitat parlem d’un router.
#### b-Classificació segons la topologia

La topologia d’una xarxa és la forma en que s’enllacen els seus nodes.

**b1-Topologies físiques:** És la configuració física o espacial dels nodes de la xarxa. Les topologies físiques més importants són:

#### Topologia en bus:

La topologia en bus és la topologia de xarxa més simple. Consisteix en un cable al qual es connecten totes les estacions (nodes, llocs) de la xarxa. A cada estació se li assigna una adreça. Aquesta adreça serveix per identificar l’origen i destí de la informació.

Quan una estació transmet informació, aquesta viatja en ambdós sentits fins que arriba al destinatari. Tots els nodes estan pendents de si hi ha informació viatjant pel cable. Quan es transmet informació, tots els nodes la capturen i comproven si són els destinataris. Si és així, se la queden, si no la descarten à El destinatari no elimina la informació del bus, simplement la llegeix.

-- page 51 --

Què passa als extrems? Per a que els bits no es “perdin”, als extrems hi ha dispositius per absorbir el senyal (resistència de càrrega).

Característiques

- Tots els nodes connectats directament a un enllaç.
- Tots els dispositius d’una xarxa poden veure tots els senyals de tots el altres dispositius.
- Es poden produir problemes de trànsit i col·lisions.
- Era la topologia més comú en petites xarxes d’àrea local
#### Topologia en anell:

La topologia en anell consisteix en connectar cada ordinador a dos més, de forma que es crea un anell. A una xarxa en anell, la informació circula node a node, en un únic sentit (unidireccional). Un node envia informació al següent a l’anell, aquest comprova si el missatge és per a ell:

- Si no ho és, regenera el missatge i l’envia al següent node.
- Si ho és, no regenera el missatge.

-- page 52 --

També existeix la topologia en doble anell. Aquesta topologia consisteix en dos anells concèntrics, on cada host de la xarxa està connectat a ambdós anells, però no hi ha connexió entre els dos anells. Aquest tipus de topologia augmenta la confiabilitat i la flexibilitat de la xarxa. El segon anell protegeix el primer.

#### Topologia en estrella:

A una xarxa amb topologia en estrella tots els llocs es connecten a un lloc central a través de línies de transmissió individuals. Aquest node central, sovint anomenat HUB, concentrador (actualment commutador o switch), rep els missatges de cada lloc (node, estació) i el reenvia al destí que correspongui. Com cada node (lloc, estació) té el seu propi cable, una errada en aquest cable, només afectarà al trànsit d’aquest node. Per altra banda, si falla el node central de la xarxa (que és el que centralitza totes les comunicacions), res funcionarà a la xarxa.

A més de la topologia en estrella, també existeix la topologia en estrella estesa.

És Igual a la topologia en estrella amb la diferència que cada node que es connecta amb el node central també és el centre d’una altra estrella. El cablejat és més curt i limita la quantitat de dispositius que es deuen interconnectar amb qualsevol node central. La topologia en estrella estesa és molt jeràrquica.

-- page 53 --

#### Topologia en arbre:

Topologia similar a la topologia en estrella extensa, llevat que no té un node central. Té un node d’enllaç troncal, generalment ocupat per un hub o switch, des del que es ramifiquen els altres nodes. L’enllaç troncal és un cable amb diverses capes de ramificacions, i el flux de la informació és jeràrquic. Connectat en l’altre extrem a l’enllaç troncal generalment es troba un host servidor.

#### Topologia en malla:

Topologia on cada node s’enllaça directament amb tots els altres. Si algun enllaç deixa de funcionar la informació pot circular a través de qualsevol dels altres enllaços fins arribar a l’ordinador destinatari. Permet que la informació circuli per diverses rutes a través de la xarxa. Tan sols funciona amb una petita quantitat de nodes, ja que de forma contrària la quantitat de medis necessaris per als enllaços, i la quantitat de connexions amb els enllaços es torna abrusadora.

-- page 54 --

#### Topologies alternatives o irregulars

Són topologies on no existeix un patró obvi d’enllaços i nodes. Les xarxes que es troben en les primeres etapes de construcció, o es troben mal planificades, molt sovint es connecten d’aquesta manera.

**b2-Topologies lògiques** És la forma en que les dades viatgen per les línies de comunicació (Ethernet, anell, FDDI). Normalment per difusió o per mitjà de testimonis (Tokens).

#### c-Classificació segons l’escala

Aquesta és una classificació de les xarxes en funció de l’àrea geogràfica sobre la que treballen.

#### Xarxes d’àrea personal

PAN: Personal Area Network à Xarxes d’àrea personal Es un tipus de xarxa que permet connectar diferents dispositius personals en un àrea molt petita i personal (pocs metres) i a una velocitat relativament baixa. Normalment els dispositius que s’utilitzen son mòbils, pda’s...

#### Xarxes d’àrea local o LAN

LAN: Local Area Network à xarxes d’àrea local. Una xarxa d’àrea local és un conjunt d’elements físics i lògics que proporcionen interconnexió entre dispositius a una àrea privada. Les seves característiques principals són:

- Restricció geogràfica: àmbit d’una oficina, planta d’un edifici, un edifici sencer i inclús un campus universitari.
- Velocitat de transmissió: relativament elevada (1 Gbps).
- Privacitat: tota la xarxa pertany a la mateixa organització.
- Fiabilitat en les transmissions: la taxa d’error sol ser molt baixa.

-- page 55 --

La principal funció d’una xarxa d’àrea local consisteix en que els ordinadors de la xarxa puguin compartir recursos (impressores, documents ...) entre els usuaris de la xarxa. Aquestes xarxes es poden fer servir fonamentalment de dues formes:

1. Compartint recursos à tots els PC’s són iguals.
2. Utilització d’ordinadors “privilegiats” à servidors. à Model client-servidor Els servidors proporcionen els recursos a la resta d’ordinadors. Existeixen diferents tipus de servidors:
- Servidor de disc à espai.
- Servidor de comunicacions.
- Servidor de correu electrònic.
- Servidor d’aplicacions.
- Servidor de pàgines web.
#### Xarxes d’àrea metropolitana o MAN

MAN: Metropolitan area network Una xarxa d’àrea metropolitana és bàsicament una versió més gran d’una xarxa d’àrea local i normalment es basa en una tecnologia similar. Pot connectar un grup d’oficines corporatives properes o una ciutat i podria ser privada o pública. Té una extensió màxima de poques desenes de quilòmetres i sol operar al voltant dels 10 Gbps.

#### Xarxes d’àrea estesa o WAN

WAN: Wide Area Network à xarxes d’àrea estesa. Les xarxes d’àrea estesa són xarxes que comuniquen equips a una àrea geogràfica molt àmplia. Per exemple països o continents i permeten una velocitat de transmissió molt alta (1 Tbps) Normalment les línies de transmissió que utilitza una WAN són línies públiques i compartides per múltiples usuaris simultàniament. Es caracteritzen per:

- Gran extensió de terreny.
- Línies públiques.
- Usuaris simultanis.
- Capacitat de transmissió major que les LAN.
- Taxes d’error més elevades.

-- page 56 --

### <u>3.3-CABLATGE I CONNECTORS</u>

#### Els cables de parell Trenat

L’elecció d’un bon sistema de cablejat és de vital importància a les instal·lacions. La inversió estimada per a cablejat sol ser del 6% del cost total à està comprovat que el 70% de les errades produïdes a la xarxa es deuen a defectes al cablejat. Constitueixen el mode més simple i econòmic de tots els mitjans de transmissió. Consisteixen en 8 cables de coure embotits en un aïllant entrecreuats en forma d’espiral. Tant la transmissió com la recepció fan servir un parell de conductors que, si no estan apantallats, són molt sensibles a interferències produïdes per la inducció electromagnètica d’uns conductors amb els altres (això és el que fa que de vegades escoltem converses alienes a la nostra per telèfon). Un cable apantallat és aquell que està protegit de les interferències elèctriques externes, normalment a través d’un conductor elèctric extern al cable (per exemple: una malla metàl·lica).

Un mode de resoldre el problema de les interferències, consisteix en trenar els parells. Això fa que les intensitats de transmissió i recepció anul·lin les pertorbacions electromagnètiques sobre altres conductors pròxims. Aquesta és la raó per la que aquest tipus de cables s’anomenen cables de parells trenats.

Els tipus de cables de parells trenats que existeixen són:

- Cable UTP (Unshielded Twisted Pair)
- Cable STP (Shielded Twisted Pair)
- Cable FTP (Foiled Twisted Pair)
#### Tipus – Cable UTP

Cable no apantallat. El cable UTP és un cable de parells trenats sense recobriment metàl·lic, de mode que és sensible a les interferències. És important guardar la numeració dels parells, en cas contrari l’efecte del trenat no serà eficaç, disminuint sensiblement o inclús impedint la capacitat de transmissió.

Característiques:

- Barat.
- Flexible.
- Fàcil d’instal·lar.

-- page 57 --

- El connector més freqüent és el RJ45, però també es poden fer servir els RJ11.
Quan es vol connectar 2 ordinadors directament per les seves targetes de xarxa, sense cap dispositiu intermedi, s’ha de fer servir un cable de parells trenats creuats. Aquest cable el que fa és alterar l’ordre dels parells per a que el que és recepció a un extrem sigui emissió a l’altre i viceversa. Si els ordinadors es volen connectar a través d’un altres dispositiu (com un switch, router) el cable que s’ha de fer servir és un cable de parells trenats normal.

#### Tipus – Cable STP

Cable apantallat. El cable STP és similar al cable UTP, però se li afegeix **un recobriment metàl·lic als parells i al conjunt** **sencer per evitar les interferències externes**. Aquest recobriment ha d’estar connectat al terra de la instal·lació. Apantalla els parells i el grup sencer.

Característiques:

- Cables més protegit, però menys flexible.
- El connector més freqüent és el RJ49.
#### Tipus – Cable FTP

En aquest tipus de cable, igual que en l’UTP, els **seus parells no estan apantallats, però sí disposa** **d’una malla global per millorar la seva protecció enfront a les interferències externes**.

Característiques:

- El connector més freqüent és el RJ45.
#### Classificacions – Categories

Cada categoria especifica unes característiques elèctriques pel cable:

- Atenuació
- Capacitat de línia
- Impedància (és la oposició a la resistència que un circuit, en aquest cas el cable, ofereix al pas de corrent alterna a una determinada freqüència).
Tipus:

- Categoria 1: cable de parells trenats sense apantallar, que s’adapta a serveis de veu, però no de dades.
- Categoria 2: cable de parells trenats sense apantallar. Aquest cable té 4 parells trenats i està certificat per transmissions de 4 mbps (Mbit/s).
- Categoria 3: cable de parells trenats que suporta velocitats de transmissió de 10 mbps d’Ethernet 10Base-T. La transmissió d’una xarxa Token Ring és de 4mbps. Aquest cable té 4 parells.
- Categoria 4: cable de parells trenats certificat per velocitats de 16 mbps. Aquest cable té 4 parells.
- Categoria 5: cable de coure de parells trenats de 4 fils de 100 Ohms. La transmissió d’aquest cable pot arribar a 100 mbps.
- Categoria 6: cable de parells trenats que s’utilitza per a transmissions de 1 gbps (Gbit/s).

-- page 58 --

- Categoria 7: cable de parells trenats que s’utilitza per a transmissions de 10 gbps (Gbit/s).
#### Aplicacions

- És el mitjà més utilitzat en xarxes de telefonia.
- El seu ús és bàsic en l’establiment de xarxes de comunicacions dins d’edificis.
- També es fa servir en xarxes d’àrea local dins d’edificis per la connexió d’ordinadors.
### <u>Connectors</u>

- RJ45 (mascle)
- JACK-RJ45 (femella)
#### El cable coaxial

El cable coaxial, a l’igual que el cable de parells trenats, té 2 conductors, però està construït de forma diferent per a que pugui treballar a un rang més gran de freqüències.

La seva estructura és la d’un cable format per un conductor central massís o compost per múltiples fibres al que rodeja un aïllant dielèctric de diàmetre més gran. Una malla exterior aïlla d’interferències al conductor

-- page 59 --

central. Per últim, utilitza un material aïllant per recobrir i protegir tot el conjunt (un dielèctric és un element no conductor de la electricitat).

### <u>Característiques</u>

- Velocitat 10 – 100 Mbps.
- Es fa servir per transmetre senyals analògiques i digitals.
- És capaç d’arribar a amples de banda 80 MHz – 400 MHz.
### <u>Aplicacions</u>

- És el mitjà de transmissió més versàtil.
- Distribució de televisió.
- Telefonia.
- LAN’s.
### <u>Connectors</u>

El connector que es fa servir pes cables coaxials és el BNC.

#### La fibra òptica

La fibra òptica permet la transmissió de senyals lluminoses. La fibra òptica és insensible a interferències electromagnètiques externes.

-- page 60 --

Quan un senyal supera freqüències de 10<sup>10</sup>, es parla de freqüències òptiques. Els mitjans conductors metàl·lics son incapaços de suportar aquestes freqüències tan elevades i són necessaris mitjans de transmissió òptics à es necessiten fonts especialitzades:

- Làser: produeix una llum d’una única freqüència i tota la emissió es produeix en fase.
- Díodes LED: són semiconductors que produeixen llum quan es polaritzen elèctricament.
El cable de fibra òptica consta bàsicament d’un nucli, un revestiment i una coberta externa protectora. El nucli és el conductor del senyal lluminós. El senyal és conduït per l’interior del nucli fibrós, i no pot escapar d’ell, seguint les reflexions internes que es produeixen i impedint l’escapament d’energia.

### <u>Tipus</u>

- Fibra monomode: la llum viatja sobre l’eix del cable (també anomenada forma axial). El diàmetre sol ser 5 – 8 μm.
- Fibra multimode: les ones de llum entren en el tub amb diferents angles i viatgen de forma no axial, el que significa que reboten a un costat i a un altre a les parets del tub de vidre. El diàmetre sol ser 30 – 50 μm.

-- page 61 --

La fibra monomode s’utilitza normalment per WAN (per exemple: connexions switch a switch entre companyies telefòniques). La fibra multimode s’utilitza freqüentment en LAN.

La fibra monomode és més ràpida que la multimode perquè el seu diàmetre és més petit. La fibra monomode permet un únic mode o color de llum; és tan estreta que els rebots, i per tant la dispersió que limita la freqüència, no poden produir-se. La fibra multimode és molt més ampla i poden passar diferents nodes de llum. Les ones de llum tenen espai per rebotar, perdent energia i dispersant el pols.

### <u>Característiques</u>

- Millor ample de banda
- Mida i pes menor.
- Menor atenuació.
- Aïllament electromagnètic: no es veu afectada per camps electromagnètics.
- Separació entre repetidors major.
- Funciona a un rang de freqüències 1014 – 1015 Hz, cobrint tot l’espectre visible i part de l’infraroig.
### <u>Aplicacions</u>

- Transmissions a llarga distància.
- Transmissions metropolitanes.
- Bucles d’abonat: fibres que van directament a les centrals de commutació.
- LAN’s.

-- page 62 --

### <u>Connectors</u>

- Connectors FC:
- Connectors ST:
- Connectors SC:
- Connectors E2000:
- Connectors ortoclip:

-- page 63 --

### <u>3.5-CONFIGURACIÓ DEL PROTOCOL TCP/IP EN UN CLIENT DE XARXA. ADRECES IP. MÀSCARES DE SUBXARXA.</u>

En aquest apartat es fa un breu resum on s’explica la configuració de xarxa d’un equip des del punt de vista teòric, que cal adaptar configurar als diferents equips per tal d’arribar a tenir una connexió de xarxa correcte. Aquí s’estudia IPv4, màscares de subxarxa, DNS i porta d’enllaç predeterminada.

### <u>3.5.1-Funcionament de IPv4</u>

IP envia els paquets des de la xarxa on s’originen fins a la xarxa de destí. Per tant l’esquema d’adreçament ha d’incloure un identificador per a les dues xarxes. Gràcies a l’identificador de la xarxa de destí, IP pot entregar un paquet a aquesta xarxa. Quan el paquet arriba a un router connectat a la xarxa de destí, IP ha de localitzar l’ordinador concret dins d’aquella xarxa. Aquest funcionament es molt semblant al del sistema de correu postal. Quan el correu ja està en ruta, primer s’ha d’entregar a l’oficina postal de la ciutat de destí fent servir el codi postal, desprès, aquesta oficina ha de localitzar al destinatari final en aquesta ciutat fent servir l’adreça. Es un procés de dos passos. De forma que una adreça IP és un número de 32 bits, separat per punts cada 8 bits i té dues parts ben diferenciades:

1. Identificador de xarxa:
2. Identificador de host dins de la xarxa
Exemple: 192.168.0.25

### <u>3.5.2.- Adreçament amb classes (classful)</u>

A Internet hi ha molts tipus de xarxes en funció de l’organització a la que pertanyen. El protocol IP ha de ser capaç de dimensionar qualsevol tipus de xarxa, des d’una multinacional amb moltes xarxes amb moltes màquines, fins a petites organitzacions que treballen amb un nombre petit de màquines. Es van definir diferents tipus de xarxes:

- Classe A: xarxes grans, amb un nombre gran de màquines/hosts
- Classe B: xarxes mitjanes, amb un nombre moderat de màquines/hosts
- Classe C: xarxes petites, amb poques màquines/hosts
Aquests 3 tipus de xarxes utilitzen la mateixa estructura per assignar adreces IP, i aquesta mateixa classificació s’utilitza per determinar el tipus d’adreça IP à els primers bits de cada adreça identifiquen la classe de la xarxa.

#### Classe A

-- page 64 --

Ha de permetre adreçar un gran nombre de màquines. Utilitza el primer byte com identificador de la xarxa i els 3 bytes restants com identificadors de la màquina. A més, el primer bit del primer byte ha de ser sempre 0.

0 7 bits. 8 bits <u>.</u> 8 bits <u>.</u> 8 bits

xarxa (7 bits) host (24 bits)

- Com el primer bit és sempre 0, hi ha 7 bits de xarxa à es poden tenir 2<sup>7</sup> xarxes diferents (128).
- Hi ha 24 bits de host à es poden tenir 2<sup>24</sup> (16.777.216) màquines diferents a cada xarxa.
La classe A permet crear 128 xarxes amb 2<sup>24</sup> màquines a cada una. Realment són 126 xarxes, perquè les xarxes 0 i 127 estan reservades. RANG:

- En decimal: 0.0.0.0 – 127.0.0.0
- En binari: 00000000.00000000.00000000.00000000 – 01111111.00000000.00000000.00000000
#### Classe B

Utilitza els dos primers bytes com identificadors de la xarxa i els 2 bytes restants com identificadors de la màquina. A més, els dos primers bits del primer byte han de ser sempre 10.

1 0 6 bits <u>.</u> 8 bits. 8 bits <u>.</u> 8 bits

xarxa (14 bits) host (16 bits)

- Com els 2 primers bits són sempre 10, hi ha 14 bits de xarxa à es poden tenir 2<sup>14</sup> xarxes diferents (16.384).
- Hi ha 16 bits de host à es poden tenir 2<sup>16</sup> (65.534) màquines diferents a cada xarxa.
La classe B permet crear 16.384 xarxes amb 2<sup>16</sup> màquines a cada una. RANG:

- En decimal: 128.0.0.0 – 191.255.255.255
- En binari: 10000000.00000000.00000000.00000000 – 10111111.11111111.00000000.00000000
#### Classe C

Utilitza els tres primers bytes com identificadors de la xarxa i l’últim com identificador de la màquina. A més, els tres primers bits del primer byte han de ser sempre 110.

1 1 0 5 bits <u>.</u> 8 bits <u>.</u> 8 bits. 8 bits

xarxa (21 bits) host (8 bits)

- Com els 3 primers bits són sempre 110, hi ha 21 bits de xarxa à es poden tenir 2 xarxes diferents (2.097.152).
- Hi ha 8 bits de host à es poden tenir 2 (256) màquines diferents a cada xarxa.

-- page 65 --

La classe C permet crear 2.097.152 xarxes amb 2 màquines a cada una. RANG:

- En decimal: 192.0.0.0 – 223.255.255.255
- En binari: 11000000.00000000.00000000.00000000 – 11011111.11111111.11111111.00000000
#### Classe D

És una classe definida per suportar multicast. S’utilitzen per enviar un missatge de forma múltiple a diferents hosts de diferents xarxes. Utilitza els tres primers bytes com identificadors de la xarxa i l’últim com identificador de la màquina. A més, els quatre primers bits del primer byte han de ser sempre 1110.

1 1 1 0 4 bits 8 bits 8 bits 8 bits

## <u>. .</u>.

#### xarxa (20 bits) host (8 bits)

- Com els 4 primers bits són sempre 1110, hi ha 20 bits de xarxa à es poden tenir 2<sup>20</sup> xarxes diferents (1.048.576).
- Hi ha 8 bits de host à es poden tenir 2<sup>8</sup> (256) màquines diferents a cada xarxa.
La classe D permet crear 1.048.576 xarxes amb 2<sup>8</sup> màquines a cada una. RANG:

- En decimal: 224.0.0.0 – 239.255.255.255
- En binari: 11100000.00000000.00000000.00000000 – 11101111.11111111.11111111.00000000
#### Classe E

És una classe de tipus experimental. Utilitza els tres primers bytes com identificadors de la xarxa i l’últim com identificador de la màquina. A més, els quatre primers bits del primer byte han de ser sempre 1111.

1 1 1 1 4 bits 8 bits 8 bits 8 bits

## <u>. .</u>.

#### xarxa (20 bits) host (8 bits)

- Com els 4 primers bits són sempre 1111, hi ha 20 bits de xarxa à es poden tenir 2<sup>20</sup> xarxes diferents (1.048.576).
- Hi ha 8 bits de host à es poden tenir 2<sup>8</sup> (256) màquines diferents a cada xarxa.
La classe E permet crear 1.048.576 xarxes amb 2 màquines a cada una. RANG:

-- page 66 --

- En decimal: 240.0.0 – 255.255.255.0
- En binari: 11110000.00000000.00000000.00000000 – 11111111.11111111.11111111.00000000
### <u>3.5.3- Màscares de xarxa</u>

Una màscara de xarxa és una seqüència de 32 bits que serveix per distingir amb facilitat quina part de l’adreça IP són bits de xarxa i quina part són bits de host. Una màscara es construeix, posant a 1 tots els bits que pertanyen a la part de xarxa i a 0 tots els bits que pertanyen a la part de host à **L’IDENTIFICADOR** **DE XARXA** és la porció de l’adreça IP que encaixa amb els bits a 1 de la màscara.

- Màscara classe A: 11111111.00000000.00000000.00000000 à 255.0.0.0
- Màscara classe B: 11111111.11111111.00000000.00000000 à 255.255.0.0
- Màscara classe C: 11111111.11111111.11111111.00000000 à 255.255.255.0
Sembla redundant assignar una màscara a una xarxa, sabent que a partir dels primers bits de l’adreça es pot saber a quin tipus pertany, però aquest sistema permet crear subxarxes (que es veuran més endavant).

De vegades, es pot veure una adreça IP amb la màscara afegida: Exemple: 147.83.153.100/24

- 24 és el nombre de bits a 1 a la màscara à 11111111.11111111.11111111.00000000 à classe C
Segons això:

- /8 es correspon a màscara de classe A.
- /16 es correspon a màscara de classe B.
- /24 es correspon a màscara de classe C.
#### Identificació de la xarxa.

A partir d’una adreça IP d’un host i la seva màscara associada, es pot saber l’adreça de la xarxa a la que pertany aquest host. Per saber-ho, es fa un AND lògic amb l’adreça IP i la màscara i el resultat és només la part de l’adreça que identifica la xarxa, i per tant és l’adreça de la xarxa. Exemple: IP: 169.167.202.2 à 10101001.10100111.11001010.00000010 Màscara: 255.255.0.0 à 11111111.11111111.00000000.00000000

|1 0|1 0|1 0 0|1|1 0|1 0|0 1 1|1|1 1 0|0 1|0 1|0|0 0 0|0 0|0 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|1 1|1 1|1 1 1|1|1 1|1 1|1 1 1|1|0 0 0|0 0|0 0|0|0 0 0|0 0|0 0|0|
|1 0|1 0|1 0 0|1|1 0|1 0|0 1 1|1|0 0 0|0 0|0 0|0|0 0 0|0 0|0 0|0|

## ... ...

...

El resultat és 10101001.10100111.00000000.00000000, que en decimal és 169.167.0.0

Com saben dos hosts a l’examinar la seva adreça IP si pertanyen a la mateixa xarxa? Cada un dels hosts ha de fer un AND lògic entre la seva adreça i màscara, obtenint així l’adreça de la xarxa.

-- page 67 --

### <u>3.5.4-Adreces IP reservades</u>

Hi ha certes adreces IP reservades i no es poden utilitzar a l’assignar una adreça IP a una màquina.

#### Adreça de xarxa

Una adreça de xarxa (IP que s’utilitza per especificar la xarxa) s’expressa posant tots els bits que corresponen a la part de host a 0. Exemple:

- Classe A: 12.0.0.0
- Classe B: 160.12.0.0
- Classe C: 200.100.100.0
#### Adreça 0.0.0.0

Una adreça IP amb:

- Tots els bits de xarxa a 0 à significa aquesta xarxa.
- Tots els bits de host a 0 à significa aquest host.
- Tots els bits de xarxa a 1 à significa totes les xarxes.
- Tots els bits de host a 1 à significa tots els hosts.
Les adreces que compleixen amb alguna de les característiques de la llista, no s’utilitzen com adreces IP de màquines, però sí com adreça IP de destí alhora d’enviar paquets IP.

L’adreça 0.0.0.0 s’utilitza com valor per defecte d’una xarxa que no té adreça IP assignada. Es sol fer servir en sistemes amb DHCP. Aquesta és l’adreça d’una màquina fins que el servidor DHCP li assigna una.

#### Adreça 127

Normalment és 127.0.0.1 S’utilitza per operacions de “Loopback”. Qualsevol paquet enviat a aquesta adreça, s’envia automàticament al host que va enviar el paquet (a l’origen). És una adreça de classe A à 127.0.0.0. Els bits de host poden tenir qualsevol valor perquè està reservada tota la xarxa. Exemple: 127.0.3.87, 127.1.1.1

#### Adreça 255

Està reservada per les operacions de “Broadcast”. Només s’utilitza com adreça de destí d’un paquet.

- Quan tots els bits de host són 255 à el missatge s’envia a tots els host d’una mateixa xarxa.
- Quan tots els bits de xarxa són 255 à el missatge s’envia a totes les xarxes.
Exemple:

- 192.165.3.255/24: missatge a tots els hosts de la xarxa 192.165.3.0.
- 15.255.255.255/8: missatge a tots els hosts de la xarxa 15.0.0.0.
Broadcast a l’adreça 255.255.255.255, en teoria hauria d’enviar un missatge a tots els hosts de totes les xarxes, però els routers no retransmeten un paquet IP amb aquesta adreça de destí à acaba sent un broadcast a tots els hosts de la xarxa a la que pertany el host que envia el broadcast.

-- page 68 --

### <u>3.5.5-Porta d’enllaç predeterminada</u>

Una porta d’enllaç predeterminada normalment correspon a un router, proxy o element que ens permet l’accés a Internet o a d’altres xarxes. A l’hora de configurar-lo als sistemes operatius només s’ha de tenir en compte que l’administrador de la xarxa ens ha de proporcionar la seva adreça IP per tal de configurar-la als diferents equips

### <u>3.6-QUÈ ÉS UN SISTEMA DE RESOLUCIÓ DE NOMS?</u>

A una xarxa TCP/IP les màquines s’identifiquen mitjançant la seva **adreça IP**, però per les persones resulta molt més senzill recordar un **nom** que s’associa a una màquina concreta. Inicialment es van inventar un sistema de resolució de noms molt senzill, consistia en mantenir un fitxer on hi hagués la relació entre un nom i la seva IP. Això era pràctic amb una xarxa amb poques màquines, aquí cada propietari l'havia d'actualitzar manualment aquest fitxer. però el nombre de servidors va anar augmentant i va fer impossible el manteniment d'aquests fitxers. Al 1983, Paul Mockapetris va dissenyar el DNS per guardar de forma estructurada, els noms de tots els servidors connectats a Internet.

El servei de resolució de noms (actualment DNS: Domain Name system) o sistema de noms de domini proporciona un mecanisme de traducció de noms de dominis a adreces IP úniques.

La gran utilitat actual del DNS recau a nivell WAN, ja que els servidors web tenen una IP pública i el servei DNS permet associar un nom de domini per adreçar-lo a aquella IP. Cal destacar que un mateix servidor web, amb una única IP pública pot estar associat a molts noms de domini (configuració que es realitza fent servir virtual hosts). També cal destacar que un nom de domini pot estar associat a múltiples IP's, això permet distribuir càrrega entre els servidors i fer fins i tot balanceig de càrrega.

### <u>3.6.1-Sistemes de resolució de noms</u>

Els sistemes de resolució de noms tal com ja s'ha comentat s'encarreguen fonamentalment de traduir un nom que és fàcil de recordar per les persones a una adreça IP que és el que fan servir els ordinadors (en la capa de xarxa) per tal de comunicar-se.

Cal tenir present que a partir de Windows 2000 es fa servir com a resolució de noms per defecte el servei **DNS**. Si aquest no funciona o no està configurat es realitza el procés de resolució de noms anomenat de **NetBIOS**. En les versions prèvies a Windows 2000, la resolució de noms per defecte es feia via NetBios i si el nom es de més de 15 caràcters o la resolució NetBios no funcionava, es feia servir la resolució per DNS.

**WINS** (Windows Internet Naming Services) és la implementació de la resolució de noms que fa servir NetBios. WINS fa servir el protocol NBNS per tal de resoldre noms. A les següents captures de Wiresharks podem veure un exemple de intent de resolució de noms via WINS. En aquest cas desconfigurem el dns de la nostra màquina, posem a capturar Wireshark i provem de fer ping a stargate.

-- page 69 --

### <u>3.6.2-Introducció al DNS</u>

El DNS proporciona una **base de dades distribuida** que permet obtenir les IP's dels ordinadors a partir dels seus noms. Quan es treballa amb DNS cal entendre el significat de:

1. Nom del host o "**hostname**":
a. El hostname identifica un host individual en el DNS. Normalment podem dir que és el nom de l'ordinador però realment és una entrada en la base de dades del dns anomenada "host record" que contè el nom de l'ordinador i més detalls de com es fa servir el nom de l'ordinador a la xarxa. Aquest hostnames els assignen normalment els administradors de la xarxa.
2. Nom del domini o "**Domain Name**" :
a. Un nom de domini és la identitat lògica de una xarxa en DNS. Els noms de dominis segueixen un esquema de noms organitzat en forma d'arbre. Els períodes o punts es fan servir per separar els components del noms o els nivells del nom de domini. El primer nivell és el que s'anomena Top-Level domains, els quals descriuen un conjunt de xarxes a les que pertany el domini (exemple .edu, per tasques educatives). El següent nivell corresponen als nivells pares normalment relacionats amb els noms de les organitzacions o empreses. A continuació poden haver altres nivells (nivells fills) que pertanyin a hosts individuals o a subnivells empresarials. Per exemple secretaria.uab.edu.
3. Nom completament qualificat del domini o "**Fully qualified domain name**"
a. Tots els hosts d'una xarxa TCP/IP tenen el que s'anomena un nom completament qualificat del domini o FQDN. Aquest combina el nom de la màquina i el nom del domini i serveix per identificar de forma unívoca el host. per exemple el host anomenat pc1 de l'organització anterior tindria com a FQDN pc1.secretaria.uab.edu.
4. Resolució de noms o "**name resoluction**"
a. La resolució de noms és el procés pel qual es troba la correspondència entre nom i IP i a la inversa. Quan una aplicació es vol comunicar amb un altre host de la xarxa necessita la IP del host. Normalment l'aplicació coneix el nom i per tant ha de buscar la IP per poder-se comunicar. Per fer-ho l'aplicació mira la caché de DNS per veure si aquest nom ja s'havia resolt abans. si això no havia passat l'aplicació pregunta al servidor DNS configurat a l'equip, si aquest DNS no sap la correspondència ho demanarà a altre DNS. Aquesta explicació és una versió simplificada del que realment passa. A vegades cal resoldre el nom a partir de la IP i a aquesta cerca de l'anomena resolució inversa i és realitza de la mateix forma que l'anterior però a la inversa.

-- page 71 --

### <u>3.7-SISTEMES D'ESPAIS DE NOMS PLANS I JERÀRQUICS</u>

Un **espai de noms o namespace** és un conjunt de noms en el que tots són únics. Si es concreta una mica més podem dir que un espai de noms és un **contenidor abstracte** en el que un grup d'un o més identificadors únics poden existir. Un identificador definit en un espai de noms està associat amb aquell espai de noms. Podem diferenciar dos tipus de sistemes d'espais de noms:

1. El primer serien els **sistemes d'espai de noms plans**, aquests són sistemes en el que no existeix cap jerarquia que permeti classificar un nom dins d'una categoria. Aquest sistemes de noms eren els més primitius on en un fitxer i tots els hosts tenien la llista de noms de domini complerta i l'actualitzaven diàriament. Avui en dia encara es fan servir a les xarxes locals fent servir el **fitxer** **hosts**.
2. El segon tipus són els **sistemes d'espai de noms jeràrquics,** en aquest cas sí que existeix una jerarquia a l'hora de construir el nom complet de l'ordinador. Aquest és el sistema d'espai de noms que es fa servir actualment degut a a que s'han de registrar de l'ordre de 50.000 nous noms diaris. De forma que permet una gestió distribuïda i descentralitzada.
Exemple d'espai de **nom pla**: PepePerez Exemple de resolució de **nom jeràrquic**: pepeperez.iessabadell.barcelona.catalunya

L'avantatge fonamental de l'espai de noms jeràrquic consisteix en que aquest es pot fer **una gestió dels** **noms de forma descentralitzada**. En canvi, en el sistema d'espai de noms pla una única entitat hauria de gestionar que tots els noms fossin únics.

-- page 72 --

### <u>3.7.1- Espai de noms Jeràrquic</u>

L'espai de noms de domini és un arbre de noms de domini controlat des de un servidor DNS. Està format per tots els noms de nivell inferior

El FQDN o nom de domini completament qualificat, defineix un nom de domini complet, es a dir inclou el nom d'una màquina o host i no de serveis. El FQDN no ha de excedir dels 255 caràcters, on s'inclouren les lletres, els dígits i els guions (no ñ ni ç ni amb accents).

En l'exemple de la figura anterior podem dir que el seu FQDN és: **host-a.ejemplo.microsoft.com**

Un servidor dns té registres dels noms de dominis i dels serveis que tenen sota la seva autoritat delegada, es a dir, dels que poden administrar o configurar.

-- page 73 --

### <u>3.7.2-Tipus de dominis genèrics</u>

Fins al 1985 ningú podia obtenir un nom de domini, ja que només existia .arpa que pertanyia al l'exercit dels Estats Units. Entre 1985 i 2006 es van crear uns 280 més dominis genèrics. Els tipus més importants són:

1. **gTLD (global Top Level Domains):** Són els dominis genèrics de primer nivell, són els anomenats globals o internacionals.
a. Es poden llogar per tot el mon per un preu de 35 $ per any:
i. .com : Companyies ii. .net : Telecomunicacions iii. .org: organitzacions sense ànim de lucre iv. .info: informació
b. Es poden llogar amb algunes restriccions
i. .biz: Per empreses o negocis simula la primera part fonètica de "business" ii. .name : per noms propis pepito.name iii. .pro: per a professionals de diferents sectors iv. .int: per organitzacions amb tractats internacionals i organitzacions no governamentals
v. .edu: Per universitats i instituts d'educació vi. .mil: Pel departament de defensa dels estats units vii. .gov: Per organismes governamentals dels Estats Units.
c. **sTLD (sponsored Top Level Domains):** Dominis patrocinats per alguna fundació independent s'obtenen pagant uns 50.000 $
i. .aero: Per aeroports ii. .coop: per societats cooperatives iii. .museum: per museus iv. .travel : per agències de viatges
d. **mTLD (mobile Top Level domain):** Són els patrocinats per mòbils .mobi
e. ITLD: Patrocinats per una llèngua com .cat pel català
f. **ccTLD (country code Top level domain):** Són dominis geogràfics o country codes, regulats per ISO en la llèngua materna. Escrits en ASCII
i. .es, .eu, uk....
2. **SLD (Second Level Domain):** algunes autoritats creen un segon nivell genèric com Espanya
i regne unit: nom.es, org.uk

3. **IDN (Internacionalized Domain name):** Són conversions de llengües no llatines a ASCII.
4. Dominis de Tercer nivell: són subdominis, els que lloga una empresa: pepsi.com.uk

-- page 74 --

### <u>3.7.3-Delegació</u>

Existeix la possibilitat de **delegar a un nivell inferior l'administració i la configuració dels noms de** **dominis**. ICANN (Internet Corporation for assigned Names and Numbers) controla la delegació i el lloguer dels gTLD i dels ccTLD. A Espanya Red.es (govern d'Espanya) delega i permet llogar els dominis de segon ni tercer nivell. La delegació és una administració descendent l'autoritat superior pot delegar l'administració, coordinant els resultats i beneficiant a tothom.

### <u>3.8-FUNCIONAMENT DELS DNS-PROCÈS DE RESOLUCIÓ DE NOMS</u>

El servei DNS està basat en el model client/servidor. Ja que un client DNS demana a un servidor DNS la traducció d'un nom a una IP o a la inversa. El servidor de noms ha d'estar configurat al sistema operatiu del client. Normalment es configuren 2 servidors de noms per equip el primari i el secundari o alternatiu.

La consulta s'envia al servidor DNS primari pel **port 53** i si aquest no contesta llavors s'envia al servidor secundari. si es fa un ping des de la consola a www.nyt.com i capturem amb wireshark la trama, es pot veure la informació rellevant:

-- page 75 --

### <u>3.8.1-Consultes recursives i consultes iteratives</u>

Existeixen dues formes de realitzar les consultes als servidors DNS. Les consultes recursives i les consultes iteratives:

#### A-Consultes recursives

Quan un client fa una consulta a un servidor, aquest verifica les seves dades locals (caché local o fitxers hosts) i ofereix la millor resposta. Si no contés amb aquesta informació, consulta al servidor arrel que menys trigui en oferir una resposta, aquest a la vegada consultarà al intermedi i així successivament fins arribar al servidor autoritatiu. Un cop que el servidor autoritatiu respon al nivell anterior de forma encertada o amb error, es van retornant els missatges fins arribar de nou al servidor local i d'aquest al client. A aquest procés de l'anomena consulta recursiva. A la següent figura es pot veure el funcionament del tipus de consulta recursiva.

-- page 76 --

#### B-Consultes iteratives

En la consulta iterativa el servidor DNS, si no té la informació demanada, llança una consulta a un nivell superior fins obtenir una resposta. Aquest li envia l'adreça d'un servidor intermedi que li pot ajudar a resoldre-ho. Ara el servidor dns local llança la petició al dns intermedi per demanar la consulta i si aquest no la té li dirà quin altre dns intermedi o autoritatiu la té. Es seguiria iterant per tants servidors com calgui fins arribar al servidor autoritatiu que respongui o que doni un error. A la següent figura es pot veure el mode de funcionament de la consulta iterativa.

#### C-Resolució inversa

La resolució inversa es justament al revés, es consulta **una IP per tal de trobar el seu nom de domini**. Es feia servir pels protocols RARP (Reverse Address Resolution Protocol)

-- page 77 --

### <u>3.9-SERVIDORS DE NOMS</u>

### <u>3.9.1-Característiques</u>

Els servidors de noms són sistemes informàtics que tenen instal·lat un programari que permet administrar i consultar les bases de dades de noms de domini. Existeixen per Linux, Windows, Mac OS, etc. El programa que s'utilitza amb més freqüència és BIND. Bind (Berkeley Internet Name Domain) com a servidor DNS, per ser el més utilitzat.

### <u>3.9.2-Tipus (Primari, secundari, caché, reenviador)</u>

Existeixen molts tipus de servidors DNS, però o són una combinació o es poden resumir en aquests tipus:

1. **Primari (master):** és un servidor autosuficient, on podrem actualitzar, modificar o afegir noms de domini. Hem de tenir almenys un si ens han delegat una zona o domini, però no té sentit si no som autoritat delegada de cap zona. Si tenim diversos es fa difícil l'administració, però contestarà el que hagi trigat menys temps en les proves del client.
2. **Secundari (slave):** depèn d'un servidor primari, el secundari li demana una còpia de solament lectura cada cert temps. No pot existir si no té associat un servidor primari que li permeti demanar i rebre còpies de la base de dades. S'acostuma a fer servir com a servidor redundant i és més que aconsellable. Per defecte, entre secundaris i primaris no s'ha d'excedir de tres servidors.
3. **Cache (hint):** s'utilitza quan no tenim la delegació de cap zona o domini. Fa una còpia dels noms de domini més utilitzats durant un cert temps, per accelerar les consultes i minimitzar el tràfic de la xarxa.
4. **Reenviador (forward):** serveix per descarregar el tràfic local i la càrrega de treball dels servidors DNS externs.. Normalment s'usen els servidors d'un ISP propi o d'un conegut i que sigui molt ràpid. **Els resolvers** o resolvedors són una biblioteca de rutines que té el servidor DNS per consultar les bases de dades distribuïdes de noms de domini.

-- page 78 --

### <u>3.10-QUÈ ÉS UN SISTEMA DE CONFIGURACIÓ AUTOMÀTICA DE XARXA?</u>

DHCP significa **protocol de configuració dinàmica de host (Dinamic Host Configuration Protocol)**. És un servei basat en el model client/servidor i va ser creat en 1993 pel grup de treball de configuració dinàmica d'equips del IETF (aquesta organització és l'encarregada de definir els protocols d'Internet, [http://www.ietf.org](http://www.ietf.org)). En 1967 es va iniciar una sèrie de documents, anomenats RFC, que descriurien el conjunt de protocols d'Internet (en castellà es poden consultar en l'adreça [http://www.rfc-es.org/](http://www.rfc-es.org/) encara que només estan traduïts els més importants). Aquest protocol, per a la versió 4 del protocol IP, està descrit en els RFC 2131, que descriu la configuració del client DHCP, i 2132, que descriu la configuració del servidor DHCP (i que va ser publicat en 1997). Per a la versió 6 del protocol IP és el RFC 3315 el que descriu el servei DHCP (i que es va publicar al juliol 2003).

El protocol DHCP utilitza els **ports 67 i 68 UDP** (User Datagram Protocol) per a la comunicació entre el servidor i el client. Tots els dispositius connectats a una xarxa TCP/IP s'identifiquen mitjançant una adreça IP única i la màscara de subxarxa determina la subxarxa a la qual pertany aquest dispositiu. El nombre d'adreces IP és limitat i si la xarxa creix es fa necessari habilitar un servei que assigni de forma dinàmica adreces IP, de manera que un mateix equip pot tenir assignada una adreça IP diferent en cada connexió. En altres paraules, els clients d'una xarxa que utilitzin aquest protocol DHCP fa servir adreces IP que els «lloga» o «contracta» un servidor (no ha de ser necessàriament local). D'aquesta forma, cada vegada que la màquina client arrenca, **demana una adreça IP o una renovació de la qual té «llogada»** en aquest moment. El servidor DHCP permet configurar de forma automàtica:

1. Adreça IP del client.
2. Màscara de subxarxa.
3. Temps de concessió.
4. Temps de renovació.
5. Temps de reconexió.
De forma opcional pot configurar :

1. Porta d'enllaç
2. Nom del domini DNS
3. En xarxes Windows també pot assignar el tipus de node WINS/NBT i servidor WINS.

-- page 79 --

Pel que fa a l'assignació d'adreces IP, el servei DHCP té tres possibilitats:

1. **Assignació manual o estàtica:** assigna una adreça IP a una màquina determinada. Se sol utilitzar quan es vol controlar l'assignació d'adreça IP a cada client, i evitar, també, que es connectin clients no identificats.
2. **Assignació automàtica:** assigna una adreça IP de forma permanent a una màquina client la primera vegada que fa la sol·licitud al servidor DHCP i fins que el client l'allibera. Se sol utilitzar quan el nombre de clients no varia massa.
3. **Assignació dinàmica:** assigna a una màquina client una adreça IP de forma temporal (leases). Així es «racionen» les adreces IP. Segons la freqüència d'altes/baixes de clients i la quantitat d'adreces disponibles. Es concedeix més o menys temps de «lloguer». Per exemple, un temps baix de 10 minuts per a connexions/desconnexions freqüents dels clients.
Però no sempre l'assignació manual porta amb si inconvenients. Sovint és imprescindible utilitzar aquest tipus d'assignació d'adreces IP per diferents motius. Per exemple, el cas més simple és per no disposar de servidor DHCP. També és possible que es vulgui fer un control de màquina per IP, o muntar un servidor d'impressió en una màquina concreta, o si es disposa a la xarxa de diversos ordinadors, muntar encaminaments entre elles.

#### Conceptes preliminars

**Interval d'exclusió.** Algunes adrecis IP que estan incloses en l'àmbit que s'administra pot ser que no interessi assignar-les; llavors. s'inclouen aquí. Un ús habitual per a l'interval d'exclusió sol ser les adreces dels propis servidors, que són estàtiques. **Adreces disponibles**. Són adreces IP que es poden assignar als clients i s'obtenen eliminant de l'àmbit l'interval d'exclusió.

### <u>3.11-FUNCIONAMENT DEL SERVEI DHCP.</u>

Se suposa que a la xarxa hi ha un servidor DHCP configurat que escolta les sol·licituds dels clients i que emmagatzema les taules amb les possibles adreces IP a assignar. Quan un client DHCP es connecta a la xarxa envia una sol·licitud, **en forma de missatge de broadcast o difusió** (és a dir, aquell generat en una màquina i dirigit a la resta de màquines), a través de la xarxa. Tots els possibles servidors DHCP que han rebut la sol·licitud responen al client proposant-li una IP. El client accepta una d'elles i l'hi comunica al servidor triat, el qual li contesta amb un missatge que inclou l'adreça MAC del client, l'adreça IP i màscara de subxarxa assignades, l'adreça IP del servidor i el període de validesa (concessió) de l'adreça IP. Aquesta informació roman associada al client mentre aquest no desactivi la seva interfície de xarxa (per exemple, s'apagui la màquina) o no finalitzi el termini del «contracte» (concessió}. El termini del «contracte» o «lloguer» és el temps en què un client DHCP manté com a propis les dades que li va assignar un servidor. Aquest lloguer es negocia com a part del protocol entre el client i el servidor. Una vegada vençut el termini

-- page 80 --

del contracte el servidor pot renovar la informació del client, fonamentalment la seva adreça IP, i assignar-li una altra nova o ampliar el termini, mantenint la mateixa informació.

Abans que sigui consumit el període de validesa el client envia una sol·licitud de renovació al servidor, que serà atesa o no. Si arriba a expirar completament el temps de validesa ha de demanar una nova adreça IP. El client sap que una resposta és per a ell per la MAC que porta incorporada el missatge del servidor que li contesta. La comunicació es fa a través de ports **UDP 67 en el servidor i 68 en el client**.

Utilitzant el servei DHCP s'aconsegueix que l'assignació d'adreces IP a la xarxa sigui dinàmica, automàtica o manual, al mateix temps que s'eviten les col·lisions d'adreces IP i s'optimitza el consum d'aquestes últimes.

Finalment, la intervenció de l'administrador és mínima, ja que una vegada feta la configuració inicial per al servei no es precisa de la seva intervenció excepte en determinades circumstàncies. Una d'elles pot ser la incorporació d'un nombre excessiu de nous equips a la xarxa que esgotin les adrecis IP disponibles, segons la configuració i el tipus d'assignació establerta.

En el cas que a la xarxa hi hagi **més d'un servidor DHCP**, tots ells escolten la petició i contesten. El primer missatge que rep el client és acceptat i la resta són rebutjats. Els diferents servidors DHCP d'una mateixa xarxa local no es comuniquen entre si per conèixer què adrecis IP ha d'assignar cadascun. És tasca de l'administrador que les configuracions de tots ells siguin independents i consistents. La Figura següent il·lustra el funcionament del protocol DHCP. A continuació es descriuen els principals missatges que s'intercanvien el servidor i el client com a part del protocol DHCP i para què s'utilitza cadascun d'ells:

-- page 81 --

- **DHCPDISCOVER:** missatge de difusió o broadcast del client per detectar (descobrir) els servidors DHCP actius.
- **DHCPOFFER:** missatge d'un servidor al client com a resposta a un DHCPDISCOVER que inclou una proposta de configuració (paràmetres).
- **DHCPREQUEST:** missatge del client a un servidor en el qual accepta la proposta d'aquest servidor, confirma les dades rebudes des del servidor i accepta el contracte amb una adreça IP determinada. **DHCPACK:** missatge del servidor DHCP cap al client enviant-li la confirmació dels paràmetres de la configuració assignada amb l'adreça IP.
- **DHCPNACK:** Missatge del servidor dhcp al client indicant que el contracte ha acabat o que l'adreça IP no és vàlida.
- **DHCPRELEASE:** missatge del client al servidor DHCP indicant que allibera l'adreça IP assignada i acaba amb el contracte establert.

-- page 82 --

El procés d'assignació d'una adreça IP a client és el següent:

- El client envia un missatge de difusió DHCPDISCOVER a la xarxa per detectar els servidors DHCP actius. Aquest missatge porta inclosa la MAC de la interfície de xarxa, que és la seva adreça maquinari.
- Els servidors actius responen al client enviant un missatge DHCPOFFER que inclou una proposta de configuració inclòs un valor IP disponible, juntament amb altres dades com la MAC de la interfície del client, adreça IP del servidor que llança el missatge i dades de la concessió. És possible que el client rebi més d'un missatge DHCPOFFER, en total (un per cada servidor disponible a la xarxa).
- El client envia un missatge de sol·licitud DHCPREQUEST que inclou quin és el servidor seleccionat. La resta de servidors DHCP (si n'hi ha) retiren la seva oferta d'IP al client.
- El servidor DHCP implicat rep el DHCPREQUEST del client. Llavors registra l'assignació i envia un missatge de reconeixement DHCPACK al client que inclou els paràmetres de la configuració assignada juntament amb l'adreça IP.
- El client rep el missatge DHCPACK, i executa l'ordre arp (Windows o GNU/Linux) amb la IP assignada per comprovar que no està duplicada. A partir d'aquest moment es pot dir que el client està configurat.
### <u>3.12-SERVEIS WEB I TRANSFERÈNCIA DE FITXERS 3.12.1-Introducció</u>

**HTTP és el Protocol de Transferència d'Hipertext** (HyperText Transfer Protocol), creat en el seu inici com un mitjà per **compartir les dades científiques a nivell internacional i de forma instantània**. És el mètode més comú d'intercanvi d'informació en la World Wide Web o WWW, mitjançant el qual es transfereixen pàgines des d'un ordinador servidor a un client. Aquest protocol està descrit en el RFC 1945 (1996), que ha estat ampliat i modificat per altres RFC com els nombres 2068, 2069, 2109, 2145, 2169, 2227, 2295, 2296, 2518 i 2585, així com el 2616 (1999), que és el més utilitzat. Aquest últim defineix la versió més utilitzada d'aquest protocol **HTTP, la versió 1.1**. Protocol de Transferència d'Hipertext (HyperText Transfer Protocoí), que va ser **creat en 1990 en el CERN** (Laboratori Europeu de Física de les Partícules), com un mitjà per compartir les dades científiques a nivell internacional, instantàniament i a baix cost.

No obstant això, és important indicar que encara segueixen apareixent més adaptacions que resolen les noves necessitats d'aquest protocol, com la versió segura d'HTTP denominada **HTTPS**, que pot utilitzar diversos mètodes de xifrat (sempre que sigui entès tant pel servidor com pel client).

El contingut de la **majoria de les pàgines web** estan escrites en llenguatge de marques d'hipertext o HyperText Markup Language (**HTML**). Segons l'exposat anteriorment, s'ha de recordar una explicació òbvia, que freqüentment s'oblida: **WWW no és igual que Internet**. Encara que la forma d'intercanvi d'informació, sobretot en quantitat, més utilitzada en Internet és mitjançant HTTP, i la xarxa més coneguda és la WWW, Internet és molt més, tant en quantitat de protocols suportats com en volum d'informació.

-- page 83 --

### <u>3.12.2-Historia</u>

|||En 1990 es va desenvolupar un sistema de relació documental basat en un format de text enriquit (ja que,||||
|---|---|---|---|---|---|
||format) o hipertext, en el Laboratori Europeu de Física de Partícules (CERN), i va rebre el nom de|mitjançant una sintaxi específica, alguns caràcters d'aquest text podien enllaçar amb altres textos de similar|||World|
|Wide Web o «teranyina mundial»|, també conegut com la web.|||||

El concepte **d'hipertext** no és alguna cosa nova que s'hagi introduït amb el naixement de la Web. Fa ja trenta anys que es va proposar per primera vegada la idea d'usar **documents electrònics** incloent zones actives que actuessin com a **enllaços** cap a altres documents amb informació més detallada. La novetat radicava a aplicar el concepte d'hipertext a la gran quantitat d'informació disponible en Internet.

La **Web** és actualment el servei més utilitzat en Internet. D'altra banda, la qual cosa inicialment s'havia concebut com un simple sistema de pàgines hipertext, s'ha convertit en un veritable **sistema de navegació** **per informació «multimèdia»**, en el qual les pàgines permeten accedir a imatges, so, vídeos, etcètera. Aprèn World Wide Web, també anomenada teranyina mundial o la **Web**. **És una agrupació de milers de** **pàgines electròniques basades en textos i en tot tipus d'informació multimèdia, connectades entre** **si, a través de d'enllaços, amb la finalitat de recuperar informació de forma senzilla, sense que sigui** **necessari conèixer prèviament la seva ubicació exacta.**

### <u>3.12.3-Model Client-Servidor</u>

La Web funciona seguint un model **client-servidor** en una xarxa TCP/IP, ja sigui local o interconnectada amb les altres xarxes a través d'Internet. És a dir, la petició de les pàgines en format HTML es realitza des d'un client a un servidor. Aquest servidor pot, o no, pertànyer a la mateixa xarxa que el client. En cas negatiu, el client ha de poder aconseguir aquest servidor mitjançant els dispositius i mecanismes necessaris que interconnectin la seva xarxa a la del servidor.

Des de la part del client, és el **programa navegador** amb el qual l'usuari interacciona, per sol·licitar a un servidor Web l'enviament de pàgines d'informació, el que realitza la petició, i, per tant, el client real (no tot l'ordinador, de forma genèrica). Per això es denomina client HTTP o navegador web. **Les pàgines que rep** **el client HTTP són documents de text pla, estructurat per etiquetes en llenguatge HTML**, i que el programa interpretarà per poder mostrar-ho a l'usuari amb el format adequat. **Si el que es rep no és un** **document de text**, sinó un objecte multimèdia (vídeo, so, etc.) no reconegut pel client HTTP, aquest haurà d'encarregar-se d'activar **una aplicació externa capaç de gestionar-ho**, o preguntar a l'usuari què desitja fer amb el fitxer (guardar-ho o executar-ho amb alguna aplicació).

Des del punt de vista del servidor la seva funció és, bàsicament, atendre les peticions de pàgines i altres documents procedents dels programes clients HTTP i enviar-les. És important matisar que el protocol HTTP és un protocol **sense estat**, és a dir**, no recorda cap succés de connexions anteriors a l'actual**.

|||L'esquema de funcionament del protocol HTTP és simple:||si el servidor troba el document HTML|
|---|---|---|---|---|
|||sol·licitat pel client, ho envia. Si no existeix aquest document, s'envia un codi d'error.||En tots dos|

-- page 84 --

casos, i per ser un protocol sense estat, **al final s'allibera la connexió**. Per resoldre aquestes situacions de «falta de memòria» del protocol, a més de recordar la informació de la sessió actual (la informació de la qual es perd, per exemple, en tancar el navegador), s'utilitzen les **galetes o cookies**. Es tracta de fitxers de text que s'intercanvien entre el client i el servidor, de manera que, la propera vegada que es demandi un intercanvi d'informació entre aquests mateixos punts, es tindrà en compte la informació d'aquests fitxers. La seva utilització va ser proposada i utilitzada per la companyia Netscape, i el seu ús s'ha oficialitzat amb el RFC 2109.

A més de les cookies, el **funcionament bàsic del protocol** (i, per tant, la configuració del servidor) **s'altera** **i complica de forma contínua**, amb requisits més sofisticats com són accés per contrasenya, caché de documents, suport de programes externs i, més recentment, el maneig de transaccions segures que no han de ser visibles per altres usuaris de la xarxa (per exemple, transaccions entre entitats bancàries i els seus clients).

Cal destacar, per la seva antiguitat i/o utilització, els següents servidors HTTP existents a la xarxa:

1. **NCSA HTTPd:** va ser un dels primers servidors i a més gratuït.. Tenia dues restriccions importants: no podia funcionar com a servidor de proxy (per a la realització de murs de seguretat que evitin intromissions a la seva xarxa privada) i no disposa a nivell internacional del sistema de transaccions segures (encara que sí pels EUA i Canadà). Aquestes són algunes de les raons per les quals el projecte va ser abandonat i el seu lloc oficial recomana utilitzar el servidor Apatche.
2. **Apache:** estava basat inicialment en el seu funcionament en NCSA. Actualment es troba en la versió 2, i la seva facilitat de configuració i les seves prestacions sobre diverses plataformes ho han convertit en líder en Internet. Es pot obtenir en htttp://www.apache.org/.
3. **Internet Information Server** (US): va ser desenvolupat per Microsoft per als seus sistemes Windows servidors (*NT/2000/2003/2008/2012/2016 Server, encara que també funciona sota Windows XP Pro). Encara que no tant com l'anterior, també és suport d'un gran nombre de servidors de la Web.
Com s'observa, es tracta d'un sistema client-servidor, en el qual la major part del treball recau en el client HTTP, i la seva capacitat per suportar noves demandes i funcionalitats. Això és a causa que, en general, els clients web no només assumeixen el paper de clients del protocol HTTP, sinó que normalment també actuen com a clients dels protocols FTP, SMTP/POP, etc.

Una de les tendències del mercat apunta a **una integració en un únic sistema client de tots els serveis** **que ofereix Internet**. Un bon exemple és la integració dels clients de correu electrònic en pàgines web, els denominats webmail.

-- page 85 --

### <u>3.12.4-Transferència de pàgina web</u>

La petició d'una pàgina web es realitza escrivint en el navegador web la seva adreça. Bàsicament, l'estructura d'aquesta adreça consisteix en una primera secció on s'indica el **protocol** (per exemple, http), **l'adreça IP o el nom de domini** (per exemple, www.debian.org), **el port on es realitza la petició** (per defecte, el port 80), **i el document** (per exemple, index.html), tots aquests camps van separats per caràcters específics. L'adreça resultant dels exemples seria:

**[http://www.debian.org:80/index.html**](http://www.debian.org:80/index.html**).

Normalment, tant el servidor com el client HTTP poden assumir valors per defecte, de manera que escrivint en l'adreça del navegador web «www.debian.org» s'obtindria el mateix resultat. El client HTTP assumeix per defecte el protocol (http), així com el port (80). A més, assumeix per defecte que ha de servir, si no s'indica cap, els fitxers catalogats en la seva configuració com a índexs (normalment, index.html, index.htm. Índex.php, etcètera).

En la següent figura es mostra un esquema del procés complet de transferència d'una pàgina web, des que l'usuari sol·licita una pàgina fins que el client HTTP la mostra en el format apropiat.

1. L'usuari especifica en el client HTTP l'adreça de la pàgina que desitja consultar.
2. El client HTTP descodifica la informació de la URL, segmentant les diferents parts (protocol d'accés, IP o nom de domini del servidor, port, etcètera).
3. El client estableix una connexió amb el servidor web i sol·licita la pàgina i/o l'objecte desitjats.
4. El servidor envia aquesta pàgina o objecte (o, en absència d'aquests, envia un codi d'error) i el client inicia la tasca d'interpretació dels codis HTML.
5. Es tanca la connexió. Com s'ha comentat anteriorment, sempre s'allibera la connexió, per la qual cosa aquesta només té la durada corresponent a la transmissió de la pàgina sol·licitada. Amb això s'aconsegueix una gran optimització de recursos del servidor.

-- page 86 --

Per a cada objecte que es transfereix per la xarxa es realitza una connexió independent. Per exemple, si el client HTTP sol·licita una pàgina que conté dues imatges integrades, es realitzen tres connexions: una per al document HTML i dos per als arxius d'imatges.

### <u>3.12.5-Característiques dels serveis web</u>

Es pot resumir que les característiques principals dels serveis HTTP **dient que són comunicacions client-servidor amb caràcters de 8 bits** (per poder intercanviar qualsevol tipus de document), **tres mètodes** **bàsics de petició** (proposats en la versió HTTP 1.0, encara que la versió 1.1 amplia aquest nombre), **comunicacions unitàries** (una comunicació client-servidor és sempre finalitzada en servir l'objecte o codi d'error), **sense estat**, així com que cada objecte d'una petició està definit al final d'una URL.

A continuació es detallen diferents aspectes d'una comunicació HTTP, començant per la descripció de la pròpia comunicació.

### <u>3.12.6-Comunicació http</u>

L'intercanvi d'informació entre el client i el servidor web es concreta mitjançant missatges, que segons l'especificació del protocol [RFC 2616] són les peticions que es realitzen entre client i servidor, així com les respostes en sentit invers.

El contingut d'aquests missatges són línies de text, cadascuna de les quals conté les ordres i paràmetres amb la sintaxi definida pel protocol HTTP.

### <u>3.12.7-Format del missatge</u>

|||Atès que es tracta d'un protocol sense estat, cada transacció HTTP és una comunicació diferent. Existeixen|||
|---|---|---|---|---|
|dos tipus de missatges|, els de petició una sintaxi determinada. El format d'un missatge genèric en HTTP és el següent:|o sol·licitud (Request) i els de|resposta|(Response), cadascun amb|

1. **Línia de començament:** tipus de missatge (ordre HTTP amb els seus paràmetres, Request, o resultat de la sol·licitud, Response).
2. **Línies d'encapçalat** (si són obligatòries) o zero (si són opcionals), acabades amb un CR-LF (és a dir, una retorn de carro «CR» i a continuació una línia «LF»).
3. **Separador**, que no és més que un altre CR-LF.
4. Finalment, el **contingut o cos** del missatge.

-- page 87 --

### <u>3.12.8-Mètodes de petició</u>

|||Una petició HTTP, en el seu format més bàsic, té la sintaxi «|mètode||,|espai en blanc, URI, espai en blanc i||
|---|---|---|---|---|---|---|---|
|versió||». El mètode li indica al servidor què ha de fer amb el Finalment, la versió indica el nombre de versió del protocol que el client entén.|URI|(||Uniform Resource Identifier|, RFC 2396).|

Per exemple, una petició normal utilitza el mètode **GET** per demandar del servidor el URL sol·licitat, i la seva sintaxi seria:

**GET /índex.html HTTP/1.0**.

La versió **1.0 d'HTTP** contempla **tres mètodes**, que són **GET** (utilitzat per obtenir qualsevol tipus d'informació del servidor, sent el mètode invocat quan es realitza un clic sobre un enllaç) **HEAD** (semblant a GET, però sense el cos del missatge), i **POST** (dedicat a l'enviament d'informació des del client).

||La versió posterior de|||l'HTTP, la 1.1,|||amplia aquestes possibilitats, implementant nous mètodes, sorgits de|
|---|---|---|---|---|---|---|---|
||comunicació, etcètera.||objecte de la URL del client al servidors,|les pròpies necessitats, sobretot de la WWW. Alguns d'aquests mètodes són DELETE amb el qual el client obté informació del servidor i poder negociar els valors dels paràmetres de la|||PUT, per enviar el recurs, per esborrar el recurs sol·licitat del servidor, OPTIONS,|

### <u>3.12.9-Mètodes de resposta</u>

La sintaxi d'una resposta HTTP és, en el seu format més bàsic, **una línia d'estat** i té una estructura fixa, on s'indica **versió, codi d'error i text explicatiu**. com per exemple:

#### HTTP/1.1 405 Method Not Allowed

o, si és satisfactòria, per exemple:

#### HTTP/1.1 200 OK

|Els possibles||codis d'estat s'identifiquen amb nombres de tres xifres|, i es classifiquen en cinc grups,|
|---|---|---|---|
|segons siguin i|nformatius (amb codis 1xx|), d'èxit de la sol·licitud|(codis 2xx), per redireccionar la|
|sol·licitud (codis 3xx|), per error generat pel client|(codis 4xx|), o bé per errors generats en el servidor|
|(codis 5xx|). Són respostes típiques els codis|200, per indicar OK de la petició, i el l'objecte sol·licitat no està disponible (per exemple, perquè no existeix, cas típic d'una URL mal introduïda per l'usuari). Tots els camps contemplats en els mètodes de resposta poden ser consultats en la secció adequada (Response Header Field) del document de la W3C corresponent al RFC 2616.|404, per indicar que|

-- page 88 --

### <u>Línies d'encapçalat</u>

||Els||encapçalats dels missatges|constitueixen un camp fonamental, ja que|||defineixen en gran part la|
|---|---|---|---|---|---|---|---|
||||o identificació d'usuaris.|informació que s'intercanvia entre clients i servidors permeten que s'enviï informació descriptiva en la pròpia transacció, permetent, per exemple,|||, donant-li així flexibilitat al protocol. Aquestes línies l'autenticació|

|La sintaxi|d'una línia simple d'encapçalat es compon del||nom d'encapçalat, seguit de dos punts, i el|||
|---|---|---|---|---|---|
|valor corresponent|. Els encapçalats poden classificar-se|en grups|, segons la seva funció:|||

1. **D'àmbit general**: manegen informació que pot ser utilitzada tant per clients com per servidors, ja que s'apliquen a una sessió completa de comunicació.
2. **De sol·licitud:** els utilitza el client per enviar informació addicional al servidor, en les seves peticions d'algun servei.
3. **De resposta:** utilitzats pel servidor per enviar informació afegida al client.
4. **D'entitat:** amb informació relacionada directament amb el recurs que se li va a proporcionar al client.
Tots els camps possibles, amb la pertinent explicació de cadascun, de les línies dels encapçalats HTTP poden ser consultats en la secció adequada (Header Field Definition) del document de la W3C corresponent al RFC 2616. No obstant això, com a última anotació, aquestes propostes estan en constant evolució, ja que existeixen nous documents per poder estandarditzar la forma i format de les noves extensions al protocol HTTP.

### <u>3.12.10-Tipus MIME</u>

|MIME|||(Multipart Internet Mail Extensió) van ser definits en els RFC 2045, 2046, 2047, 2048, 2049 i unes|||
|---|---|---|---|---|---|
||altres; com el seu nom indica, van anar en un primer moment utilitzats del correu electrònic||per estendre les característiques, però avui el seu ús s'ha estès, sent també denominats IMT (Internet Media Types).|||

Els tipus MIME es componen **d'un tipus i un subtipus**. Per exemple, un fitxer, que és un document de text i que ha estat escrit en HTML, tindrà com a tipus MIME «**text/html**». El registre dels tipus MIME els controla la IANA (Internet Asigned Numbers Authority), segons l'especificat en el RFC 2048, i en el seu lloc web podem obtenir la llista completa i actualitzada dels tipus registrats.

És important el **registre de tipus MIME**, ja que això assegura que **dos tipus de contingut diferent no** **acabin amb el mateix nom**. El prefix especial «-x» queda reservat per a tipus experimentals (desplegats sense que hagi acabat el procés de registre) o tipus d'ús intern d'organitzacions. Un exemple d'aquest tipus és el «image/x-fwf».

-- page 89 --

El protocol **HTTP usa tipus MIME en els seus encapçalats**, per exemple per a les següents funcions:

- **Informar al client el tipus de dades que està rebent del servidor**. Això es fa amb l'encapçalat **Content-Type**. Per exemple, un navegador típic pot manegar les dades de tres maneres diferents segons el tipus MIME indicat en Content-Type:
1. Visualitzar el document, per exemple amb tipus «text/html».
2. Cridar a una aplicació externa, per exemple, amb tipus «*application/pdf». - O preguntar-li a l'usuari què fer.
3. preguntar-li a l'usuari què fer davant un tipus que no s'entén, per exemple, «image/x-fwf».

|Permetre la negociació de contingut||||. El client, en la seva petició,||inclou els tipus MIME que||
|---|---|---|---|---|---|---|---|
|accepta|||«application/zip», ho indicarà amb l'encapçalat HTTP mitjançant l'expressió Allow: application/zip.|. Per exemple, si un navegador pot suportar documents comprimits de tipus||||

•

||||Encapsular un o més objectes dins del cos de missatge||||, mitjançant els tipus MIME multipart|
|---|---|---|---|---|---|---|---|
||||(definits en el RFC 2046). Potser l'exemple més conegut sigui el tipus « tipus «multipart/form-data» ha estat definit en el RFC 1867, i||||multipart/form-data ». El serveix per enviar les dades d'un|
|formulari|||(mitjançant el mètode POST).|||||

•

### <u>3.12.11-Esquema de funcionament</u>

Després de l'exposat, és possible presentar de nou, amb més detall, l'estructura d'un procés de comunicació típica. Les etapes serien:

1. Un programa client estableix la connexió amb un servidor web.
2. El client envia una petició indicant el mètode, la URI a la qual pretén accedir i la versió del protocol. A més, es poden enviar diversos encapçalats HTTP.
3. El servidor respon amb una línia d'estat, que inclou la versió de protocol, un codi d'èxit o error i el text explicatiu corresponent a aquest codi. A més, s'enviaran diversos encapçalats HTTP addicionals. Finalment, dins del cos del missatge apareixeran les dades sol·licitades.
4. El programa servidor tanca la connexió.
### <u>3.13-PROTOCOLS SEGURS I CLAUS</u>

A continuació s'exposa el **protocol d'encriptació SSL** (Secured Sockets layer), utilitzat en **transaccions** **segures via Web** (mitjançant autenticació) entre un client i en servidor. A més, habilita la possibilitat d'utilitzar **signatures digitals, algorismes de criptografia i algorismes de hash** o de resum de missatges (prenen com a entrada un missatge de longitud variable i produeixen un resum de longitud fixa).

-- page 90 --

Un cas pràctic on s'ha d'utilitzar aquest protocol és, per exemple, en una **transacció bancària** via Internet. De forma esquemàtica, la manera d'actuació d'aquest protocol es descriu en la següent.

El protocol **SSL és un sistema dissenyat i proposat per Netscape Communications Corporation**, i es troba en la pila **OSI en el nivell de sessió**. Per tant, els serveis proporcionats per SSL són **autenticació,** **integritat i confidencialitat**. Evidentment, després de la utilització d'aquest protocol l'entitat servidora pot catalogar al client de la comunicació com a «fiable». **La clau de sessió és la que s'utilitza per xifrar les** **dades** que vénen i van al servidor segur. Es genera **una diferent per a cada transacció**, per la qual cosa una fallada de seguretat d'una transacció no implica la fallada de les següents. La manera d'actuació del protocol és el següent:

1. **Sol·licitud del client:** el client sol·licita una URL amb suport SSL. A continuació, s'acorda la connexió SSL (aquest pas es coneix com **handshake** o encaixada). MD5 se sol usar com a algorisme de hash.
2. Establiment de la connexió SSL.
3. Verificació del servidor des del client i acord de l'algorisme de criptografia.
4. Resposta del servidor, amb enviament del seu identificador (que porta inclòs la clau pública, algorismes criptogràfics, etcètera).

-- page 91 --

#### L'aprovació del client es realitza quan aquest verifica la validesa de l'identificador digital del

**servidor**, **desxifrant-lo i utilitzant la seva clau pública**. També se solen autenticar dates, URL, etc. Una vegada verificada la identitat, **el client genera una clau aleatòria i l'encripta utilitzant la clau pública del** **servidor i l'algorisme concertat**. **A continuació l'envia al servidor**. En aquest moment tots dos coneixen les seves respectives claus, de manera que estan llestos per intercanviar informació de forma segura utilitzant la clau secreta acordada i els algorismes específics. **Per reutilitzar en una altra sessió el** **handshake, cada servidor assigna a cada sessió SSL un identificador de sessió únic, guardat en** **caché, que utilitzarà el client per a futures connexions.**

Cal assenyalar que, malgrat utilitzar claus de **128 bits, s'han aconseguit ruptures de la seguretat, la qual** **cosa indica que informació molt sensible (com a transaccions que impliquin grans quantitats de** **diners) no estan absolutament segures utilitzant protocol SSL**. Quan s'abandona una sessió SSL, normalment l'aplicació presenta un missatge, advertint que la comunicació no és segura i confirma que el client desitja efectivament finalitzar la sessió. El protocol SSL és sens dubte el més utilitzat avui dia en Internet, utilitzant-ho gairebé tots els servidors de compres. Així i tot, <u>manté els defectes abans</u> <u>esmentats: utilitzar únicament clau pública i no exigir verificació al client.</u>

### <u>3.13.1-El protocol HTTPS</u>

Un dels usos comuns de SSL és el d'establir una **comunicació Web segura entre un navegador web** **(client) i un servidor Web**. És aquí on s'usa HTTPS, que és bàsicament **HTTP sobre SSL**, amb un esquema d'invocació per mitjà d'URL. La utilització d'HTTPS no invalida l'opció d'utilitzar HTTP, ja que els navegadors, de forma estàndard, avisen del pas d'un a un altre protocol. Aquest avís és important, ja que indica a l'usuari el pas de zona segura a no segura.

<u>3.13.2-signatura electrònica</u> L'entrada de les noves tecnologies de la comunicació en les empreses, a nivell estatal, va motivar l'aprovació del Reial decret-Llei 14/1999, de 17 de setembre, sobre signatura electrònica. El seu objectiu, segons la Sectetaria d'Estat de Telecomunicacions, és «ordenar, amb caràcter general, l'ús de la signatura electrònica i la prestació dels serveis de certificació destinats a facilitar la confiança dels usuaris en la realització de transaccions en xarxes obertes». En l'avantprojecte de Llei de Signatura Electrònica es presenten les diferents utilitzacions i àmbits de la signatura digital, nivells de seguretat, clau pública, etcètera (para més informació pot visitar-se el lloc oficial: [http://www.setsi.mityc.es/legisla/internet.htm](http://www.setsi.mityc.es/legisla/internet.htm)).
#### La signatura electrònica permet identificar a la persona que realitza una transacció, és a dir,

**proporciona el servei d'autenticació i la fiabilitat que l'autor és qui diu ser**. Una aplicació directa d'aquestes tecnologies serà el futur Document Nacional d'Identitat, que podrà ser utilitzat per realitzar gestions oficials en àmbits telemàtics (de fet, ja existeixen algunes administracions públiques del País Basc que utilitzen aquest sistema d'identificació).

-- page 92 --

<u>3.13.3-xifrat</u> La millor forma de protegir la informació intercanviada per la Web és utilitzar la criptografia. **Les tècniques** **de xifrat impedeixen que els usuaris no autoritzats puguin accedir al contingut d'un document, i** **només l'usuari destinatari pot llegir-ho, ja que només ell és capaç de desxifrar-ho.** Existeixen fonamentalment dos tipus de xifrats:
1. **Xifrat simètric.** En aquest tipus de xifrat l'emissor i el receptor comparteixen la mateixa clau, tenint un algorisme comú per xifrar i desxifrar el missatge transmès. La clau única cal compartir-la i, per tant, ha de viatjar per la xarxa amb el risc que sigui llegida.
2. **Xifrat asimètric.** En aquest tipus de xifrat l'usuari utilitza dues claus, una privada que només ell coneix, i una pública que ha de ser coneguda pels usuaris que vulguin enviar-li un missatge xifrat. Quan s'envia un missatge xifrat, s'utilitza la clau pública de la usuària destinació per xifrar-ho. Només l'usuàri de destí, que coneix la clau privada corresponent, pot desxifrar el missatge. Hi ha, per tant, una clau (la privada) que no viatja per la xarxa.
Encara que, aparentment el xifrat asimètric és més segur que el simètric, encara presenta alguns problemes, com són:

1. La clau privada ha de mantenir-se en secret.
2. La clau pública ha de ser coneguda per totes aquells usuaris que vulguin enviar un missatge xifrat, i per a això cal fer-la pública, com el seu nom indica.
3. Qualsevol usuari pot manipular la clau pública d'un altre usuari, i per aquest motiu apareixen les entitats que certifiquen l'autenticitat de la clau publica d'un usuari.
**Aquestes tècniques de xifrat preserven la confidencialitat. Però existeixen en l'actualitat tècniques** **que, a més de garantir la confidencialitat, també asseguren la integritat i l'autenticació. Aquestes** **tècniques es basen en la utilització de la signatura digital.**

### <u>3.13.4-signatura digital i certificat digital</u>

Ja s'ha vist com la **confidencialitat del missatge queda garantida amb el xifrat del mateix**. En aquest apartat es veurà com l'autenticació i la integritat queden garantides amb la utilització de la signatura digital. És a dir, amb **la signatura digital s'assegura que l'usuari que signa el missatge és qui diu ser i la** **integritat del contingut del missatge**.

Després d'escriure el missatge, l'usuari remitent ho «**signa**» mitjançant la seva clau privada. Una vegada signat, si es realitza qualsevol modificació sobre el missatge la signatura ja no és vàlida. El destinatari del missatge, que ha de conèixer la clau pública del remitent, pot comprovar que el missatge és autèntic i no ha estat manipulat. Com es pot deduir, la tècnica de la signatura digital es compon **d'una clau privada i una** **clau pública o certificat digital**. És doncs, un sistema basat en la criptografia asimètrica o de clau pública.

-- page 93 --

La signatura digital, per tant, codifica el contingut del missatge, de tal manera que únicament pot ser descodificat per la clau pública que es correspon. **La millor o pitjor qualitat de les claus utilitzades** **determina el seu nivell de seguretat, i depèn dels algorismes utilitzats en la creació d'aquestes claus.**

El problema de les signatures digitals és el de sempre: la cura que té l'usuari en la protecció de les seves claus. De res serveix utilitzar algorismes sofisticats i mecanismes molt segurs si després l'usuari no és capaç de cuidar de les seves claus.

Per **obtenir el certificat digital s'ha d'acudir a una autoritat certificadora**, que durà a terme la identificació personal. A continuació genera les claus, pública i privada, i lliurament a l'usuari la targeta o disquet que conté aquesta clau privada, així com el programari necessari per al seu ús i que ha d'instal·lar l'usuari en la seva màquina. **A partir d'aquest moment ja es pot utilitzar la signatura digital per** **«signar» els documents que consideri l'usuari i als quals se li adjunta, en ser enviats per correu** **electrònic, el certificat digital obtingut a través de l'autoritat certificadora, i que garanteix la identitat** **de l'usuari remitent.** Aquesta targeta conté la clau privada i porta un xip amb informació relativa al titular d'aquesta targeta, la clau pública, el mecanisme d'utilització de les claus, la data d'emissió, el període de validesa, el nombre de sèrie, la identificació de l'autoritat certificadora, etc. Són targetes personals amb un codi secret que només coneix el titular i, es pot dir, que són com un DNI digital.

Es pot diferenciar entre signatura electrònica i signatura digital. La **signatura electrònica utilitza el sistema** **de criptografia simètrica generant una mateixa clau per a l'emissor i el receptor**. **La signatura digital** **utilitza el sistema de criptografia asimètric generant dues claus, pública i privada**. A nivell internacional, la legislació afavoreix la utilització de la signatura digital per ser més segura.

### <u>Funcionament</u>

La signatura digital associada a un missatge consisteix a extreure un resum (hash) del mateix. Aquest resum es xifra utilitzant la clau privada del remitent, després de la qual cosa s'afegeix al final del missatge. L'enviament del correu electrònic consta del missatge original més la signatura digital, i s'envien tots dos xifrats amb la clau pública del destinatari del correu. Per tant, **la signatura digital consisteix a encriptar el** **resum obtingut**.

**L'algorisme utilitzat per a l'obtenció del resum del missatge ha de garantir que qualsevol modificació** **del missatge original donarà lloc a un resum diferent. Els passos necessaris per a l'enviament de** **correu amb signatura digital són els següents:**

1. L'usuari remitent redacta el missatge que vol enviar.
2. Utilitza una funció hash, que genera un resum del missatge.
3. Ho encripta (resum) utilitzant la seva clau privada.
4. Afegeix la signatura digital al text del missatge.
5. Envia per correu la signatura digital i el missatge a la usuària destinació. A més, el missatge pot estar xifrat, però és un procés independent al de signatura.
6. L'usuari de destí utilitza la clau pública del remitent per comprovar la signatura digital i desencriptar el resum afegit al missatge.

-- page 94 --

7. Obté un resum del missatge utilitzant la mateixa funció hash.
8. Compara els dos resums. Si són iguals el destinatari sap que les dades no s'han modificat des que es van signar.
El procés descrit dóna garantia a l'usuari destinatari de la procedència del missatge, ja que el resum s'ha desxifrat amb la clau pública del remitent i, per tant, solament ell ha pogut xifrar-ho amb la seva clau privada. També dóna garantia, a l'usuari destinatari, que el missatge no ha sofert cap modificació, ja que els resums obtinguts en l'origen i en la destinació són iguals. I finalment, també es garanteix que el remitent no pugui negar que ell és l'autor del missatge, ja que solament ell coneix la seva clau secreta.

Els únics inconvenients **d'aquest sistema són, d'una banda, la lentitud dels algorismes de clau** **asimètrica i, d'altra banda, la necessitat d'acudir a les Autoritats de Certificació**. Els dos algorismes més coneguts i utilitzats per a la generació de signatures digitals són: MD5 i SHA1/SHA2.

### <u>Autoritats certificadores</u>

Com ja s'ha exposat a l'apartat anterior, la missió de les Autoritats Certificadores és garantir que l'usuari sigui realment la persona que diu ser. D'aquesta forma el destinatari d'un missatge sap amb seguretat qui l'hi ha enviat. Existeixen diversos tipus de certificats:

- **B1. És un certificat de correu temporal.** Normalment és vàlid durant un mes o un any. En aquest cas l'entitat estableix una correspondència entre el nom que proporciona l'usuari amb un compte de correu que sigui vàlida. Amb aquest certificat l'usuari pot signar i encriptar el correu, però no és vàlid des del punt de vista comercial, ja que no es comprova la identitat de l'usuari.
- **B2. És un certificat personal** en el qual s'ha fet una comprovació de la identitat de l'usuari mitjançant el DNI o NIF. Té un cost econòmic.
- **B3. És el certificat més complet**, ja que per a la seva obtenció l'usuari ha d'acreditar la seva identitat mitjançant el seu DNI o NIF, i ha d'acudir als llocs establerts per l'entitat perquè es pugui comprovar que realment és qui diu ser. A més, ha de pagar unes taxes.
Alguns exemples d'entitats de certificació són els següents:

- **Fàbrica Nacional de Moneda i Timbre** (www.certfnmt.es/certif/): la FNMT és l'autoritat pública de certificació espanyola (Projecte CERES). Els seus certificats són utilitzats per a la relació dels usuaris amb l'Administració pública. Per exemple, l'Agència Tributària ([http://www.aeat.es/](http://www.aeat.es/)) utilitza el certificat emès per la FNMT, ja que la declaració de la renda es pot presentar via Internet gràcies a aquest projecte.
- **FESTe** ([http://www.feste.es](http://www.feste.es)): el Patronat de FESTE (Fundació per a l'Estudi de la Seguretat de les Telecomunicacions) està format pel Consell General del Notariat, el Consell General de l'Advocacia i la Universitat de Saragossa. El seu objectiu és garantir les comunicacions de tipus electrònic, i per a això emeten tres tipus de certificats: notarials, certificats web i certificats per ser utilitzats per institucions privades.

-- page 95 --

- **IPSCA** ([http://www.ipsca.es](http://www.ipsca.es)): és una empresa espanyola que comercialitza l'emissió de certificats digitals, com són els certificats de Servidor Segur per al comerç electrònic. També emet certificats de prova de tres mesos de durada per signar correus.
- **VERISIGN** ([http://www.verisign.es](http://www.verisign.es)): divisió espanyola (creada en 2003) de l'empresa nord- americana VeriSign, pionera i capdavantera a nivell mundial que proporciona serveis de seguretat en Internet a empreses, tant grans com a mitjanes, i a usuaris particulars, entre elles l'emissió de certificats digitals.
### <u>3.14- SERVEI DE TRANSFERÈNCIA DE FITXERS</u>

El servei FTP (File Transfer Protocol), protocol de transferència d'arxius, constitueix un **procediment** **estàndard de transferència d'arxius d'un sistema a un altre**. Per utilitzar-ho necessitarem disposar d'un compte en la màquina que va a rebre o enviar els arxius (nombroses màquines en Internet permeten l'ús dels seus sistemes utilitzant un compte anònim i validant la contrasenya amb l'adreça de correu).

Aquest protocol està descrit en el **RFC 959** ([http://www.ietf.org/rfc/rfc0959.txt](http://www.ietf.org/rfc/rfc0959.txt)) i en ell s'estableixen els objectius d'aquest protocol, que bàsicament són els següents:

1. Promoure que es comparteixin arxius entre màquines remotes a través de la xarxa.
2. Com a conseqüència de l'anterior, fomentar l'accés a màquines remotes.
3. Independitzar les necessitats dels usuaris dels diferents sistemes d'arxius utilitzats en les diferents màquines.
4. Aconseguir una transferència de dades ràpida i fiable.
No obstant això, el servei FTP presenta una sèrie de deficiències importants quant a seguretat:

1. Utilitza el mecanisme «normal» d'autenticació d'usuaris a través de nom d'usuari (login) i contrasenya (password), amb el que el servidor no pot garantir que l'usuari és qui diu ser.
2. Transfereix les contrasenyes en text pla, per la qual cosa qualsevol eina del tipus sniffer, com Wiresharks, podria capturar-les.
3. No xifra la pròpia sessió FTP en si mateixa, per la qual cosa les transferències d'arxius també són en text pla. FTP és un servei basat en l'arquitectura client/servidor, i el seu funcionament és el següent: existeix un servidor FTP a la xarxa (ja sigui local o en Internet), que és el que proporciona el servei, utilitzant per a això dos ports:
4. El port 20 per a la transferència de dades.
5. El port 21 per a la transferència d'ordres (control).
El client es connecta al servidor fent ús d'un port local (origen) major que 1024, i prenent com a destinació el **port 21 del servidor**. Una vegada s'ha establert la connexió, ja es pot fer ús de les ordres específiques FTP de maneig d'arxius i directoris remots.

-- page 96 --

### <u>3.14.1-Característiques dels servidors ftp</u>

El disseny del servei FTP està en gran manera determinat pel fet que aparegués en un temps en el qual els grans sistemes utilitzaven Unix, i aquestes característiques de disseny es mantenen en l'actualitat. Les més importants són:

1. La connexió d'un usuari remot al servidor FTP pot fer-se com a inici d'una sessió d'un usuari que existeix en el sistema (si coneix el compte), o també com un usuari genèric que es diu «anònim» (en anglès, **anonymous**). Els usuaris locals es connecten al servidor FTP amb els seus propis comptes.
2. L'accés al sistema d'arxius del servidor **FTP està limitat**, depenent del tipus d'usuari que es connecta. En el cas concret dels usuaris anònims, només poden accedir a la part del sistema d'arxius que comença en el seu directori de connexió.
3. Una vegada s'ha establert la connexió amb el servidor FTP, l'usuari té disponible el conjunt d'ordres ftp que permeten a l'usuari realitzar accions bàsiques **de descàrrega (get) o pujada (put)** d'arxius, juntament amb altres ordres que es detallen en la Taula 13.1 (vegeu més endavant).
Finalment, cal assenyalar que la <u>transmissió de dades en el servei FTP és en text pla, amb tots els</u> <u>problemes de confidencialitat que això suposa</u>. En l'actualitat existeixen versions del servei FTP que proporcionen connexions xifrades com el protocol segur FTP (SFTP). Des del punt de vista de FTP els arxius s'agrupen en dos tipus:

1. **Arxius ASCII:** són arxius de text pla. (ASCII significa American Standard Code for Internation Interchange, codi estàndard nord-americà per a intercanvi d'informació).
2. **Arxius binaris:** tot el que no són arxius de text, com a arxius amb extensions .exe, .bin, imatges, arxius d'àudio i vídeo, etcètera. En conseqüència, segons el tipus d'arxiu a transmetre els formats de transferència FTP seran ASCII o binaris.
En instal·lar un servidor FTP, el propi paquet porta inclòs un **client FTP** que funciona en manera consola. És una manera de treball senzill però molt potent, ja que permet executar directament una sèrie d'ordres FTP. Si es prefereix treballar en entorn gràfic, avui dia existeix, tal com s'ha comentat, gran quantitat de programes relatius a clients FTP tots ells amb una interfície gràfica molt amigable i intuïtiva. En concret, les opcions gràfiques seleccionades per a aquesta unitat són els clients FTP gFTP per a entorns GNU/Linux i Filezilla per a entorns Windows.

-- page 97 --

## <u>4-Seguretat a les xarxes: Tallafocs</u>

|Avui dia, un dels components més importants que ens trobem quant a la seguretat en xarxes informàtiques||
|---|---|
|son els sistemes tallafoc. El seu ús s'ha estes a tot tipus de xarxes i fins i tot als ordinadors personals. Un||
|tallafoc proporciona un mecanisme molt important de control d’accés a la xarxa, mitjançant el filtrat- ge de||
|paquets. L'objectiu principal d'un tallafoc es|servir de barrera entre un entorn protegit i un entorn hostil.|
|L'entorn protegit sol ser una xarxa interna d'una organització (generalment privada) o un conjunt d'equips||
|informàtics, i l'entorn hostil solen ser xarxes publiques, com Internet.||

Cheswick, Bellovin i Rubin, en el seu influent llibre *Firewalls and Internet Security. Repelling the Wily* *Hacker,* fan una llista de diverses màximes sobre la seguretat informàtica, les quals reproduïm a continuació: "La seguretat absoluta no existeix". "La seguretat es sempre una qüestió econòmica". "Mantingueu totes les vostres defenses al mateix nivell". "Un atacant no travessa la seguretat, la rodeja". "Poseu les vostres defenses en capes". "No es bona idea confiar en la «seguretat per foscor»". "Heu de conservar la simplicitat". "No doneu a cap persona o programa mes privilegis que els estrictament necessaris". "La programació es difícil". "La seguretat hauria de ser una part integral dels dissenys originals". "Si no executeu un programa, no importa si te errors de seguretat". "Un programa o protocol es insegur fins que no es demostri el contrari". "Una cadena es tan forta com el seu enllac mes feble". "La seguretat comporta un compromís amb la comoditat". "No subestimeu el valor dels vostres recursos".

Creiem que aquestes són una bona introducció a la seguretat informàtica i, mes concretament, al tema que tractem en aquest mòdul. Moltes d'aquestes frases es consideren principis fonamentals de la seguretat informàtica, en general, i del disseny i configuració de sistemes tallafoc en particular.

||En aquest apartat presentem una introducció als sistemes tallafoc. La nostra intenció es oferir un material|
|---|---|
||inicial que us serveixi per iniciar-vos en el tema i que us permeti endinsar-vos pel vostre compte en el complex món dels tallafocs. Aquest mòdul assumeix que teniu coneixements basics del funcionament de les xarxes d'ordinadors i certes nocions de seguretat en les xarxes. Mes precisament, i encara que sense necessitat de coneixements exhaustius, sí que considerem que esteu familiaritzats amb la família de|
|protocols TCP/IP.||

En aquest apartat repassem que es un sistema tallafoc. Veurem quins tipus n'hi ha i revisarem les arquitectures mes utilitzades avui dia. Dediquem també un apartat introductori al filtratge de paquets, amb exemples de configuracions típiques. Finalment repassem alguns aspectes relacionats amb els tallafocs que us poden ser d'interès.

-- page 98 --

### <u>4.1-SISTEMES TALLAFOCS</u>

Els sistemes tallafoc (Firewall) són **components de maquinari o programari que controlen el transit** **d'entrada i sortida d'una xarxa**. D'aquesta manera, proporcionen un mecanisme de control d’accés sobre la capa de xarxa, que permet, per exemple, separar la nostra xarxa (on els equips que hi intervenen son de confiança) dels equips situats en xarxes de l'exterior (potencialment hostils).

Un tallafoc **es un sistema de xarxa encarregat de separar xarxes informàtiques**, en controlar el que transcorre entre aquestes. Aquest control consisteix, en ultima instancia, a permetre o denegar el pas de la comunicació d'una xarxa a una altra mitjançant el control dels protocols de xarxa.

Una **política de seguretat** es el conjunt de regles i pràctiques que defineixen i regulen els serveis de seguretat d'una organització o sistema amb el propòsit de protegir els seus recursos crítics i sensibles. En altres paraules, és la **declaració del que esta permès fer i el que no ho esta**.

Un **tallafoc serveix de barrera en una xarxa**, pot bloquejar el trànsit d'entrada o sortida, prevenir accessos no autoritzats i, en general, permet implementar la política de seguretat del sistema. En aquest context, el concepte de política de seguretat es important.

La política de seguretat es la base de la seguretat d'un sistema. S'hi detallen els serveis de seguretat del sistema, es determina que es pot fer o no amb els recursos del sistema, i qui ho pot fer, i generalment s'especifica com s'implementen aquests serveis. La implementació concreta d'una política de seguretat es porta a terme mitjançant mecanismes de seguretat. La política no ha de ser per forca una declaració formal; de vegades es tracta de simples directrius sobre la seguretat del sistema en llenguatge informal.

Una política de seguretat es el conjunt de regles i practiques que defineixen i regulen els serveis de seguretat d'una organització o sistema amb el propòsit de protegir els seus recursos crítics i sensibles. En altres paraules, és la declaració del que esta permès fer i el que no ho esta.

En aquest sentit, **un tallafoc es un mecanisme de seguretat que permet implementar les regles de la** **política de seguretat relatives al control d’accés en el nivell de xarxa**.

A l'hora d'instal·lar i configurar un sistema tallafoc en una xarxa, hem de tenir present el següent:

1. Tot el trànsit que surt o entra a la xarxa ha de passar pel tallafoc. Això es pot aconseguir bloquejant físicament tot accés a l'interior de la xarxa a traves del sistema.
2. Nomes el transit autoritzat, definit en les polítiques de seguretat locals del sistema, podrà traspassar el bloqueig.
3. El tallafoc mateix ha d'estar protegit contra possibles atacs o intrusions.

-- page 99 --

|Els tallafocs, com els coneixem en l'actualitat,|van aparèixer a final dels vuitanta, desenvolupats per les|
|---|---|
||empreses DEC i AT&T, i el 1991 va aparèixer el primer tallafoc comercial, el DEC SEAL. Actualment els tallafocs son un element molt important no solament en dispositius de xarxa, sinó fins i tot en ordinadors personals. Hi ha diferents tecnologies per a implementar tallafocs i, sobretot, hi ha moltes arquitectures o maneres de configurar tallafocs en una xarxa. En aquest mòdul en veurem algunes de les mes destacades. Es important assenyalar que ens centrarem en l’ús de tallafocs en xarxes TCP/IP, tot i que l’ús de tallafocs|
|no es exclusiu d'aquests protocols concrets.||

Així mateix, és important tenir sempre present que es vol obtenir amb un sistema tallafoc. L’ús mes comú és el dirigit a controlar el transit d'entrada i sortida d'una xarxa a una altra. Generalment, es tracta de protegir la xarxa interna d'una organització davant d'un xarxa hostil, com Internet. A la xarxa interna podem trobar des d'equips d'ordinadors personals, impressores, dispositius mòbils (telèfons intel·ligents, etc.) o servidors. La presencia de servidors, si ofereixen serveis a la xarxa externa, pot requerir un tracte especial en els sistemes tallafoc. Ens referim, per exemple, a servidors web, de correu electrònic o de compartició de fitxers que l’organització vol oferir a Internet. En general, aquests servidors no es tracten com els ordinadors de caràcter personal a l'hora de dissenyar-ne la protecció.

Un tipus d'equip important que es te en compte en el disseny de sistemes tallafoc son els anomenats equips **bastió**.

L'equip **bastió esta contínuament exposat a atacs**, per la qual cosa es necessari que estigui **molt** **protegit**. Sol proporcionar serveis que, per exemple, l’organització vol fer disponibles a l'exterior (web, correu electrònic, DNS, etc.), o proporciona serveis de xarxa crítics (encaminament, tallafoc, etc.).

|Com veurem en els apartats següents, tot i que els tallafocs proporcionen moltes mesures de seguretat, cal||
|---|---|
|tenir en compte que no son una solució definitiva ni única al problema de la seguretat en xarxes. Hi ha||
|moltes amenaces que no es poden cobrir amb sistemes tallafoc. En aquest sentit,|un aspecte molt im-|
|portant, com anirem veient, es que resulta difícil protegir contra un atacant intern amb un tallafoc|. El|
|mateix tallafoc, com tot sistema informàtic, pot presentar|vulnerabilitats de dia-zero, o ser vulnerable a|
|programes maliciosos i virus del sistema operatiu en que s'executa. A mes, els sistemes tallafoc poden tenir||
|certa mala premsa entre els usuaris de la xarxa, ja que moltes vegades aquests els veuen com a||
|contrapartida a la seva comoditat o facilitat d'us dels serveis de la xarxa.||

### <u>4.2-TIPUS DE TALLAFOCS</u>

Tres de les tecnologies més usades a l'hora de construir sistemes tallafoc son les següents:

1. Encaminadors amb filtratge de paquets,
2. Passarel·les en el nivell de circuit
3. Passarel·les en el nivell d'aplicació.

-- page 100 --

||De vegades, aquests tipus de tallafoc reben el nom de tallafoc de primera, tallafoc de segona i tallafoc|
|---|---|
|de tercera generació|, respectivament, a causa de l'ordre en que han aparegut al llarg de la història. De manera molt genèrica, podem dir que la seva diferencia rau en el nivell en que realitzen el filtratge, es a dir, a la capa de xarxa sobre la qual actuen. Així mateix, avui dia hi ha sistemes tallafoc que poden combinar el filtratge de paquets en capes diverses. Aquest tipus de filtratge multicapa s'anomena stateful multi layer|
|inspection.||

### <u>4.2.1-ENCAMINADORS AMB FILTRATGE DE PAQUETS</u>

Un encaminador amb filtratge de paquets (figura 1) es un dispositiu que encamina el transit TCP/IP (encaminador o *router* de TCP/IP) segons unes regles de filtratge que decideixen quins paquets s'encaminen a traves d'aquest i quins es descarten.

Les regles de filtratge s'encarreguen de determinar si a un paquet li esta permès passar de la part interna de la xarxa a la part externa i viceversa.

Aquestes regles de filtratge utilitzen informació que esta present en els paquets de xarxa que travessen el tallafoc. **Poden acceptar o denegar paquets fixant-se en les capçaleres dels protocols** (per exemple, IP, UDP, TCP, etc.), com ara:

1. Adreces d'origen i de destinació,
2. Tipus de protocol i indicadors *(flags)* especials,
3. Ports d'origen i de destinació o tipus de missatge (segons el protocol),
4. Contingut dels paquets, i
5. Mida del paquet.
Cada paquet que arribi al dispositiu s'ha de comparar amb les regles de filtratge, començant pel principi de la llista de regles i fins que es trobi la primera coincidència. Si hi ha alguna coincidència, s'activa l’acció indicada per la regla.

Per contra, si no hi ha cap coincidència, es consulta la “**política per defecte**" per a saber quina acció cal prendre (deixar passar el paquet, descartar-lo, redireccionar-lo, etc.). Si es tracta, per exemple, d'una

-- page 101 --

política de denegació per defecte, en el cas que no hi hagi cap coincidència amb el paquet, aquest es descarta.

Una **política de denegació per defecte** sol ser mes costosa de mantenir, ja que serà necessari que l'administrador indiqui explícitament tots els serveis que han de romandre oberts (els altres, per defecte, es denegaran tots).

En canvi, una **política d’acceptació per defecte** es mes senzilla d'administrar, però incrementa el risc de rebre atacs contra la xarxa, ja que requereix que l'administrador indiqui explícitament els paquets que cal descartar (la resta, per defecte, s'acceptaran en la seva totalitat).

En la majoria d'ocasions s'opta per una política de denegació per defecte com a mesura de seguretat. Aquesta estratègia de vegades s'anomena principi de seguretat en fallades o fail-safe

### <u>4.2.2-PASSAREL·LES EN EL NIVELL DE CIRCUIT</u>

Les passarel•les en el nivell de circuit no encaminen paquets en el nivell d'enllaç de xarxa, sinó que actuen com a retransmissors (o relays) a **nivell de transport**. Aquests dispositius poden retenir paquets de xarxa fins a obtenir informació suficient sobre l'estat de la comunicació i decideixen si permeten la connexió o l'enviament de dades, o no ho permeten. Per això es diu que realitzen un filtratge amb estat o **stateful** **packet inspection**

Un sistema tallafoc compleix el principi de seguretat en fallades si rebutja un esdeveniment no previst, com per exemple un paquet relatiu a un nou servei.

Aquests dispositius poden retenir paquets de xarxa fins a obtenir informació suficient sobre l'estat de la comunicació i decideixen si permeten la connexió o l'enviament de dades, o no ho permeten. Per això es diu que realitzen un filtratge amb estat o *stateful packet inspection*

Una **passarel•la en el nivell de circuit és un dispositiu que fa de passarel•la en el nivell de capa de** **transport entre dos extrems**. Estableix una connexió amb cadascun d'aquests i retransmet les dades entre les dues connexions.

Una passarel•la en el nivell de circuit actua en la capa de transport de TCP/IP, o capa 4 del model OSI**. No** **s'inspecciona el contingut dels paquets en el nivell d’aplicació**, el que fa que siguin sistemes més eficients que les passarel•les en el nivell d’aplicació, encara que no tant com els encaminadors amb filtratge de paquets.

-- page 102 --

### <u>4.2.3-PASSAREL·LES EN EL NIVELL D’APLICACIÓ</u>

Una **passarel•la en el nivell d’aplicació, coneguda també com a servidor intermediari (proxy)**, actua com a retransmissor (relay) en el nivell d’aplicació. Els usuaris de la xarxa contacten amb el servidor intermediari, el qual, al seu torn, ofereix un servei intermediari (proxy) associat a una o mes aplicacions determinades.

El **servei intermediari s'encarrega de realitzar les connexions sol•licitades amb l'exterior i, quan rep** **una resposta, s'encarrega de retransmetre- la a l'equip que havia iniciat la connexió**. Així, el servei intermediari executat a la passarel•la aplica les normes per decidir si s'accepta o es rebutja una petició de connexió.

De la mateixa manera que les passarel•les en el nivell de circuit, separa completament l'interior de l'exterior de la xarxa. Però, a diferencia de les primeres, **ho fa en el nivell de la capa d’aplicació** i ofereix únicament un conjunt de serveis en el nivell d’aplicació. Això permet **l’autenticació dels usuaris** que realitzen peticions de connexió i l’anàlisi de connexions en el nivell d’aplicació.

Les passarel•les ofereixen **més seguretat respecte als filtres de paquets**, i per tant presenten un interval de possibilitats molt alt. Per contra, la penalització introduïda per aquests dispositius es molt mes gran. Les passarel•les a nivell d’aplicació han de realitzar una inspecció de paquets detallada, que en anglès se sol anomenar **deep packet inspection**. En cas que hi hagi una gran carrega de transit a la xarxa, el **rendiment** **es pot arribar a reduir dràsticament**. Una manera de millorar-ne el rendiment es l’ús de sistemes **proxy** **cache, que mantenen una còpia local de dades rebudes**.

A la practica, les passarel•les i els dispositius de xarxa amb filtratge de paquets són complementaris. Aquests dos sistemes es poden combinar, i així proporcionen mes seguretat i flexibilitat que si nomes se n'utilitza un, com es mostra en la figura 3.

-- page 103 --

L’ús de les passarel•les proporciona diversos **beneficis**. D'entrada, una passarel•la podria **permetre l’accés** **nomes als serveis per als quals hi ha un servidor intermediari habilitat**. Així, si una passarel•la conte serveis intermediaris únicament per als serveis HTTP i DNS, llavors nomes HTTP i DNS estaran permesos a la xarxa interna. La resta dels serveis es rebutjaria completament.

Un altre benefici de l'ús de passarel•les en el nivell d'aplicació és que el protocol **d'aplicació també es pot** **filtrar, de manera que es prohibeix l'ús de diferents subserveis dins d'un mateix servei permès**. Per exemple, amb una passarel•la que filtres connexions FTP, seria possible prohibir físicament l'ús de la comanda PUT d'FTP, i habilitar la resta d'ordres. Aquesta funció no es possible si únicament s'usen filtres de paquets.

Tot i obtenir mes control global sobre els serveis vigilats, les passarel•les també presenten alguns problemes. Un dels **primers inconvenients que cal destacar es la necessitat d'haver de configurar un** **servidor intermediari per a cada servei de la xarxa que s'ha de vigilar** (HTTP, DNS, SSH, FTP, etc.). A mes, en el cas de protocols client-servidor, com per exemple l'FTP, poden arribar a ser necessaris alguns passos addicionals per a connectar el punt final de la comunicació.

### <u>4.3-ARQUITECTURES DE TALLAFOCS</u>

Un aspecte molt important a l'hora de dissenyar un sistema tallafoc per a protegir una xarxa es decidir l’estratègia o **arquitectura del sistema**. És necessari decidir, a mes del tipus de tallafoc que s'utilitza, on se situa aquest en la xarxa i com hi proporciona la seguretat perimetral.

En aquest aspecte hi ha nombroses arquitectures i tipus de xarxa, a mes de moltes estratègies. En general, com i on s'instal•la un tallafoc depèn molt del tipus de xarxa que volem protegir i del tipus de protecció que hi volem aportar. Actualment no hi ha cap classificació consensuada, però sí que hi ha algunes estratègies comunes que revisarem a continuació.

Per a facilitar-ne l’explicació, dividirem les arquitectures en dos tipus:

1. Arquitectures d'un sol punt, que també es coneixen amb el terme angles single-box, i
2. Arquitectures de xarxa perimetral o subxarxa filtrada (screened subnet).
En general, l'objectiu d'implantar un sistema tallafoc es protegir una xarxa interna de l'exterior, que normalment es Internet. No obstant això, en altres casos es poden emprar tallafocs per a separar les parts d'una mateixa xarxa interna, com ara les estacions de treball d'un laboratori de proves.

-- page 104 --

### <u>4.3.1-ARQUITECTURES D’UN SOL PUNT</u>

Aquest tipus d'arquitectures és el més senzill, ja que consisteix a separar la xarxa que es vol protegir de l'exterior amb un sol dispositiu tallafoc (figura 4). Depenent de quin dispositiu faci de tallafoc, podem obtenir diferents solucions.

En general, aquestes arquitectures presenten **un sol punt de configuració**, cosa que les fa més senzilles d'implantar i administrar, tot i que alhora aquest punt es converteix en un punt crític del sistema. Si un atacant aconsegueix comprometre qualsevol dels servidors que hi ha darrere d'aquest punt únic, les altres màquines podran ser atacades sense cap restricció des de l'equip que ha estat posat en situació critica.

#### 4.3.1.1-Encaminador amb filtratge de paquets

Aquesta situació és probablement la més senzilla, amb un encaminador amb filtratge de paquets o ***screening router*** que separa la xarxa interna de l'exterior. És a dir, es fa un filtratge de paquets de xarxa en un sol punt. Generalment és una solució de baix cost i la seva implantació es senzilla.

Pot ser adequada en situacions en què es requereix eficiència i es considera que els equips de la xarxa ja disposen d'un grau de protecció considerable. És a dir, quan no es requereix un filtratge gaire sofisticat.

#### 4.3.1.2-Encaminador amb filtratge de paquets dual-homed

En aquest cas, el punt que separa la xarxa interna de l'externa es un equip *dual-homed.* Un equip *dual-homed* es un equip amb almenys dues interfícies de xarxa, cadascuna associada a una xarxa, que pot actuar com encaminador entre les xarxes. Els sistemes tallafoc *dual-homed* utilitzen aquest tipus d'equips, encara que no ho fan com a simples encaminadors.

Amb aquesta arquitectura, els equips de la xarxa interna i de la xarxa externa es poden comunicar amb l'equip *dual-homed,* però no entre ells. Els equips de la xarxa interna i externa no es poden comunicar directament, sinó que un servidor intermediari s'encarrega de realitzar les connexions en nom d'aquestes dues parts.

-- page 105 --

Els tallafocs *dual-homed* proporcionen un grau de control alt sobre el transit que entra i surt de la xarxa, ja que els paquets externs no entren a la xarxa interna. L'equip *dual-homed* fa de passarel·la intermediària. Un dels **inconvenients principals d'aquesta arquitectura es que els equips *dual-homed* no son gaire** **eficients, sobretot si el transit es alt**.

### <u>4.3.2-ARQUITECTURES AMB XARXES PERIMETRALS</u>

Per a afegir un nivell addicional de seguretat a les arquitectures d'un sol punt tenim les arquitectures conegudes com a *xarxa filtrada* o *xarxa perimetral (screened subnet).* En aquest cas**, la idea es afegir una** **subxarxa entre la xarxa interna i l'externa perquè actuï de barrera davant possibles atacs i** **intrusions**. Aquesta xarxa perimetral se sol anomenar zona desmilitaritzada o *demilitarized zone* (DMZ).

Aquesta **xarxa perimetral o DMZ** generalment alberga equips bastió, la qual cosa proporciona un nivell de seguretat addicional, i una separació de la xarxa interna. Aquests equips solen tenir servidors públics que han de ser accessibles des de l'exterior. En cas que un atacant aconsegueixi eludir la seguretat del primer tallafoc (o tallafoc exterior) i introduir-se en un servidor de la DMZ, no podrà atacar immediatament els equips situats en la xarxa interna, ja que estan protegits pel segon tallafoc (o tallafoc interior).

En la figura 6 veiem amb mes detall una arquitectura de xarxa perimetral construïda amb encaminadors amb filtratge de paquets. La xarxa perimetral de la figura conte un equip bastió, encara que n'hi podria haver mes d'un. A mes de proporcionar serveis a l'exterior, aquests també es poden destinar a tasques de filtratge en el nivell d’aplicació o circuit.

-- page 106 --

La funció de cadascun dels dos encaminadors es diferent:

1. **Encaminador interior** (o *ehoke router).* Protegeix la xarxa interna d'Internet i de la xarxa perimetral. Realitza la major part del filtratge de sortida i d'entrada a la xarxa interna, respecte a l'exterior. Així mateix, controla el transit entre la xarxa interna i l'equip bastió. Generalment, el transit entre la xarxa interna i l'equip bastió es extremadament limitat per a evitar que el compromís d'un bastió comporti la possibilitat d'atacar la xarxa interna.
2. **Encaminador exterior** (o *aeeess router).* Protegeix la xarxa interna i la perimetral de l'exterior. Son menys restrictius que els interiors, i les seves regles de filtratge estan especialment pensades per a protegir l'equip bastió de l'exterior. De vegades, l'encaminador exterior pot estar controlat per una organització externa (per exemple, el proveïdor de serveis d'Internet).
Un ús típic d'aquest esquema és el destinat a c**ontrolar l'accés administratiu als serveis allotjats en** **equips bastió de la DMZ**. Per a això se separa el transit administratiu (originat a la xarxa interna) del transit extern, com es mostra en la figura 10.

-- page 107 --

### <u>4.4-MÉS ENLLÀ DEL FILTRATGE DE PAQUETS</u>

Avui dia els sistemes tallafoc realitzen força tasques que van més lluny del mer filtratge de paquets. Exemple d'això son la creació de xarxes privades virtuals o de NAT. També incorporen tècniques addicionals de seguretat, com ara *port knocking.* En aquest apartat repassem ràpidament aquests conceptes.

### <u>4.4.1-ARQUITECTURES AMB XARXES PERIMETRALS</u>

En molts casos en que s'opta per l'ús de sistemes tallafoc molt restrictius ens trobem amb la necessitat d'establir connexions segures entre punts concrets d'Internet que puguin saltar-se les regles del tallafoc.

Aquí entra en joc el concepte de túnel. Un túnel pot permetre saltar-se la regles d'un tallafoc, la qual cosa pot tenir aplicacions avantatjoses en alguns casos. En l'origen, un protocol s'encapsula en un altre que pot travessar qualsevol xarxa. En la destinació, el protocol original es pot desencapsular (figura 15)

Malgrat els seus possibles usos maliciosos, els túnels poden tenir aplicacions positives. És poden utilitzar per a unir dues xarxes separades per una xarxa hostil, com Internet. Cada xarxa esta fortament protegida amb un sistema tallafoc i el túnel permet unir-les com si hi hagués un enllaç físic entre elles. En aquest cas, es convenient que el transit del túnel estigui xifrat. Aquest tipus de túnels sol rebre el nom de **xarxa privada** **virtual.**

#### Una xarxa privada virtual (VPN, Virtual Private Network) és una xarxa privada que interconnecta

#### punts o xarxes remotes a través de xarxes publiques com Internet

Una VPN utilitza túnels xifrats i mecanismes d’autenticació per a garantir la seguretat de la xarxa virtual. Els usuaris de la VPN tenen la sensació d'estar en una xarxa privada quan, en realitat, estan separats per una xarxa publica. Hi ha molts tipus de VPN, els quals poden utilitzar molts tipus de protocols per a establir el túnel a diferents nivells de xarxa. És comú l'ús de protocols genèrics com IPSec o SSL/TLS per sí sols o en combinació amb protocols mes específics, com ara Layer 2 Tunneling Protocol (L2TP), que encapsula IP sobre protocols que suporten lliurament punt-a-punt, com IP, ATM o Frame Relay.

-- page 108 --

A més del tipus de túnel utilitzat, una VPN pot proporcionar diversos serveis. Generalment, una VPN es pot configurar, per exemple, per a permetre que els empleats de l'empresa accedeixin a la xarxa corporativa des de casa, per mitja d'Internet. L'usuari s'autentica i s'estableix un túnel xifrat (després d'establir o negociar els paràmetres necessaris) entre el client que te l'usuari i la xarxa interna de l'empresa (figura 16).

### <u>4.4.2-PORT KNOCKING</u>

Port knocking es una tècnica que va aparèixer l'any 2003 com un mecanisme d’autenticació davant d'un tallafoc.

La idea consisteix a **oferir un servei protegit per un tallafoc que no permet el pas de cap paquet**, es a dir, que te tots els ports tancats. El client realitza una sèrie d'intents de connexió a una seqüencia de ports concreta. Si aquesta seqüencia es la correcta, el sistema tallafoc obrirà el port que permetrà al client accedir al servei protegit. Un intent de connexió pot ser, per exemple, l'enviament d'un segment de sincronització de TCP (SYN) amb el propòsit d'iniciar la connexió. La seqüència de ports és la clau (compartida pel client i per al servidor) que permetrà que el client s’autentiqui.

Per a detectar la seqüència de ports, els sistemes de port knocking poden monitoritzar els fitxers de registre del sistema tallafoc o, simplement, capturar paquets abans que arribin al tallafoc. Actualment també hi ha sistemes tallafoc, com ara Netfilter/iptables, que incorporen suport per a port knocking.

La versió bàsica de port knocking, i la mes comuna, estableix una seqüencia de ports compartida entre el servidor i el client com a clau. Tanmateix, actualment hi ha modalitats mes sofisticades. Hi ha una variant de port knocking, coneguda com single packet authorization (SPA), que permet fer l’autenticació amb un sol paquet. La idea es enviar un paquet que contingui com a dades la informació d’autenticació xifrada. Aquesta variació aconsegueix enviar la informació en un sol paquet.

-- page 109 --

L'ús d'aquestes tècniques **afegeix un grau de seguretat defensiva al sistema que ja estava protegit pel** **sistema tallafoc**. El fet que el tallafoc estigui tancat totalment per defecte pot evitar, per exemple, molts problemes derivats de vulnerabilitats de dia-zero. En el camp de la seguretat informàtica s'utilitza el principi de defense in depth (defensa en profunditat), el qual ve a dir que la superposició de múltiples mecanismes defensius millora la seguretat d'un sistema.

-- page 110 --
