# De los Viejos Medios a los Nuevos Medios
Antes de la expansión de Internet, la comunicación a distancia estaba dominada por los **medios de comunicación electrónicos clásicos** (como la televisión tradicional —p. ej., **TV3**— y la radio):
- **Funcionamiento técnico**: el emisor produce los programas, los convierte en señales eléctricas y las transmite como **ondas electromagnéticas (hercianas)** que viajan por el aire (canal) a la velocidad de la luz hasta las antenas receptoras de los hogares.
- **Modelo de comunicación**: responde al [[Paradigma de Lasswell]], un esquema lineal de **uno a muchos** (un único emisor transmite simultáneamente a miles o millones de receptores).
- **Audiencia pasiva**: prácticamente no existe retorno (*feedback*) en tiempo real; solo recibe el mensaje quien enciende su aparato.

---
# Los precursores visionarios: del Memex al hipertexto
- Vannevar Bush y *"As We May Think"* (1945): Mucho antes de que existieran los ordenadores modernos, en plena Segunda Guerra Mundial, Vannevar Bush publicó un ensayo profético en *The Atlantic* donde concibió el *Memex* (un dispositivo mecánico de almacenamiento y consulta). En él predijo de forma pionera la llegada de Internet, la World Wide Web, Wikipedia, los ordenadores personales y la navegación vinculada por enlaces. (*Bush imaginó el Memex para solucionar el problema del crecimiento masivo del conocimiento científico tras la Segunda Guerra Mundial, inspirando a los creadores de la informática moderna*).

- Ted Nelson y el concepto de [[Hipertexto]] (1965): Término acuñado formalmente por Ted Nelson en 1965 (junto con el concepto de *hiperlink* o enlace) para definir un texto que remite o conecta con otros textos. ¿Qué aporta el enlace (*link*) a la lectura?
	1. **Ruptura de la linealidad**: frente al discurso lineal del libro físico (donde para llegar a la página 4 hay que pasar antes por la 1, 2 y 3 siguiendo el camino del autor), el discurso hipertextual permite saltar directamente a otra página o sitio web sin orden fijo.
	2. **«Tercera dimensión» (profundidad)**: la lectura en papel es bidimensional (página tras página); al pulsar un enlace se accede a una dimensión de profundidad hacia otra capa o categoría de información.
	3. **Cercanía al pensamiento humano**: mientras la articulación del lenguaje es lineal, la mente humana piensa de forma **asociativa y circular**. El hipertexto imita cómo conectamos ideas mentalmente y marca el salto del soporte físico (como el **CD-ROM**) a la **página web en la nube**. Como señalaba Tim Berners-Lee: *"Un ordenador tiene la habilidad de vincular fragmentos de datos al azar"*. (*Ted Nelson desarrolló estas ideas en su visionario Proyecto Xanadu, concibiendo una red universal de literatura interconectada*).

---
# El Nacimiento de Internet: ARPANET y la Conmutación de Paquetes
### ARPANET (1969) y la arquitectura sin centro
Creado bajo el paraguas del Departamento de Defensa de EE. UU. e impulsado por universidades y centros de investigación (UCLA, Stanford, UC Santa Barbara, MIT, Utah), ARPANET nació en 1969 como una red experimental. Su característica clave era ser una **red descentralizada (sin nodo «jefe» ni centro único)**: cada nodo se une a varios otros, de modo que si un enlace falla, los datos buscan rutas alternativas automáticamente. Este mismo principio distribuido sigue vigente hoy: grandes servicios como **Google** no operan con un único servidor, sino con **múltiples servidores distribuidos** por todo el mundo.

### La Conmutación de paquetes (*Packet Switching*)
Basada en los principios desarrollados por Paul Baran y Donald Davies, en la [[Conmutación de paquetes|conmutación de paquetes]] la información no ocupa una línea fija como la telefonía tradicional. En su lugar, los mensajes se trocean en pequeños paquetes a los que se les añaden el remitente y el destino. Cada paquete viaja de forma independiente según el tráfico de los *routers* y todos se reordenan al llegar al nodo de destino.

### Primeros servicios e interconexión (TCP/IP)
- En 1971 se realiza la primera transferencia de ficheros (FTP) y en 1973 el correo electrónico (creado por Ray Tomlinson) ya representaba **3/4 partes (75 %)** del tráfico de ARPANET.
- Para interconectar redes con tecnologías heterogéneas (por cable, radio PRnet o satélite SATnet), entre 1973 y 1983 (protocolo diseñado en 1974) se desarrolló el estándar universal **TCP/IP** basado en la filosofía **«*best effort*»** (la red hace su mejor esfuerzo por entregar la información y, si un paquete se pierde, se vuelve a transmitir lo antes posible) y en **tres principios arquitectónicos**:
	1. **Cada red se mantendría sin cambios internos** para poder conectarse.
	2. Las distintas redes quedarían **interconectadas mediante *routers***.
	3. Operaría **sin control global** centralizado.
	ARPANET se desmanteló finalmente en 1990 para dar paso a la red global actual.
- *Carácter del primer Internet*: era **diacrónico y complejo**; no existía un espacio virtual permanente donde guardar contenidos para el público general, sino que servía sobre todo para comunicar o transferir ficheros entre especialistas.

