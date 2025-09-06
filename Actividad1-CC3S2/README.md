# Actividad 1 – Introducción a DevOps y DevSecOps
**Nombre:** Yorklin Wilmer Lázaro Dionicio\
**Fecha:** 27/08/2025  
**Tiempo total invertido (hh:mm):** 06:30  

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
