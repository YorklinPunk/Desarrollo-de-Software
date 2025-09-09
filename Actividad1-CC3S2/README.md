# Actividad 1 – Introducción a DevOps y DevSecOps
**Nombre:** Yorklin Wilmer Lázaro Dionicio\
**Fecha:** 06/09/2025  
**Tiempo total invertido (hh:mm):** 03:30  

**Contexto del entorno:** Trabajo en Linux Pop-OS, uso navegador Brave para inspeccionar HTTP/TLS y draw.io para diagramas. No se incluira datos sensibles

## 4.1 DevOps vs. cascada tradicional (investigación + comparación)
### Modelo en cascada
El modelo en cascada es un enfoque de desarrollo de software secuencial y rígido. Cada fase (requisitos → diseño → implementación → pruebas → despliegue → mantenimiento) debe completarse antes de pasar a la siguiente. Esto da una sensación de control y documentación exhaustiva, pero también genera feedback tardío, poca flexibilidad para cambios y riesgos elevados cuando los problemas se descubren al final del ciclo. Fue muy utilizado en proyectos tradicionales de software, especialmente en entornos donde los cambios eran costosos o poco frecuentes.
### DevOps
DevOps es una cultura y conjunto de prácticas que integran desarrollo (Dev) y operaciones (Ops) para lograr entregas rápidas, seguras y continuas. Se apoya en la automatización, el uso de pequeños lotes de cambios y el feedback constante gracias a integración y despliegue continuo (CI/CD), monitoreo en tiempo real y pruebas automatizadas. En entornos como la nube, DevOps permite responder con agilidad a la demanda, reducir el riesgo de fallos masivos y mejorar la calidad mediante iteraciones cortas.

| Aspecto                | Cascada tradicional                          | DevOps                               |
|-------------------------|----------------------------------------------|---------------------------------------|
| **Flujo de trabajo**    | Secuencial, cada fase termina antes de pasar a la siguiente | Iterativo, cambios pequeños y continuos |
| **Feedback**            | Lento, se recibe al final del ciclo          | Rápido y continuo durante todo el proceso |
| **Velocidad de entrega**| Baja, lanzamientos grandes y poco frecuentes | Alta, despliegues frecuentes e incrementales |
| **Riesgo de fallos**    | Alto: problemas detectados tarde             | Bajo: errores aislados y fáciles de revertir |


**Imagen comparativa:**
![](imagenes/devops-vs-cascada.png)

DevOps acelera el desarrollo para la nube mediante ciclos cortos con retroalimentación continua, entrega en pequeños lotes, automatización integral y colaboración activa, reduciendo significativamente los riesgos y mejorando la calidad frente al modelo cascada tradicional.

En ciertos contextos, aplicar DevOps en su forma pura no es posible ni deseable. Por ejemplo, en el desarrollo de software que controla dispositivos médicos implantables (como marcapasos o bombas de insulina), cada modificación del código requiere pasar por un ciclo largo de pruebas clínicas, validaciones de seguridad y revisiones regulatorias muy estrictas.
En estos casos, un enfoque más parecido a cascada sigue siendo razonable porque:

El **cumplimiento normativo** exige una documentación exhaustiva y pruebas planificadas de principio a fin antes de que un producto pueda salir al mercado.

Existe un **fuerte acoplamiento con el hardware**, lo cual significa que un pequeño cambio en el software puede invalidar certificaciones del dispositivo completo y obligar a repetir ensayos de laboratorio o estudios clínicos.

Aquí, la prioridad no es la velocidad de entrega, sino **garantizar conformidad y seguridad**, aunque eso implique ciclos largos de lanzamiento.

## 4.2 Ciclo tradicional de dos pasos y silos (limitaciones y anti-patrones)

### Limitaciones edl ciclo "construcción -> operación"

**Grandes lotes de cambios:** En el ciclo tradicional, el código se desarrolla durante un largo periodo sin integración continua y se integra solo al final en grandes lotes. Acumulando los posibles errores y sean más difíciles de detectar y corregir a tiempo, esto genera retrasos y retrabajos. Además también colas de defectos que impactan la calidad y la rapidez de la entrega.

