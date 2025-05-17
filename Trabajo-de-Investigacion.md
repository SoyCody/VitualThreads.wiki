<p align="center">
  <img src="https://github.com/user-attachments/assets/04ff0454-6ae3-43cf-a9f4-2adfe43aff47" alt="Logo UTPL" width="200"/>
</p>
<h1 align="center">Programacion Avanzada</h1>
<h1 align="center">Virtual Threads en Java</h1>

  <p>Los Virtual Threads en Java son una innovación que permite manejar una gran cantidad de tareas concurrentes de forma eficiente y ligera, superando las limitaciones de los hilos tradicionales o <em>platform threads</em> (hilos del sistema operativo).</p>

<h2>Explicación general de los Virtual Threads</h2>
<p>Un Virtual Thread es un hilo ligero gestionado por la JVM y no está mapeado 1 a 1 con un hilo del sistema operativo, a diferencia de los platform threads tradicionales que sí lo están. La JVM orquesta la ejecución de estos hilos virtuales mediante un mecanismo de <strong>mount</strong> y <strong>unmount</strong> sobre los hilos de plataforma, llamados <em>carrier threads</em>. Cuando un virtual thread realiza una operación bloqueante (como I/O), se desmonta del carrier thread para liberar ese hilo de plataforma y permitir que otro virtual thread se ejecute. Internamente, la gestión se apoya en un <code>ForkJoinPool</code> que distribuye los virtual threads entre los carrier threads disponibles, lo que permite crear y manejar miles o millones de hilos virtuales sin saturar los recursos del sistema.</p>

<h2>Conceptos fundamentales</h2>
    <table>
      <tr>
        <th>Concepto</th>
        <th>Descripción</th>
      </tr>
      <tr>
        <td>Carrier Threads</td>
        <td>Hilos de plataforma (del sistema operativo) sobre los que se ejecutan los virtual threads.</td>
      </tr>
      <tr>
        <td>Virtual Threads</td>
        <td>Hilos ligeros gestionados por la JVM, que pueden ser montados y desmontados sobre carrier threads.</td>
      </tr>
      <tr>
        <td>Mount</td>
        <td>Proceso de asignar un virtual thread a un carrier thread para su ejecución.</td>
      </tr>
      <tr>
        <td>Unmount</td>
        <td>Proceso de liberar el carrier thread cuando el virtual thread se bloquea o espera.</td>
      </tr>
      <tr>
        <td>Pinning</td>
        <td>Problema previo donde un virtual thread quedaba "pegado" a un carrier thread, limitando escalabilidad. Resuelto en versiones recientes.</td>
      </tr>
      <tr>
        <td>Bloqueo y escalabilidad</td>
        <td>Al liberar carrier threads durante bloqueos, se mejora la escalabilidad y el uso eficiente de recursos.</td>
      </tr>
    </table>


  <div class="section">
    <h2>Cambios o extensiones para crear y gestionar virtual threads</h2>
    <ul>    
    <li>La JVM ha extendido su scheduler para soportar la creación y gestión de virtual threads, permitiendo que se creen rápidamente y se gestionen con bajo <em>overhead</em> de memoria.</li>
    <li>Se introdujo el concepto de <strong>Scoped Values</strong> para adaptar funcionalidades como <code>ThreadLocal</code> a este nuevo modelo de concurrencia.</li>
    <li>El modelo de programación sigue siendo similar al de los hilos tradicionales, facilitando la adopción, pero con mejoras en la eficiencia y escalabilidad.</li>
    </ul>
  </div>

  <div class="section">
    <h2>Structured Concurrency (concurrencia estructurada)</h2>
    <p>La concurrencia estructurada es una propuesta para organizar la ejecución concurrente de manera jerárquica y controlada, facilitando la gestión y el manejo de errores en programas concurrentes. En el contexto de virtual threads, structured concurrency permite agrupar virtual threads y manejar su ciclo de vida de forma coherente, mejorando la legibilidad y robustez del código concurrente.</p>
  </div>

  <h2>Ventajas y desventajas de los Virtual Threads</h2>
<table border="1">
  <tr>
    <th>Ventajas</th>
    <th>Desventajas</th>
  </tr>
  <tr>
    <td>Permiten manejar millones de hilos sin saturar los recursos del sistema operativo.</td>
    <td>No están optimizados para tareas intensivas de CPU; podrían requerir muchos carrier threads.</td>
  </tr>
  <tr>
    <td>Creación y gestión de hilos mucho más rápida y ligera que los hilos tradicionales.</td>
    <td>Puede ser más complejo hacer debugging o profiling debido a su gestión interna por la JVM.</td>
  </tr>
  <tr>
    <td>Mejor manejo de bloqueos al liberar carrier threads en operaciones bloqueantes.</td>
    <td>Son una característica exclusiva de Java, lo que limita su uso fuera de este ecosistema.</td>
  </tr>
  <tr>
    <td>Facilitan la adopción al mantener una API similar a la de los hilos tradicionales.</td>
    <td>Aunque simplifican el modelo de concurrencia, aún requieren conocimientos sobre sincronización y estados.</td>
  </tr>
