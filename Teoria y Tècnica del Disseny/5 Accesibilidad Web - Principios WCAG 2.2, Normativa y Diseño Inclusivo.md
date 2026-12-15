> [!note] **Tema 5 · Accesibilidad Web** — Discapacidades, tecnologías asistivas, marco legal España/UE, estándares W3C/WAI (WCAG 2.2, ATAG, UAAG) y barreras con soluciones de diseño.

# Qué es la accesibilidad web y a quién beneficia

La **[[Accesibilidad web y principios POUR|accesibilidad web]]** consiste en diseñar y desarrollar sitios web, contenidos e interfaces para que puedan ser **percibidos, comprendidos y utilizados** por el mayor número posible de personas, incluidas aquellas con alguna discapacidad. Como formuló el creador de la [[World Wide Web]], **Tim Berners-Lee**:

> [!quote] Tim Berners-Lee
> *«The power of the web is in its universality. Access by everyone regardless of disability is an essential aspect.»*

### Cuatro ámbitos principales de discapacidad

| Ámbito | Condiciones y ejemplos clave | Impacto en la interacción digital |
| :--- | :--- | :--- |
| **Visual** | Ceguera total, baja visión / visión reducida, daltonismo. | Dependencia de lectores de pantalla, lupas/zoom, alto contraste y códigos que no usen solo el color. |
| **Auditiva** | Sordera e hipoacusia. | Imposibilidad de captar diálogos, avisos o explicaciones exclusivamente sonoras en vídeos o audios. |
| **Motora** | Incapacidad de usar el ratón, tiempo de respuesta lento, control motor fino limitado. | Navegación exclusiva por teclado o conmutadores; dificultad con botones pequeños o muy juntos. |
| **Cognitiva** | Dificultades de aprendizaje, distracción, problemas de memoria o concentración ante mucha información. | Desorientación en diseños sobrecargados, inconsistentes o con textos largos sin jerarquía. |

> [!tip]- **Diseño inclusivo: barreras permanentes, temporales y situacionales**
> Diseñar accesible beneficia a **todas las personas**, no solo ante discapacidades **permanentes** (ej. ceguera o sordera), sino también ante limitaciones **temporales** (ej. brazo escayolado o infección ocular) y **situacionales** (ej. mirar la pantalla a pleno sol, ver un vídeo sin auriculares en transporte público o sostener al bebé con una mano).

---
# Tecnologías asistivas enfocadas a las TI

Las **[[Tecnologías asistivas|tecnologías asistivas]]** (o productos de apoyo) son herramientas, dispositivos físicos o programas informáticos que permiten a personas con distintas necesidades acceder e interactuar con sistemas digitales. Las cinco categorías destacadas en clase son:

| Tecnología asistiva | Qué es y cómo facilita el acceso |
| :--- | :--- |
| **Apuntadores** | Dispositivos alternativos al ratón convencional (*trackballs*, *joysticks*, punteros cefálicos o de seguimiento ocular) para controlar el cursor sin precisión fina en mano/dedos. |
| **Teclados adaptados** | Teclados con teclas ampliadas, alto contraste, protectores rígidos o distribución ergonómica/reducida para personas con baja visión o movilidad limitada. |
| **Conmutadores (*switches*)** | Pulsadores sencillos (accionados con mano, pie, cabeza o soplido) que permiten operar menús y teclados en pantalla mediante barrido secuencial. |
| **Lectores de pantalla** | Software que interpreta el código de la interfaz y lee en voz alta (o traduce a línea Braille) textos, enlaces, encabezados y etiquetas (ej. **VoiceOver** en Apple, **NVDA** y **JAWS** en Windows, **TalkBack** en Android). |
| **Reconocedores de voz** | Sistemas de dictado y control por comandos vocales que permiten navegar, activar enlaces y redactar texto sin usar manos ni teclado. |

---
# Beneficios y marco legal en España y la Unión Europea

La accesibilidad digital aporta cuatro bloques de beneficios estratégicos:

1. **Sociales**: impulsa la inclusión digital y la igualdad de oportunidades para acceder a información, trámites y servicios con mayor autonomía.
2. **Legales**: garantiza el cumplimiento de normativas estatales y europeas de obligado cumplimiento.
3. **Económicos**: amplía el público potencial (incluidas personas mayores y usuarios con barreras temporales), elimina fricciones y facilita completar compras o gestiones.
4. **[[SEO]] y usabilidad**: una estructura semántica correcta (`<h1>`–`<h3>`, `<nav>`, `<main>`), enlaces descriptivos, subtítulos y textos alternativos relevantes ayudan tanto a las personas como a los motores de búsqueda.

### Marco normativo clave en España y la UE

| Norma / Estándar | Ámbito de aplicación y función | Punto clave de examen |
| :--- | :--- | :--- |
| **RDL 1/2013** *(Real Decreto Legislativo)* | Marco general de derechos, igualdad de oportunidades, accesibilidad universal e inclusión social de las personas con discapacidad en España. | Unifica y actualiza la normativa general española y remite al cumplimiento técnico en entornos digitales. |
| **RD 1112/2018** | Accesibilidad de los sitios web y aplicaciones móviles del **sector público** en España. | Obliga a administraciones y organismos públicos a garantizar accesibilidad y publicar declaraciones de accesibilidad. |
| **Norma europea EN 301 549** | Estándar técnico europeo de requisitos de accesibilidad para productos y servicios TIC. | Especifica el «cómo» técnico e incorpora directamente los criterios de las **WCAG (niveles A y AA)**. |
| **Ley 11/2023** *(transposición de la Directiva Europea de Accesibilidad — EAA 2019/882)* | Extiende las obligaciones de accesibilidad al **sector privado** en productos y servicios esenciales (comercio electrónico/*e-commerce*, banca, comunicaciones, transporte, libros electrónicos y terminales de autoservicio). | **Exigible desde el 28 de junio de 2025**. *(Nota: quedan exentas las microempresas prestadoras de servicios con menos de 10 trabajadores y ≤ 2 millones € de volumen de negocio/balance anual).* |

---
# Estándares del W3C: WAI y la tríada WCAG, ATAG y UAAG

El **World Wide Web Consortium (W3C)** —fundado en **1994** por **Tim Berners-Lee**— desarrolla estándares para asegurar una web abierta, interoperable y accesible. En **1997** creó la **Web Accessibility Initiative (WAI)**, de la que emanan tres pautas complementarias (**[[WCAG, ATAG y UAAG]]**):

| Pauta WAI | Nombre completo | Objetivo principal | A quién va dirigida |
| :--- | :--- | :--- | :--- |
| **WCAG** | *Web Content Accessibility Guidelines* | Pautas para hacer accesible el **contenido web** (texto, imágenes, formularios, código, multimedia). Versión vigente: **WCAG 2.2** (Recomendación W3C desde octubre de 2023). | Diseñadores y desarrolladores web. |
| **ATAG** | *Authoring Tool Accessibility Guidelines* | Asegurar que las **herramientas de creación** sean accesibles por sí mismas y ayuden a generar contenido accesible. | Desarrolladores de CMS (WordPress, Wix) y editores de contenido. |
| **UAAG** | *User Agent Accessibility Guidelines* | Garantizar que los **agentes de usuario** permitan navegar y reproducir medios de forma accesible para todos. | Desarrolladores de navegadores web y reproductores multimedia. |

---
# WCAG 2.2 en profundidad: principios P.O.U.R. y niveles de conformidad

Las pautas **WCAG 2.2** se articulan en torno a cuatro principios fundamentales conocidos por el acrónimo **P.O.U.R.** (*Perceptible, Operable, Comprensible, Robusto*):

### 1. Perceptible
La información y los componentes de la interfaz deben presentarse de modo que el usuario pueda percibirlos independientemente de sus capacidades sensoriales, ofreciendo alternativas de percepción:
- Asegurar **contraste suficiente** entre texto, gráficos y fondo (referencia AA: `4,5:1` en texto normal y `3:1` en texto grande o elementos de interfaz).
- Incluir **subtítulos** en vídeos que recojan tanto los diálogos como la información sonora relevante (y audiodescripciones cuando haya información visual clave).
- Proporcionar **alternativas textuales (`ALT`)** claras y descriptivas para las imágenes que transmiten información (y `alt=""` vacío en imágenes puramente decorativas para que el lector de pantalla las omita).

![Fotografía de mesa auxiliar de madera con su ejemplo de texto alternativo ALT descriptivo](./_img/05-etiqueta-alt-ejemplo.png)
*Figura 5.1: Ejemplo de clase de texto alternativo útil y preciso («Mesa baja auxiliar con esquinas redondeadas elaborada en madera de mango»).*

### 2. Operable
Los componentes de la interfaz y la navegación deben poder manejarse mediante diferentes formas de interacción, **sin depender exclusivamente del ratón**:
- Garantizar navegación e interacción completas **con el teclado** (`Tab`, `Shift+Tab`, `Enter`, `Espacio`, flechas), manteniendo **siempre visible el foco** del elemento activo *(criterio reforzado en WCAG 2.2: **Foco no oculto**, para que cabeceras fijas o banners no tapen el elemento enfocado)*.
- Evitar **destellos y parpadeos** rápidos (más de 3 por segundo) que puedan provocar convulsiones o reacciones fotosensibles.
- *(Novedad WCAG 2.2 nivel AA)*: garantizar un **tamaño mínimo de objetivo interactivo (`24 × 24 px CSS`)** o espaciado equivalente para facilitar el toque táctil y evitar clics fallidos.

### 3. Comprensible
Tanto la información como el comportamiento de la interfaz deben resultar previsibles y fáciles de interpretar:
- Utilizar **lenguaje simple y claro**.
- Proporcionar **etiquetas visibles (`<label>`) e instrucciones claras** en formularios *(como advierte la referencia de clase de User Agent Man, no debe confiarse únicamente en el texto `placeholder` porque desaparece al escribir, suele tener bajo contraste y confunde si la casilla ya está rellena)*.
- Mostrar **mensajes de error claros** que identifiquen exactamente qué campo falló y orienten al usuario sobre cómo corregirlo (ej. pantalla de acceso de *Mailchimp* con error específico en usuario o contraseña y enlace directo de recuperación).

![Ejemplo de Mailchimp mostrando mensajes de error comprensibles y diferenciados para nombre de usuario y contraseña](./_img/05-errores-comprensibles-mailchimp.png)
*Figura 5.2: Mensajes de error claros y constructivos en formularios (Fuente: Mailchimp).*

### 4. Robusto
El contenido debe construirse siguiendo estándares para que distintos navegadores y **tecnologías asistivas** puedan interpretarlo con fiabilidad hoy y en el futuro:
- Emplear **HTML semántico** (`<header>`, `<nav>`, `<main>`, `<section>`, `<aside>`, `<footer>`, `<button>`) en lugar de bloques genéricos sin significado (`<div>` o `<span>` clicables). *(Cuando un widget complejo requiera semántica extra que el HTML nativo no cubra, se complementa con atributos **WAI-ARIA** sin reemplazar nunca el HTML semántico nativo cuando exista).*
- Probar realmente la web con **lectores de pantalla** (como *VoiceOver* o *NVDA*) y comprobar compatibilidad entre navegadores.

![Esquema de estructura de página con HTML semántico: header, nav, main, section, aside y footer](./_img/05-html-semantico-estructura.png)
*Figura 5.3: Maquetación semántica mediante etiquetas estructurales HTML5 interpretables por lectores de pantalla y buscadores.*

### Los tres niveles de conformidad de WCAG 2.2

| Nivel | Descripción y alcance | Peso práctico |
| :---: | :--- | :--- |
| **Nivel A** *(básico)* | Cumple los criterios fundamentales que eliminan las barreras más graves y bloqueantes. | Mínimo indispensable, insuficiente para la mayoría de marcos legales. |
| **Nivel AA** *(intermedio)* | Cumple todos los criterios **A + AA**. | **Referencia estándar habitual** exigida en la legislación (RD 1112/2018, EN 301 549, Ley 11/2023). |
| **Nivel AAA** *(avanzado)* | Cumple **A + AA + AAA** (máxima exigencia, ej. contraste `7:1`, lengua de signos). | Meta ideal en partes críticas; no siempre alcanzable en todo tipo de contenido global. |

---
# Barreras de accesibilidad y soluciones de diseño (WebAIM)

A partir de las tablas de perspectiva de usuario de **WebAIM** (`webaim.org/articles/userperspective/`) trabajadas en clase, cada perfil de discapacidad presenta desafíos concretos con soluciones de diseño directas:

### Ceguera
| Desafíos | Soluciones de diseño |
| :--- | :--- |
| Imágenes y gráficos no perceptibles. | Proporcionar texto alternativo (`ALT`) y descripciones detalladas. |
| Relación visual y estructura no perceptibles. | Uso adecuado de encabezados (`<h1>`–`<h6>`) y estructura semántica. |
| Navegación lineal y dependiente del teclado. | Facilitar navegación completa con teclado y **enlaces de salto** (*skip to content*). |
| No pueden distinguir colores. | No depender solo del color para transmitir información (sumar texto, iconos o patrones). |
| Contenido visual en multimedia no accesible. | Incluir **audiodescripciones** en vídeos. |

### Baja visión
| Desafíos | Soluciones de diseño |
| :--- | :--- |
| Dificultad con colores de bajo contraste. | Asegurar alto contraste entre texto y fondo. |
| Problemas al hacer zoom en contenido. | Hacer el contenido adaptable (*responsive* y con unidades relativas) sin pérdida de información ni *scroll* horizontal forzado. |
| Dificultad para leer texto incrustado en imágenes. | Evitar texto dentro de imágenes; usar texto real en HTML. |

### Discapacidades auditivas
| Desafíos | Soluciones de diseño |
| :--- | :--- |
| No pueden escuchar contenido de audio. | Incluir subtítulos en vídeos y transcripciones de audio. |
| Dificultades en conferencias o directos sin subtítulos. | Ofrecer subtitulado en vivo cuando sea posible. |
| Problemas para filtrar ruidos ambientales. | Reducir el ruido o música de fondo en contenido multimedia frente a la voz principal. |

### Discapacidades motoras
| Desafíos | Soluciones de diseño |
| :--- | :--- |
| No pueden usar el ratón. | Permitir toda navegación y funciones mediante teclado. |
| Fatiga al tabular por demasiados elementos. | Mantener un orden lógico de navegación y enlaces de salto. |
| Problemas con controles pequeños o difíciles de pulsar. | Proporcionar accesos rápidos y **botones grandes** con suficiente separación. |

### Discapacidades cognitivas
| Desafíos | Soluciones de diseño |
| :--- | :--- |
| Confusión con diseños complejos o navegación inconsistente. | Diseño simplificado, limpio y consistente. |
| Dificultad para concentrarse o comprender textos largos. | Organización clara de la información en bloques breves y jerarquizados. |
| Problemas al interactuar con ciertos formatos de contenido. | Uso de ilustraciones, iconos claros y ayudas visuales para reforzar el texto. |

---
# Checklist práctico de auditoría rápida

> [!tip] **Antes de publicar una interfaz web (recomendación final: *No me hagas pensar*, Steve Krug)**
> 1. **Prueba solo con teclado (`Tab` / `Shift+Tab` / `Enter`)**: comprueba que puedes llegar a todos los menús, formularios y modales sin usar ratón y que el foco siempre es visible.
> 2. **Valida contrastes**: pasa la paleta por **Adobe Color Contrast Checker** o **WebAIM Contrast Checker** buscando mínimo nivel **AA** (`4,5:1` / `3:1`).
> 3. **Revisa `ALT`, `<label>` y HTML semántico**: inspecciona que ninguna imagen informativa carezca de `alt`, ningún campo dependa solo del `placeholder` y exista una jerarquía de encabezados limpia.
> 4. **Escucha la página con lector de pantalla**: prueba al menos una lectura rápida con **VoiceOver** (macOS/iOS) o **NVDA** (Windows) y complementa con auditorías automáticas (WAVE, Lighthouse).
