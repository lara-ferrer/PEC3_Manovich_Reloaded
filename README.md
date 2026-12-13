# PEC 3. Del mapa a la simulación y de la música al juego

**Autora:** Lara Ferrer  
**Asignatura:** Cultura Digital 
**Estudios:** Grado de Multimedia · Universitat Oberta de Catalunya (UOC)  
**Curso:** 2026-2027

## Índice

- [Caso 1. Google Maps: Immersive View for Routes](#caso-1-google-maps-immersive-view-for-routes)
- [Caso 2. Spotify: Wrapped Party](#caso-2-spotify-wrapped-party)
- [Bibliografía y fuentes](#bibliografía-y-fuentes)
- [Licencia](#licencia)



## Caso 1. Google Maps: Immersive View for Routes

### Del mapa a la simulación del territorio

Imagina que quieres recorrer en bicicleta una ciudad desconocida. Hasta hace relativamente poco, consultar un mapa suponía interpretar una representación abstracta del territorio y trasladarla mentalmente a nuestra experiencia personal en ese espacio físico. Con la funcionalidad llamada **Immersive View for Routes**, incorporada a Google Maps en octubre de 2023, podemos visualizar anticipadamente ese desplazamiento mediante una recreación tridimensional del entorno y consultar cómo podrían variar las condiciones del trayecto según la hora elegida ([Phillips, 2023](#referencias-google-maps)). El mapa ya no se limita a indicarnos por dónde debemos ir, si no que también nos permite ensayar visualmente el recorrido. Esto es especialmente interesante para trabajar la memoria fotográfica, ya que, en mi experiencia personal, es una herramienta que me ayuda a situarme mejor en el espacio y recorrer ciertas rutas que antes eran desconocidas con cierta agilidad.

En *El software toma el mando*, Lev Manovich (["El software toma el mando", 2013](#marco-teorico) analiza **Google Earth** como un medio híbrido en el que confluyen **la cartografía, la fotografía y los gráficos tridimensionales**. Partiendo de este antecedente, considero que la nueva funcionalidad de Google Maps representa una evolución significativa. La representación del territorio incorpora ahora la simulación de un desplazamiento futuro como parte de su lenguaje visual. El objeto de estudio no es, por tanto, Google Earth ni Google Maps en general, sino esta modalidad de navegación presentada diez años después de la publicación del libro de Manovich.

### La hibridación a través del software

Pero, **¿cómo se construye esta experiencia?** Google combina imágenes aéreas y terrestres mediante fotogrametría para reconstruir el entorno en tres dimensiones. Los sistemas de visión artificial identifican elementos urbanos relevantes para la navegación, mientras que los algoritmos calculan el movimiento de una cámara virtual y representan posibles condiciones de tráfico ([Filip, 2023](#referencias-google-maps)). La fotografía deja así de ser una imagen fija y se convierte en el origen de una representación espacial navegable.

Desde la perspectiva de Manovich, la clave no reside en que distintos formatos aparezcan juntos en la pantalla, sino en que sus técnicas se integran. La cartografía adopta recursos del lenguaje cinematográfico, como las panorámicas y los cambios de perspectiva; la cámara virtual, a su vez, adapta sus movimientos a la lógica de una ruta calculada. Es lo que él mismo denomina en su obra como *remixabilidad profunda*: la recombinación de procedimientos y formas de representación, más allá de la mezcla de contenidos (["Deep remixability", 2007](#marco-teorico).

El itinerario funciona como una especie de guión audiovisual que el software interpreta. A diferencia de una película previamente montada, la secuencia depende de parámetros como el origen, el destino y el medio de transporte. Además, el control temporal permite explorar distintas condiciones sin modificar físicamente el escenario. Esta variabilidad pone de manifiesto el papel del ordenador como **metamedio**: una plataforma donde las técnicas de medios previamente diferenciados pueden combinarse y adquirir nuevas funciones ([Manovich. "El software toma el mando", 2013](#marco-teorico).

![Google Maps Immersive View](./images/google-maps-immersive.jpg)
*Figura 1. Visualización inmersiva de un recorrido en Google Maps.
Fuente: Google (2023).*

### Una nueva manera de experimentar el espacio

Esta hibridación también invita a reflexionar sobre nuestra relación con el territorio. La aparente fidelidad visual puede hacernos confundir una reconstrucción algorítmica con la realidad. Sin embargo, los datos disponibles, las previsiones y las decisiones de diseño condicionan aquello que vemos y lo que queda fuera de campo. La cámara no es *neutral*, sino que orienta nuestra atención según criterios de utilidad definidos por la plataforma.

En mi opinión, el interés cultural de este caso reside en que el software convierte la consulta cartográfica en una **experiencia anticipatoria**. Ya no utilizamos el mapa únicamente para conocer el espacio, sino también para **imaginar y planificar** cómo lo experimentaremos. La hibridación transforma, de este modo, tanto el medio como nuestra manera de relacionarnos con el mundo físico.

### Recursos multimedia del caso 1

```mermaid
flowchart TD
    A[Cartografía y cálculo de rutas] --> D[Modelo espacial integrado]
    B[Fotografía aérea y terrestre] --> D
    C[Fotogrametría y gráficos 3D] --> D
    D --> F[Simulación audiovisual del recorrido]
    E[Cámara virtual y datos temporales] --> F
    F --> G[Exploración anticipada del trayecto]
```

*Figura 1. Esquema conceptual de la hibridación en Immersive View for Routes, basado en Filip (2023).*

---

## Caso 2. Spotify: Wrapped Party

### De escuchar música a jugar con nuestra identidad musical

Cada mes de diciembre, Spotify propone a sus usuarios revisar qué música ha acompañado sus vidas durante el año. Este ritual, conocido como **Spotify Wrapped**, convierte el historial de escucha en un relato personalizado. El 3 de diciembre de 2025, la plataforma introdujo su conocida como **Wrapped Party**, una funcionalidad que transforma esa retrospectiva individual en una competición compartida ([Spotify, 2025a](#referencias-spotify)). Los participantes pueden descubrir quién ha escuchado más música, quién ha explorado artistas menos habituales o qué personas presentan mayor afinidad musical ([Spotify, 2025b](#referencias-spotify)). Lo interesante es que el centro de esta experiencia no son únicamente las canciones, sino los datos que generamos al escucharlas.

Con las gafas de Manovich, podemos preguntarnos qué sucede cuando un servicio de distribución musical incorpora técnicas propias de **la visualización de datos, la narrativa digital y la gamificación**. No estamos simplemente ante una aplicación que reproduce música y muestra estadísticas. Estamos ante un sistema en el que esas estadísticas adquieren nuevas funciones al convertirse en elementos de una experiencia lúdica y social.

### Cuando los datos se convierten en reglas de juego

En su primera edición, Wrapped Party reúne a varios usuarios en una sesión sincronizada. Una persona organiza la partida y marca su progresión, mientras los demás pueden reaccionar mediante emojis. Las comparaciones y los reconocimientos que aparecen se seleccionan según la **composición del grupo** ([Spotify, 2025b](#referencias-spotify)). El contenido no es, por tanto, idéntico para todas las sesiones: la combinación de participantes determina parte de la experiencia.

La hibridación se hace visible en el **intercambio de técnicas**. La **visualización estadística** incorpora mecanismos de competición, revelación y recompensa propios del juego. A su vez, la **gamificación** de la funcionalidad utiliza datos procedentes de una práctica cultural externa a la partida, obtenidos a raíz de que cada usuario escuche música en la plataforma durante el año. La **interfaz narrativa** organiza estas comparaciones en una sucesión de momentos que genera expectativas, sorpresa y conversación. Una cifra que en un informe sería esencialmente descriptiva adquiere aquí una función social.

Esta integración ejemplifica de nuevo la **remixabilidad profunda** de Manovich (["El software toma el mando", 2013](#marco-teorico), puesto que los procedimientos de diferentes medios se recombinan y cambian de finalidad. Asimismo, muestra cómo una base de datos puede convertirse en el punto de partida de múltiples relatos. Los mismos registros de escucha pueden dar lugar a una retrospectiva individual o a resultados colectivos diferentes según los miembros de cada grupo.

Wrapped Party vuelve en este en 2026 con nuevas dinámicas, entre ellas la **participación asincrónica** dentro de un plazo de 24 horas y un **concurso de preguntas grupal**. Esta evolución ilustra la capacidad de ampliación de los medios basados en software ([Spotify, 2026](#referencias-spotify)).

### De la memoria personal a la identidad cuantificada

Desde mi punto de vista, la transformación más interesante afecta al papel del oyente. Mientras que compartir una canción supone elegir conscientemente aquello que queremos comunicar, Wrapped Party construye una imagen de nosotros a partir de comportamientos registrados previamente. La identidad musical se convierte en una representación cuantificada, comparable y susceptible de recibir reconocimientos y compartirlos con otras personas.

Esta experiencia puede reforzar los vínculos entre amigos y favorecer el descubrimiento musical, pero también plantea interrogantes. *¿Escuchar más minutos significa disfrutar más de la música? ¿Hasta qué punto las categorías elegidas por Spotify representan nuestra identidad?* Además, compartir estos resultados convierte información personal en contenido que circula entre usuarios, contribuyendo indirectamente a la promoción de la plataforma.

En definitiva, Wrapped Party muestra cómo el software puede transformar una actividad cotidiana en un **nuevo género de entretenimiento social**. La música deja de ser exclusivamente el objeto de consumo y las huellas de ese consumo se convierten en el material de una narrativa que depende de algoritmos, interfaces y reglas de juego.

### Recursos multimedia del caso 2

```mermaid
flowchart TD
    A[Escucha musical] --> B[Historial de escucha]
    B --> C[Datos y métricas personales]
    D[Participantes de la sesión] --> E[Comparación y selección de resultados]
    C --> E
    E --> F[Narrativa visual y mecánicas de juego]
    F --> G[Experiencia social personalizada]
```

*Figura 2. Esquema conceptual de la transformación de los datos de escucha en una experiencia híbrida, basado en Spotify.*

---

## Declaración de uso de inteligencia artificial
Para este ensayo se han hecho uso de herramientas de IA como ChatGPT para investigar ambas plataformas y analizar en profundidad la bibliografía de Lev Manovich, así como la realización de los diagramas representativos de cada experiencia.

---

## Bibliografía y fuentes

### Marco teórico

- Manovich, L. (2007). Deep remixability. *Artifact, 1*(2), 76-84. [https://doi.org/10.1080/17493460701206751](https://doi.org/10.1080/17493460701206751)
- Manovich, L. (2013). *El software toma el mando* (Y. Garcia Porres, trad.). Editorial UOC. [Ficha de la obra en la web del autor](https://manovich.net/index.php/projects/software-takes-command). Especialmente los capítulos 1 (el ordenador como metamedio), 3 (hibridación), 4 (evolución de los medios) y 5 (diseño de medios y remixabilidad profunda).

### Referencias Google Maps

- Filip, D. (2023, 2 de noviembre). *How we built Immersive View for routes on Maps*. Google. [https://blog.google/products-and-platforms/products/maps/google-maps-immersive-view-routes/](https://blog.google/products-and-platforms/products/maps/google-maps-immersive-view-routes/)
- Phillips, C. (2023, 26 de octubre). *New Maps updates: Immersive View for routes and other AI features*. Google. [https://blog.google/products-and-platforms/products/maps/google-maps-october-2023-update/](https://blog.google/products-and-platforms/products/maps/google-maps-october-2023-update/)
- [Demostración visual del recorrido y de sus condiciones temporales (Google, octubre de 2023)](https://blog.google/products-and-platforms/products/maps/google-maps-october-2023-update/).
- [Imágenes del proceso de reconstrucción 3D y de simulación del tráfico (Google, noviembre de 2023)](https://blog.google/products-and-platforms/products/maps/google-maps-immersive-view-routes/).

### Referencias Spotify

- Spotify. (2025a, 3 de diciembre). *2025 Wrapped is here with more layers, stories, and connection than ever before*. Spotify Newsroom. [https://newsroom.spotify.com/2025-12-03/2025-wrapped-user-experience/](https://newsroom.spotify.com/2025-12-03/2025-wrapped-user-experience/)
- Spotify. (2025b, 3 de diciembre). *Start your Wrapped Party*. Spotify Newsroom. [https://newsroom.spotify.com/2025-12-03/wrapped-party-how-to/](https://newsroom.spotify.com/2025-12-03/wrapped-party-how-to/)
- Spotify. (2026, 2 de diciembre). *Game on: Wrapped Party is back for 2026*. Spotify Newsroom. [https://newsroom.spotify.com/2026-12-02/2026-wrapped-party-how-to/](https://newsroom.spotify.com/2026-12-02/2026-wrapped-party-how-to/)
- [Guía visual de Wrapped Party: interfaz, categorías y reconocimientos (Spotify, 2025)](https://newsroom.spotify.com/2025-12-03/wrapped-party-how-to/).

## Licencia

Propuesta de licencia para el texto original y los esquemas de este ensayo: [Creative Commons Reconocimiento-CompartirIgual 4.0 Internacional (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/deed.es). Las marcas, imágenes, vídeos y otros recursos de terceros enlazados conservan sus propios derechos y condiciones de uso.
