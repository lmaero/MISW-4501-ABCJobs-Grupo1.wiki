# Resultados

### Objetivo del experimento

El experimento consistió en medir el tiempo de respuesta promedio a una evaluación desde México, Colombia y Chile, buscando que la latencia sea inferior a 300ms desde cualquiera de las ubicaciones.

### Instancia de AWS EC2 Medium 

<img width="1006" alt="Screen Shot 2023-09-24 at 11 27 28" src="https://github.com/lmaero/MISW-4501-ABCJobs-Grupo1/assets/98667174/43a49d19-cf6d-4df0-914c-0aef583f1baf">


### Configuración de entrada de puerto 80 para el API Gateway

<img width="1016" alt="Screen Shot 2023-09-24 at 11 28 14" src="https://github.com/lmaero/MISW-4501-ABCJobs-Grupo1/assets/98667174/fd2428f2-c886-485b-8cd5-da43285364df">

### Contenedores desplegados en la instancia de EC2

<img width="1395" alt="Screen Shot 2023-09-24 at 11 27 03" src="https://github.com/lmaero/MISW-4501-ABCJobs-Grupo1/assets/98667174/c21c7802-a4b3-49cc-8ace-68609263207f">


### Pruebas desde México

La primera prueba desde México dio como resultado un tiempo de 94ms de respuesta.
<img width="1306" alt="Intento 1-94ms" src="https://github.com/lmaero/MISW-4501-ABCJobs-Grupo1/assets/98667174/5332d9fb-6e55-47e3-88f7-d44f57ee33ea">

La segunda prueba desde México dio como resultado un tiempo de 174ms de respuesta.
<img width="1303" alt="Intento 2-174ms" src="https://github.com/lmaero/MISW-4501-ABCJobs-Grupo1/assets/98667174/9d104824-0126-4b13-99c4-9ecee3579cd8">

La tercera prueba desde México dio como resultado un tiempo de 100ms de respuesta.
<img width="1303" alt="Intento 3-100ms" src="https://github.com/lmaero/MISW-4501-ABCJobs-Grupo1/assets/98667174/d0f65659-ecee-4b32-ae6e-0ea3065f263a">


Las pruebas desde México tomaron un promedio de 122ms.




### Pruebas desde Colombia

La primera prueba desde Colombia dio como resultado un tiempo de 209ms de respuesta.
![WhatsApp Image 2023-09-24 at 11 33 09 AM](https://github.com/lmaero/MISW-4501-ABCJobs-Grupo1/assets/60992168/8696cb8b-1e61-40f6-99d4-5aecf856f612)


La segunda prueba desde Colombia dio como resultado un tiempo de 203ms de respuesta.
![WhatsApp Image 2023-09-24 at 11 33 29 AM](https://github.com/lmaero/MISW-4501-ABCJobs-Grupo1/assets/60992168/ded77dc4-65c5-4ba5-a962-c5c7c029e978)


La tercera prueba desde Colombia dio como resultado un tiempo de 103ms de respuesta.
![WhatsApp Image 2023-09-24 at 11 33 43 AM](https://github.com/lmaero/MISW-4501-ABCJobs-Grupo1/assets/60992168/a1d39174-60fc-4d0a-b2ee-95dc3ad7e7e0)


Las pruebas desde Colombia tomaron un promedio de 171ms.

### Pruebas desde Chile

La primera prueba desde Chile dio como resultado un tiempo de 410ms de respuesta.

![Chile-1](https://github.com/lmaero/MISW-4501-ABCJobs-Grupo1/assets/98667174/4eba06ff-8213-40f6-a63b-bf6a6a5ede94)

La segunda prueba desde Chile dio como resultado un tiempo de 366ms de respuesta.
![Chile-2](https://github.com/lmaero/MISW-4501-ABCJobs-Grupo1/assets/98667174/fa68e019-ff3e-40db-8068-9c4337bb3bf2)


La tercera prueba desde Chile dio como resultado un tiempo de 175ms de respuesta.
![Chile-3](https://github.com/lmaero/MISW-4501-ABCJobs-Grupo1/assets/98667174/f68586fc-f540-4b73-9bae-51919efa3ab5)


Las pruebas desde Chile tomaron un promedio de 317ms.


### Conclusión del experimento

La hipótesis propuesta de tener una latencia inferior a 300ms desde cualquier ubicación donde se hiciera el requerimiento NO se cumplió desde Chile pero si se cumplió desde México y Colombia, por lo cual se deberán de tomar acciones para reducir la latencia desde Chile, algunas de las opciones para la reducción de la latencia son:

1. Utilizar hashes (índices) en la base de datos para poder tener un tiempo de búsqueda de la información más rápido.
2. Desplegar instancias de AWS más cercanas a Chile para agilizar su consulta (se propone Brasil como ubicación más cercana).

Por lo tanto, los estilos, tácticas y patrones propuestos en la arquitectura de la aplicación pueden ser considerados efectivos, puesto que la latencia no excede en gran proporción los 300ms propuestos, a pesar de que la zona de despliegue y la zona más lejana de la solicitud están distanciadas por aproximadamente 8.500 Km (Chile - EUA).