</table>

  <div class="section">
    <h2>Escenarios ideales para su uso</h2>
    <ul>
      <li>Aplicaciones con alta concurrencia y muchas operaciones bloqueantes, como servidores web, microservicios, aplicaciones que realizan muchas llamadas a bases de datos o servicios externos.</li>
      <li>Sistemas que requieren alta escalabilidad sin la complejidad de la programación asíncrona tradicional.</li>
      <li>Proyectos que buscan simplificar el manejo de concurrencia manteniendo un modelo de programación basado en hilos.</li>
    </ul>
  </div>

  <div class="section">
    <h2>Otros lenguajes con ideas similares</h2>
    <ul>
      <li><strong>Go:</strong> Utiliza goroutines, que son hilos ligeros gestionados por el runtime de Go, con un modelo parecido de multiplexación sobre hilos del sistema.</li>
      <li><strong>Kotlin:</strong> Con coroutines, que permiten programación asíncrona y concurrente ligera, aunque con un modelo diferente basado en suspensiones.</li>
      <li><strong>Python:</strong> Bibliotecas como asyncio ofrecen concurrencia ligera basada en corutinas, aunque no son hilos virtuales en sentido estricto.</li>
    </ul>
    <p>Estas implementaciones comparten la idea de hilos ligeros o tareas concurrentes gestionadas por un runtime para mejorar la escalabilidad y eficiencia.</p>
  </div>

  <div class="section">
    <h2>Opinión personal sobre el futuro de la propuesta</h2>
    <p>En conclusión, para poder crear un programa el cual brinde la mejor experiencia al usuario es necesario dominar y utilizar las dos metodologías, esto dependiendo el propósito y el área en el que queremos emplear el tema de Hilos, por que?. Pues no es lo mismo usar hilos para procesar dos o tres datos importantes y pesados a cuando se necesite miles de microservicios ejecutándose mientras el usuario explora libremente nuestro software. Este nuevo tema refuerza conocimientos de cómo funcionan las cosas dentro de un programa inmenso.<br>En el apartado de la implementación de código solamente se cambia la llamada al hilo, esto parece ser tan insignificante pero por detrás se ejecuta de una manera mas estable y ágil.</p>
  </div>




<h2>Bibliografía</h2>
  <ul>
    <li>4SoftwareDevelopers. (s/f). <em>🤯 Java 21: Los Virtual Threads vienen a cambiarlo todo</em>. <a href="https://www.youtube.com/watch?v=s-eodI31EpA" target="_blank">YouTube</a>.</li>
    <li>Cabillas, N. (2025, enero 21). <em>Hilos virtuales VS Hilos tradicionales en Java 21</em>. <a href="https://blog.kairosds.com/hilos-virtuales-vs-hilos-tradicionales-un-analisis-de-rendimiento-en-java-21/">Blog de Kairós</a>.</li>
    <li>de Daniel, V. M. C. (s/f). <em>Ventajas de Virtual Threads en Java 21</em>. <a href="https://www.paradigmadigital.com/dev/ventajas-virtual-threads-java-21/">Paradigmadigital.com</a>.</li>
    <li>de la Noguera, E. M. (2024, febrero 26). <em>Spring Boot - Tomcat con virtual threads versus Reactor Netty</em>. <a href="https://diy.elmolidelanoguera.com/2024/02/spring-boot-virtual-threads-versus.html">Elmolidelanoguera.com</a>.</li>
    <li>Límaco, D. S. (2024, septiembre 27). <em>¿Qué son los Virtual Threads?</em> <a href="https://www.apuntesdejava.com/2024/09/que-son-los-virtual-threads.html">Apuntesdejava.com</a>.</li>
    <li><em>O que é Java Virtual Threads</em>. (s/f). <a href="https://ikenet.com.br/glossario/o-que-e-java-virtual-threads/">Portal Ikenet</a>.</li>
    <li>Thread, 1. 1qué E. S. (s/f). <em>1 HILOS (THREADS) EN JAVA</em>. <a href="https://www.infor.uva.es/~fdiaz/sd/doc/hilos">Uva.es</a>.</li>
    <li>Torres, J. A. J. (2024, mayo 2). <em>Virtual Threads en Quarkus</em>. <a href="https://adictosaltrabajo.com/2024/05/02/virtual-threads-en-quarkus/">Adictos al trabajo</a>.</li>
    <li><em>Virtual Threads: Hebras virtuales ligeras</em>. (s/f). <a href="https://www.altia.es/es/sobre-altia/actualidad/noticias/virtual-threads">Altia.es</a>.</li>
    <li>Yoandy. (2025, marzo 21). <em>Virtual Threads ahora más escalables, el pinning ha sido resuelto</em>. <a href="https://sacavix.substack.com/p/virtual-threads-ahora-mas-escalables">SACAViX’s Substack</a>.</li>
  </ul>




