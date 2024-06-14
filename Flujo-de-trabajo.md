## Repositorio
|Nombre                  |Url                                                               |Propósito |
|------------------------|------------------------------------------------------------------|----------|
|Cuentas Claras          | https://github.com/MISW-4101-Practicas/MISW4101-202111-Grupo47   | Llevar la cuenta de los gastos compartidos que realizan grupos de viajeros en actividades como eventos, paseos, paquetes turísticos, alimentación, y otros en general, con el propósito de distribuir los gastos de manera equitativa entre todos los que participaron en la actividad|

## Flujo de trabajo semana 05
### Ramas
|Nombre de rama                     |Propósito                                                                        |
|-----------------------------------|---------------------------------------------------------------------------------|
|HU017-listar-actividades           | Listar actividades que se encuentran registrados en el sistema cuentas claras.  |
|HU014-generar-reporte-gasto        | Reporte de gastos realizados por cada viajero dentro de una actividad.          |
|HU015-reporte-compensacion         | Reporte de compensación donde se indica el importe que cada viajero debe retribuir, si sus gastos fueron menores al gasto equitativo calculado. |

### Acuerdos
|Acción                                                           |Quien            |Cuando |Dónde |
|-----------------------------------------------------------------|-----------------|-------|------|
|Definición casos de pruebas       |Felipe Peña      |Semana 05 |rama de funcionalidad |
|Implementación de lógica para cumplir casos de pruebas |Luis Solier      |Semana 05       |rama de funcionalidad |
|Revisión de pull request enviados a rama **main** |Felipe Peña      |Semana 05       |rama de funcionalidad |

## Flujo de trabajo semana 06
### Ramas
|Nombre de rama                     |Propósito                                                                        |
|-----------------------------------|---------------------------------------------------------------------------------|
|HU006-agregar-viajero              | Funcionalidad para crear un viajero.  |
|HU001-crear-actividad              | Funcionalidad para crear una actividad.          |
|HU011-crear-gasto                  | Funcionalidad para crear un gasto asociado a la actividad. |
|HU002-consultar-actividad          | Funcionalidad para consultar una actividad|
|HU010-asociar-viajero-actividad    | Funcionalidad para asociar viajero a actividad|

### Acuerdos
|Acción                                                           |Quien            |Cuando |Dónde |
|-----------------------------------------------------------------|-----------------|-------|------|
|Definición casos de pruebas        |Felipe Peña      |Semana 06 |HU001-crear-actividad, HU011-crear-gasto, HU010-asociar-viajero-actividad |
|Definición casos de pruebas        |Luis Solier      |Semana 06 |HU006-agregar-viajero, Hu002-consultar-actividad  |
|Implementación de lógica para cumplir casos de pruebas |Felipe Peña      |Semana 06       |HU001-crear-actividad, HU011-crear-gasto, HU010-asociar-viajero-actividad |
|Implementación de lógica para cumplir casos de pruebas |Luis Solier      |Semana 06       |HU006-agregar-viajero, Hu002-consultar-actividad |
|Revisión de pull request enviados a rama **develop** |Felipe Peña      |Semana 06       |HU006-agregar-viajero, Hu002-consultar-actividad |
|Revisión de pull request enviados a rama **develop** |Luis Solier      |Semana 06       |HU001-crear-actividad, HU011-crear-gasto, HU010-asociar-viajero-actividad |

## Flujo de trabajo semana 07
### Ramas
|Nombre de rama                     |Propósito                                                                                   |
|-----------------------------------|--------------------------------------------------------------------------------------------|
|creacion-ic                        | Agregar funcionalidades utilizando pipeline de integración continua y creación de release  |
|adaptador-reportes                 | Integrar lógica con vistas para mostrar los reportes de consolidación de gastos y compensación.          |
|integracion-vista-actividad        | Integrar lógica con vistas para gestionar las actividades, gastos y viajeros. |

### Acuerdos
|Acción                                                           |Quien            |Cuando |Dónde |
|-----------------------------------------------------------------|-----------------|-------|------|
|Definición de pipeline de integración continua                   |Felipe Peña      |Semana 07 |creacion-ic |
|Implementar adaptador para integrar la capa lógica con la capa vista y mostrar los reportes de gastos consolidados y gastos de compensacion  |Luis Solier      |Semana 07 |adaptador-reportes  |
|Implementar adaptador para integrar la capa lógica con la capa vista y poder realizar las acciones de gestion de actividad, gestion de gasto y gestion de viajero.  |Felipe Peña      |Semana 07       |integracion-vista-actividad |
|Revisión de pares del pipeline de integración continua |Luis Solier      |Semana 07       |creacion-ic |
|Revisión de pares para adaptador de reportes |Felipe Peña      |Semana 07       |adaptador-reportes |
|Revisión de pares para adaptador de gestión de actividad, gastos y viajero  |Luis Solier      |Semana 07       |integracion-vista-actividad |

