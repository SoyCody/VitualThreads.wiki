<p align="center">
  <img src="https://github.com/user-attachments/assets/04ff0454-6ae3-43cf-a9f4-2adfe43aff47" alt="Logo UTPL" width="200"/>
</p>
<h1 align="center">Programacion Avanzada</h1>
<h1 align="center">Trabajo de Investigacion</h1>

  <h1>Virtual Threads en Java</h1>

  <p>Los Virtual Threads en Java son una innovación que permite manejar una gran cantidad de tareas concurrentes de forma eficiente y ligera, superando las limitaciones de los hilos tradicionales o <em>platform threads</em> (hilos del sistema operativo).</p>

  <div class="section">
    <h2>Explicación general de los Virtual Threads</h2>
    <p>Un Virtual Thread es un hilo ligero gestionado por la JVM y no está mapeado 1 a 1 con un hilo del sistema operativo, a diferencia de los platform threads tradicionales que sí lo están. La JVM orquesta la ejecución de estos hilos virtuales mediante un mecanismo de <strong>mount</strong> y <strong>unmount</strong> sobre los hilos de plataforma, llamados <em>carrier threads</em>. Cuando un virtual thread realiza una operación bloqueante (como I/O), se desmonta del carrier thread para liberar ese hilo de plataforma y permitir que otro virtual thread se ejecute. Internamente, la gestión se apoya en un <code>ForkJoinPool</code> que distribuye los virtual threads entre los carrier threads disponibles, lo que permite crear y manejar miles o millones de hilos virtuales sin saturar los recursos del sistema.</p>
  </div>

  <div class="section">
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
  </div>

  <div class="section">
    <h2>Cambios o extensiones para crear y gestionar virtual threads</h2>
    <p>- La JVM ha extendido su scheduler para soportar la creación y gestión de virtual threads, permitiendo que se creen rápidamente y se gestionen con bajo <em>overhead</em> de memoria.</p>
    <p>- Se introdujo el concepto de <strong>Scoped Values</strong> para adaptar funcionalidades como <code>ThreadLocal</code> a este nuevo modelo de concurrencia.</p>
    <p>- El modelo de programación sigue siendo similar al de los hilos tradicionales, facilitando la adopción, pero con mejoras en la eficiencia y escalabilidad.</p>
  </div>

  <div class="section">
    <h2>Structured Concurrency (concurrencia estructurada)</h2>
    <p>La concurrencia estructurada es una propuesta para organizar la ejecución concurrente de manera jerárquica y controlada, facilitando la gestión y el manejo de errores en programas concurrentes. En el contexto de virtual threads, structured concurrency permite agrupar virtual threads y manejar su ciclo de vida de forma coherente, mejorando la legibilidad y robustez del código concurrente.</p>
  </div>

  <div class="section">
    <h2>Ventajas y desventajas de los Virtual Threads</h2>
    <h3>Ventajas:</h3>
    <ul>
      <li><strong>Escalabilidad masiva:</strong> Permiten manejar millones de hilos simultáneos sin saturar los recursos del sistema operativo.</li>
      <li><strong>Reducción de overhead:</strong> Creación y gestión de hilos mucho más rápida y ligera que los platform threads tradicionales.</li>
      <li><strong>Mejor manejo de bloqueos:</strong> Al desmontar virtual threads en operaciones bloqueantes, se optimiza el uso de carrier threads y se mejora el rendimiento en aplicaciones I/O intensivas.</li>
      <li><strong>Simplicidad:</strong> Se puede usar la misma API de hilos tradicional, facilitando su adopción.</li>
    </ul>
    <h3>Desventajas:</h3>
    <ul>
      <li><strong>No optimizado para tareas de CPU intensivas:</strong> Cuando los virtual threads ejecutan procesos largos de CPU, se necesitan más carrier threads, lo que puede limitar la escalabilidad.</li>
      <li><strong>Complejidad en debugging y profiling:</strong> Al ser gestionados internamente por la JVM, puede ser más complejo rastrear problemas en la concurrencia.</li>
      <li><strong>Dependencia de la JVM:</strong> Actualmente es una característica específica de Java (aunque otros lenguajes están explorando ideas similares), lo que limita su uso fuera de este ecosistema.</li>
    </ul>
  </div>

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
    <p><!-- Aquí puedes insertar tu propia opinión --> </p>
  </div>

</body>
</html>