---
# La Revolución de la World Wide Web (1989-1993)

**Tim Berners-Lee y el CERN**: entre 1989 y 1993, el científico británico Tim Berners-Lee creó la [[World Wide Web]] mientras trabajaba en el CERN, en Ginebra. Su visión consistía en crear un espacio virtual permanente y abierto donde investigadores de todo el mundo pudieran compartir e interconectar información de cualquier ordenador.

**Los tres pilares técnicos de la web**:
1. **HTTP** (*Hypertext Transfer Protocol*): protocolo o estándar de transferencia de datos que regula la comunicación entre servidor y cliente.
2. **HTML** (*Hypertext Markup Language*): lenguaje de marcado sencillo que permite escribir páginas web con texto e incluir hipervínculos multimedia.
3. **URL / IP** (*Uniform Resource Locator*): sistema para asignar una dirección o número único a cada ordenador y recurso de la red.

**Código abierto y universalidad**: el **30 de abril de 1993**, el CERN liberó el software y código fuente de la WWW al dominio público de manera gratuita y sin patentes, convirtiéndola en un estándar abierto, descentralizado, multimedia y universal donde cualquier persona u organización (un museo, una universidad, un periódico o una casa particular) puede publicar y recibir información en igualdad de condiciones y sin jerarquías.

---
# La Evolución de la Interfaz: De la Terminal a los Navegadores

- **Línea de comandos vs. Interfaz gráfica**: en los años 70 y 80, conectarse a Internet requería memorizar y teclear comandos de terminal de texto (`LOGIN usuario`, `FTP host.edu`, `GET datos.txt`, `ls`, `cp`, `mail`), sin ratón, iconos ni ventanas: potente, pero reservado solo a especialistas.
- **La paradoja de principios de los 90 (Apple Macintosh vs. Internet)**: a comienzos de los años 90 ya existían ordenadores personales sencillos e intuitivos gracias a la [[Interfaz gráfica de usuario|interfaz gráfica de usuario (GUI)]] popularizada por **Apple Macintosh** (escritorio con ratón, iconos, carpetas, ventanas y papelera). Sin embargo, conectarse a Internet seguía siendo complejo y exclusivo para técnicos. Faltaba un «puente» entre esos ordenadores amigables y la Red: ese puente fue la **WWW**.
- **Popularización con los navegadores gráficos**: en **1993** nace **NCSA Mosaic** (desarrollado por Marc Andreessen, antepasado de Netscape, Internet Explorer, Firefox y Chrome), el primer navegador gráfico que integraba texto, imagen, audio y vídeo mediante clics de ratón (como las primeras portadas de *Yahoo!* en Mosaic). Ese «un clic y listo» provocó el **efecto democratizador** que convirtió Internet en un medio global de masas.

---
# Diferencia entre Internet y la Web, e Impacto Cultural

**Internet vs. World Wide Web**: no son sinónimos. **Internet** es la infraestructura física y de red subyacente (la arquitectura original). La **WWW** es el sistema hipertextual y multimedia que funciona sobre Internet, permitió su uso masivo y constituye la base de las páginas web e **inspira también a las aplicaciones** actuales.

### Cuadro comparativo de examen

| Aspecto | Medios tradicionales (TV / Radio) | Internet primitivo (ARPANET) | World Wide Web (WWW) |
| :--- | :--- | :--- | :--- |
| **Estructura** | Un emisor hacia muchos receptores | Red distribuida de expertos | Red descentralizada y universal |
| **Tipo de acceso** | Emisión por ondas electromagnéticas | Comandos de texto por terminal | Navegador gráfico (clic en enlaces) |
| **Audiencia / Usuario** | Audiencia pasiva (sin *feedback*) | Científicos y especialistas | Todos leemos y publicamos (prosumidores) |
| **Lectura / Formato** | Discurso lineal (secuencial) | Ficheros y correos | Hipertextual (no lineal) y multimedia |

**Cosmovisión Occidental vs. Oriental**:
- El pensamiento occidental tradicional es **lineal** (basado en el libro impreso, con un principio y un fin claros, causa-efecto).
- La cultura oriental posee una visión **circular, flexible, [[Concepción sistémica|sistémica]] y holística**. Internet —influido en los años 60 y 70 por esta filosofía— se aproxima al modelo oriental: no tiene un centro único (o «todo es el centro») y se organiza de forma horizontal como una red de interconexión viva.

**El ADN colaborativo**: la filosofía abierta de la Web sentó las bases para los desarrollos colaborativos posteriores: las redes [[Peer-to-peer|P2P]], los blogs, la Wikipedia y las plataformas sociales como Facebook, Instagram o TikTok.

**La [[Neutralidad de la Red]]**: es el principio regulador que garantiza que los proveedores de acceso traten **todo el tráfico de Internet por igual**, descargando cualquier web o servicio a la misma velocidad sin discriminaciones.
- *El conflicto*: grandes empresas de telecomunicaciones han intentado cobrar tarifas extra a determinadas plataformas para ofrecerles un **«carril rápido»**, lo que crearía jerarquías en la red.
- *Defensa institucional*: en la **Unión Europea** se ha defendido firmemente la neutralidad para preservar el carácter igualitario, abierto y democrático con el que Tim Berners-Lee concibió la Web.