**Colas de defectos y retrasos en retroalimentación:** La integración manual y esporádica provoca que los errores se detecten tarde. Esto dificulta identificar qué cambio causó un fallo y alarga el tiempo de resolución (MTTR, Mean Time To Repair). Además, la falta de pruebas frecuentes ocasiona que los defectos se acerquen a producción sin ser detectados.

### Anti-patrones
**Throw over the wall (Lanzar por encima del muro):** Este anti-patrón ocurre cuando el equipo de desarrollo entrega el software a operaciones sin colaboración ni comunicación continua. Esto produce una desconexión entre desarrollo y operación, dificultando la resolución rápida de incidentes, alargando el MTTR y provocando retrabajos por malentendidos y falta de pruebas conjuntas.

**Seguridad como auditoría tardía:** En este antipatrón, la seguridad se considera solo al final del ciclo, en auditorías o revisiones tardías. Esto agrava incidentes porque vulnerabilidades críticas se detectan tarde, incrementando riesgos, generando fallos repetitivos y prolongando tiempos de reparación o mitigación.

## 4.3 Principios y beneficios de DevOps (CI/CD, automatización, colaboración; Agile como precursor)

DevOps es un enfoque que integra desarrollo y operaciones para mejorar la entrega continua de software mediante automatización, colaboración y ciclos de retroalimentación rápidos. Sus pilares fundamentales incluyen la **Integración Continua (CI) y la Entrega Continua (CD)**, que permiten integrar y desplegar cambios frecuentes y de bajo riesgo, validados mediante pruebas automatizadas cercanas al código.

La **automatización** reduce errores humanos y acelera tareas repetitivas, mientras que la **colaboración interfuncional** mejora la coordinación entre equipos, promoviendo una cultura de responsabilidad compartida sobre la calidad y el rendimiento del sistema.

DevOps encuentra sus raíces en metodologías ágiles, que introdujeron prácticas como reuniones diarias o retrospectivas. Estas instancias facilitan la toma de decisiones en el pipeline (por ejemplo, qué cambios promover o bloquear), fortaleciendo la alineación entre objetivos de negocio, desarrollo y operación.

En conjunto, DevOps mejora la velocidad, estabilidad y previsibilidad de los ciclos de entrega, fomentando entornos más adaptables y eficientes.

### Validez y recolección del indicador sin herramientas pagas

El indicador puede obtenerse sin herramientas comerciales, utilizando metadatos de Pull Requests (como la hora de aprobación o merge) y registros locales de despliegue (como logs del sistema). Mediante scripts simples en Bash o Python es posible cruzar esta información, calcular el tiempo entre ambos eventos y evaluar así la eficiencia del proceso de integración y colaboración Dev-Ops.

## 4.4 Evolución a DevSecOps (seguridad desde el inicio: SAST/DAST; cambio cultural)

La evolución hacia DevSecOps surge como una respuesta natural al ritmo acelerado de despliegue de DevOps, integrando la seguridad desde el inicio del ciclo de vida del software. Mientras que en los modelos tradicionales la seguridad se aplicaba al final, con DevSecOps se incorporan prácticas como análisis de vulnerabilidades, pruebas de penetración y revisiones de código de manera continua y automatizada dentro del pipeline de CI/CD. La automatización y el uso de herramientas de escaneo permiten detectar y corregir riesgos tempranamente, reduciendo fallos en producción. Además, fomenta la colaboración entre desarrolladores y equipos de seguridad mediante la capacitación en codificación segura y la creación de entornos de prueba que simulan ataques, logrando aplicaciones más seguras sin frenar la velocidad de entrega.

- ### Diferencia SAST y DAST en el pipeline

    - SAST (Static Application Security Testing): análisis estático del código, se ejecuta de manera temprana en el pipeline (fase de desarrollo y build) para detectar vulnerabilidades antes de compilar o desplegar.

    - DAST (Dynamic Application Security Testing): análisis dinámico sobre la aplicación en ejecución (fase de pruebas y staging), simulando ataques externos para encontrar fallos de seguridad en tiempo real.

- ### Gate mínimo de seguridad con umbrales

    - Bloqueo automático si se detecta cualquier hallazgo crítico en componentes expuestos al público (ej: APIs, endpoints).

    - Exigir al menos 80% de cobertura en pruebas de seguridad automatizadas (incluyendo SAST y DAST) para permitir promoción a producción.

