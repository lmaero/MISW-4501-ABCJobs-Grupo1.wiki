# Flujo de trabajo GitFlow Modificado con Cobertura de Código y Despliegue

En nuestro equipo, seguimos un flujo de trabajo basado en GitFlow con algunas modificaciones para asegurar una gestión eficiente del desarrollo, la verificación de calidad y el despliegue de software. A continuación, describiremos los pasos clave de nuestro proceso:

1. Ramas Principales:

main: La rama main contiene el código en producción y es altamente estable.
develop: La rama develop es la rama de integración, que refleja la última versión de desarrollo estable.

2. Ramas de Características (Features):

Utilizamos ramas de características que siguen el formato HU/feature-name. Aquí, HU representa una Historia de Usuario o característica específica que se está implementando.

Cada desarrollador crea una rama de característica basada en develop para trabajar en una tarea específica.

3. Desarrollo de Características:

Los desarrolladores implementan las características en sus ramas de características y realizan commits periódicos en esas ramas.
Es crucial mantener un enfoque en la modularidad y escribir pruebas unitarias para garantizar la calidad del código.

4. Verificación de Cobertura de Código:

Antes de solicitar la fusión en develop, los desarrolladores deben asegurarse de que la cobertura de código sea suficiente.
Usamos herramientas de pruebas y cobertura de código para medir y garantizar que nuestras pruebas cubran un porcentaje mínimo del código.
La cobertura de código adecuada es un requisito para la revisión de solicitud de fusión (pull request).

5. Pull Request:

Cuando una característica se completa y se asegura de que la cobertura de código sea satisfactoria, se crea una solicitud de fusión (pull request) para fusionar la rama de característica en develop.
Otras personas del equipo revisan el código y las pruebas.
La solicitud de fusión solo se aprueba si la cobertura de código es suficiente y si no se han introducido errores.

6. Fusión y Despliegue:

Una vez aprobada la solicitud de fusión, la rama de características se fusiona en develop.
Las integraciones frecuentes en develop garantizan una alta estabilidad y facilitan la detección temprana de conflictos.
Cuando develop alcanza un estado de desarrollo deseado, se fusiona en main, lo que inicia un proceso de despliegue a producción.

7. Despliegue en Producción:

El proceso de despliegue a producción implica la promoción de la rama develop a main.
El despliegue se realiza de manera controlada y monitoreada para garantizar una transición sin problemas a la versión en producción.

Este flujo de trabajo modificado basado en GitFlow asegura que nuestras características sean desarrolladas y probadas de manera efectiva, con un enfoque en la calidad del código. La verificación de cobertura de código y la revisión de solicitudes garantizan que nuestro código sea confiable antes de ser desplegado en producción.

![image](https://github.com/lmaero/MISW-4501-ABCJobs-Grupo1/assets/60992168/874e569c-3715-4ff6-912a-c50f11d053f6)
