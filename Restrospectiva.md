# Restrospectiva

## Video Presentación Final
**Opción 1**
[Ver video en Sharepoint](https://uniandes.sharepoint.com/sites/ProyectoFinalLuisSolierCarlosPena/Documentos%20compartidos/Forms/AllItems.aspx?id=%2Fsites%2FProyectoFinalLuisSolierCarlosPena%2FDocumentos%20compartidos%2FPresentacionFinal%2Emp4&parent=%2Fsites%2FProyectoFinalLuisSolierCarlosPena%2FDocumentos%20compartidos)


**Opcion 2**
[Descargar archivo video ](https://github.com/MISW-4101-Practicas/MISW4101-202111-Grupo47/blob/main/Resources/resultados/presentacionFinalProyecto.zip)



## Retrospectiva Individual Luis
### Dejar de hacer (Drop)
* Integrar todos lo componentes a ultimo momento.
### Por agregar para mejorar (Add) 
* Planificar tareas con una semana de anticipación.
### Mantener (Keep)
* Comunicación efectiva.
* Reuniones semanales.
* Cumplir los compromisos pactados.
### Por mejorar lo que se hace (Improve)
* Mejorar distribución de tareas.
* Planificar en base a la complejidad.

## Retrospectiva Individual Felipe

### Dejar de hacer (Drop)
* Planear al inicio de semana
* Hacer las preparaciones técnicas y de ambiente durante el sprint
### Por agregar para mejorar (Add) 
* Agregar en la planeación las fases de la implementación (Contemplar la integración) 
* Refinar el proceso de definir alcance antes del sprint
* Mejorar la distribución de tareas
### Mantener (Keep)
* Comunicación eficiente
* buenas practicas de desarrollo
* Reuniones recurrentes
### Por mejorar lo que se hace (Improve)
* Revisar los criterios de aceptación de nuestras historias de usuario
* Mejorar visibilidad de lo logrado y lo faltante
* Planeación por estimación en cuanto a complejidad


## Retrospectiva Grupal 
### Dejar de hacer (Drop)
* Planear al inicio de semana, se debería hacer al final de la semana anterior.
* no planear la preparación técnica, dado el contexto si se debe tener en cuenta.
### Por agregar para mejorar (Add) 
* Agregar en la planeación las fases de la implementación (Contemplar la integración como parte de cada sprint) 
* Refinar el proceso de definir alcance antes del sprint
* Distribuir mejor las tareas para evitar el retrabajo en cada sprint
### Mantener (Keep)
* Comunicación eficiente.
* buenas prácticas de desarrollo.
* Reuniones recurrentes.
* La actitud y compromiso por parte de los dos para lograr las metas.
### Por mejorar lo que se hace (Improve)
* Revisar los criterios de aceptación de nuestras historias de usuario
* Mejorar visibilidad de lo logrado y lo faltante
* Planeación por estimación en cuanto a complejidad
* Contemplar la realimentación de diseño en la  planeación antes de la implementación.


## Plan de Mejora
En general podemos destacar que nuestro trabajo como equipo y para lograr las metas fue bastante bueno, ambos tenemos experiencia en proyectos de desarrollo y se evidenció en la consecución de los objetivos alcanzados en cada semana. Sin embargo, el plan de mejora lo diseñamos pensando en dos aspectos importantes:
* Mitigar riesgos asociados a poca disponibilidad en horario que tenemos para ejecutar cada iteración semanal.
* Mejorar la visibilidad del estado actual vs el esperado para que el alcance sea mas aterrizado a lo propuesto.

El plan de mejora consiste en hacer una ceremonia de planeación la semana anterior de la de ejecución para:
* Definir como vamos a desarrollar los objetivos establecidos para cada entrega semanal
* Definir el tiempo y complejidad que se evidencia en cada HU, para estimar el tiempo total requerido para lograr los objetivos completos
* Identificar los escenarios que no están explícitos y aumentan la complejidad, es decir todo lo que requiere integración, manejo de excepciones, funcionalidad trasversal a cada historia como dependencias a otras clases o servicios 
* Definir el tiempo requerido en adquirir conocimiento técnico para cada entrega la cual aumenta el tiempo necesario para lograr el sprint
* Aumentar y refinar los diseños del sistema, lo cual nos permite medir complejidad y dependencias.

## Análisis del Proyecto
Esta sección contiene las conclusiones obtenidas con respecto al uso de cada técnica o metodología aplicada con relación a prácticas ágiles vistas en el curso.
#### KATA y Pair Programming
Aplicamos esta práctica de generación de pruebas con semáforo e implementación posterior al diseño de cada prueba en la primera semana de desarrollo. Fue una actividad que nos permitió crecer en dos aspectos:
* Conocimiento entre los integrantes del equipo:
> * Nos permitió conocer el estilo de cada uno para desarrollar e implementar componentes de SW
> * Conocimos capacidades y formas de entender/resolver los retos que se presentaron en cada escenario para desarrollar la lógica correspondiente.
> * Permite identificar y lograr un mejor desarrollo en las situaciones donde alguno de los dos tenia menor experiencia con respecto a la tecnología utilizada.
> * Incrementa la confianza entre el equipo de desarrollo  y el consenso entre los acuerdos de las partes. 
> * Reduce considerablemente el tiempo invertido en impedimentos encontrados. 
* Aplicación de la práctica:
> * se evidenció que las clases implementadas durante la KATA tuvieron una mejor robustez, porque permitió identificar más escenarios que aportaron mayor valor y reducción de la probabilidad de fallos. De lo anterior, estas clases fueron extendidas en cuanto a funcionalidad más no en modificación por errores encontrados.
> * La implementación mediante un KATA toma mayor tiempo que las otras estrategias utilizadas. Sin embargo, se agrega mucho valor en iteraciones posteriores ya que su estabilidad implicó menor tiempo en ajustes o corrección de errores.

La siguiente imagen es el resultado obtenido de commits para la sesión de KATA en una HU.
![](https://github.com/MISW-4101-Practicas/MISW4101-202111-Grupo47/blob/main/Resources/resultados/KATA.PNG)

#### TDD

En cuanto al uso de TDD en escenarios reales concluimos lo siguiente:
* Aplicar TDD correctamente requiere una curva de aprendizaje y disciplina para lograr la misma naturalidad al implementar que en desarrollo tradicional.
* Permite identificar y cubrir mayor número de escenarios (happy path y extensiones) que al desarrollar de forma tradicional. Se evidencia en un menor grado de modificación.
* Aumenta la confianza en la calidad del software desarrollado.
* Una buena aplicación de TDD requiere una buena cantidad de tiempo para identificar escenarios que aporten valor.
* Permite identificar escenarios para refinar y mejorar la calidad del código. 
* TDD nos genera un feedback temprano de nuestro diseño, permite aplicar mejoras para futuras iteraciones.

#### Generación Datos Aleatorios
En cuanto a la generación de datos aleatorios para realizar pruebas unitarias llegamos a las siguientes conclusiones:
* Reduce el tiempo de preparación de data necesaria para crear e implementar los escenarios de prueba.
* Pudimos apreciar que la generación de datos aleatorios incremento el tiempo de ejecución de las pruebas (Persistencia en base de datos por cada escenario de prueba ejecutado).
* No es útil en escenarios donde la respuesta esperada esta estrictamente condicionada a la entrada (inmutabilidad del método).
* Incrementa la complejidad del desarrollo, ya que requiere conocer nuevas tecnologías.
* Incrementa el tiempo de desarrollo por que en muchos casos hay que integrar la base de datos.

#### Integración Continua
Con respecto al flujo de integración continua llegamos a las siguientes conclusiones:
* Requiere identificar claramente el flujo de trabajo y que sea respetado por todos los desarrolladores.
* Reduce el tiempo de detección de errores.
* Define reglas para poder integrar el código y tener un código estable en la rama principal.
* Es una herramienta invaluable para apoyar los procesos agiles en un proyecto.
* Conocer en tiempo real el estado de salud del software, es decir la cantidad de cobertura existente.
* Apoya el proceso de despliegue automatizado, ya que siempre se posee un código estable.
* El tiempo requerido para generar un artefacto utilizando integración continua es menor al tiempo que se necesitaría sin integración continua. 

#### Flujos de trabajo
Las conclusiones obtenidas con respecto al flujo de trabajo son las siguiente:
* Ayuda a definir las etapas por las pasara el desarrollo para obtener un producto funcional.
* Permite aumentar la sincronía entre un área de desarrollo.
* Permite trabajo paralelo, ya que cada desarrollador puede tener un copia local y realizar los cambios necesarios sin afectar el ambiente de otro.
* Requiera socializar el flujo de trabajo existente, para obtener resultados positivos.
* Permite reducir errores humanos causados por la integración de funcionalidades en la rama principal.

### Resultados Proyecto

#### Resultados Jenkins
Del tablero obtenido en jenkins podemos concluir lo siguiente:

* Se evidencia el uso de la metodología KATA y la de técnica de pair programming.
> * http://157.253.238.75:8080/jenkins-misovirtual/job/MISW4101-202111-Grupo47/39/
* Se evidencia claramente el uso de los flujos de trabajo en cada semana, en este caso al usar gitflow notamos que la cantidad de commit incremento debido a que creamos una rama develop donde se fue almacenando las funcionalidades, hasta llegar a generar un release y posteriormente realizar el merge en la rama principal.
> * Es importante del buen uso de gitflow por que si se generan varias ramas release simultáneas existe la posibilidad de generar conflictos en la rama principal. 
> * http://157.253.238.75:8080/jenkins-misovirtual/job/MISW4101-202111-Grupo47/189/
* Debido a que no teníamos integración continua se introdujeron errores en la rama principal.
> * De aquí concluimos que integración continua nos brinda un enorme ventaja en realizar pruebas tempranas del código.
> * http://157.253.238.75:8080/jenkins-misovirtual/job/MISW4101-202111-Grupo47/47/

#### Resultados Integración Continua
El uso del workflow en nuestro proyecto se destacaron las siguientes conclusiones:
* Aporto un mayor valor y feedback a nuestras integraciones de funcionalidades.
* Permite generar una mayor conciencia de las implicaciones de subir código sin probar o sin ejecutar pruebas manualmente. Esto hace que los desarrolladores inviertan tiempo asegurando la calidad y no esperando a que se genere un reporte negativo por no probar.
* Una buena implementación de la integración continua requiere un tiempo de maduración, el contexto genera varios escenarios que se van dando con el tiempo.

De los resultados de los actions:
* Algunos escenarios implementados con workflow de GIT no permitieron lograr el grado de precisión que queriamos. Por ejemplo, disparar el action solamente con un PR aprobado en la rama develop; creación de una rama release tomando un commit específico de la rama develop.
* No hay una documentación centralizada de construir workflows, lo que tomo más tiempo para implementar lo deseado.
* Se evidencia la reducción de tiempo en tareas manuales y procedimentales sobre el repositorio. Los desarrolladores claramente van a invertir tiempo en tareas que si lo requieren y el resto puede aportar valor al ágilismo mediante automatización 

En cuanto a nuestro workflow de IC:
* No se presentaron build breaks por parte de nosotros, los registrados fueron los procesos de maduración del IC más no de nuestro código.
* Nos falto tiempo para incrementar su alcance, maduración extensión. 

#### Resultados de las pruebas e Integración

Las siguientes imágenes son el reporte de cubrimiento de nuestras pruebas. Se decide mostrar ambos estados porque fue el resultado de el cubrimiento antes de la integración y despúes de esta. 
**Antes integración**
![](https://github.com/MISW-4101-Practicas/MISW4101-202111-Grupo47/blob/main/Resources/resultados/antesIntegracion.PNG)

**Luego integración**
![](https://github.com/MISW-4101-Practicas/MISW4101-202111-Grupo47/blob/main/Resources/resultados/luegoIntegracion.PNG)

De los resultados obtenidos concluimos:
* La integración afecto las pruebas ya que se hizo control de errores, gestión de nuevos objetos de ejecución para una integración transparente que afecto el cubrimiento en los adaptadores.
* Los escenarios TDD para la integración son más complejos, podría mejorarse con los escenarios e2e
* se evidencia que el proyecto tiene una lógica robusta por el porcentaje logrado de cubrimiento.
* utilizar TDD nos permitió tener una mayor cobertura del código, sin necesidad de haber diseñado tareas específicas de mantenimiento y covertura.
* la cobertura nos permitió respetar el diseño y las responsabilidades únicas.
* Las pruebas ayudan a entender las responsabilidades y capas, lo que permite una mejor capacidad de mantener bajo el acoplamiento.
* si la covertura es baja o solamente en algunas clases, significa que hay exceso de acoplamiento y eso afecta la capacidad de modificar y extender nuestro sistema. A largo plazo es más tedioso el mantenimiento.
* La covertura nos indica en tiempo real la salud de nuestro proyecto. Permite tomar acciones tempranas para evitar afectaciones de diseño.