- ### Política de excepción con caducidad y responsable

    - Se puede aceptar una excepción solo si existe un ticket asociado con:

        - Fecha límite para corrección (ej: 30 días).

        - Responsable asignado (propietario del componente).

        - Plan de remediación documentado.
        Si no se cumple, la excepción caduca automáticamente y vuelve a bloquear el pipeline.

- ### Evitar el "teatro de seguridad"
    El riesgo está en cumplir un checklist sin realmente reducir vulnerabilidades. Para medir eficacia se pueden usar señales concretas:

    - Disminución de hallazgos repetidos: si un mismo tipo de vulnerabilidad aparece una y otra vez, no se está aprendiendo; la reducción demuestra madurez.

    - Reducción en tiempo medio de remediación (MTTR) de vulnerabilidades: medir cuánto se tarda en corregir desde la detección hasta el fix aplicado.
        Ambos indicadores se pueden seguir con métricas en el pipeline o dashboards de seguridad.

## 4.5 CI/CD y estrategias de despliegue (sandbox, canary, azul/verde)
![](imagenes/pipeline_canary.png)

Para un microservicio crítico como autenticación, la estrategia más adecuada es el canary deployment, ya que permite liberar una nueva versión de manera progresiva hacia un pequeño porcentaje de usuarios, observando su comportamiento y métricas clave antes de escalar al 100%. Esto minimiza el riesgo de interrupciones masivas en un servicio esencial y facilita la detección temprana de regresiones.

| Riesgo                          | Mitigación                                                                 |
|---------------------------------|----------------------------------------------------------------------------|
| Regresión funcional              | Validación de contratos y pruebas automatizadas antes de promover           |
| Costo operativo del doble despliegue | Establecer límites de tiempo de convivencia y automatizar rollback           |
| Manejo de sesiones               | Uso de *session draining* y compatibilidad de esquemas en bases de datos    |


### KPI y umbral

- KPI primario: tasa de errores 5xx.
- Umbral: ≤ 1% en una ventana de observación de 15 minutos.
- Si se supera el umbral, se aborta la promoción y se hace rollback automático.

Incluso si el KPI técnico (errores, latencia) se mantiene dentro de límites, es posible que caigan métricas de producto como la tasa de conversión. Por eso ambos tipos de métricas deben coexistir en el gate: las métricas técnicas aseguran la salud del sistema, mientras que las métricas de negocio aseguran la experiencia y valor para el usuario. Una versión “sana” pero con menos usuarios completando un login exitoso sigue siendo un fracaso en términos de producto.


## 4.6 Fundamentos prácticos sin comandos (evidencia mínima)

### 1.HTTP - contrato observable
**Hallazgos:**

**Método:** POST

**Código de estado:** 200 OK
El uso del método POST y el código 200 OK que es un código de estado HTTP que indica que una solicitud ha sido procesada y recibida correctamente por el servidor
- **Cabeceras clave:**

    - Content-Type: text/plain;charset=UTF-8

    - Referrer: https://github.com/YorklinPunk/Desarrollo-de-Software/tree/main

- **Interpretación:**
    - **Content-Type** define el formato del contenido. Esto influye en el rendimiento porque los clientes (navegador, APIs) saben cómo procesar la respuesta sin conversiones extra.

    - **Referrer**   es clave para trazabilidad/diagnóstico, ya que muestra desde qué página se originó la petición. Esto permite auditar flujo de navegación y posibles problemas de seguridad (por ejemplo, filtración de URLs internas).
    
    ![](imagenes/http-evidencia.png)

### 2. DNS - nombres y TTL
Tipo de registro: A
TTL: 300 segundos
- El TTL indica cuánto tiempo los resolvers almacenan en caché la respuesta.

- Un TTL bajo acelera los cambios (ej. migrar IP, rollback rápido), pero genera más consultas a los servidores DNS.

- Un TTL alto mejora el rendimiento de las consultas repetidas, pero retrasa la propagación de cambios

### 3. TLS - seguridad en tránsito
**CN:** github.com
**SAN:** github.com
**Vigencia:** Desde 04-02-25 hasta 05-02-26
**Emisora:** Sectigo ECC Domain Validation Secure Server CA (Sectigo Limited)

![](imagenes/tls-cert.png)

