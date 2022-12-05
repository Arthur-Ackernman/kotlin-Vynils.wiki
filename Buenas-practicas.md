##  Memoria
Se usa el lint de adroid studio para revisar las sugerencias a nivel de memoria, refactorizacion de codigo, etc.
* Se realizan micro optimizaciones [ver micro optimizaciones](https://github.com/Arthur-Ackernman/kotlin-Vynils/wiki/Micro-optimizaciones)

## Evitar ANRs
Se implementan corutinas para realizar las peticiones a los endpoint para listar, albumes, detalle albumes, coleccionistas, detalle coleccionista,  artistas, detalle artistas, creacion de album y artista,  las cuales apoyan las siguientes estrategias para evitar ANRs. 
* Usar asincronia: Se hacen llamados asincronos al consumir los servicios de backend
* Background threads: Se usa un hilo secundario al hacer las peticiones al backen evitando bloqueos en el hilo principal por fallas en los llamados
* No usar el main thread: Se evita usar el hilo principal para tareas que requieran un costo alto en procesamiento.


![imagen](https://user-images.githubusercontent.com/98704646/205525647-d96e0321-37c9-45da-a042-5b9e8654ff3a.png)


## Mejorar accesibilidad
Se usa la opción de inspecconar código, y accesibily Scanner para implementar las sugerencias y mejorar la accesibilidad del app
* Adicionar atributo label elementos en el home
* Adicionar atributo hint a varios componentes


![imagen](https://user-images.githubusercontent.com/98704646/205525570-8eb19c4c-96e2-467a-b7fb-5d4c13bbf925.png)


* Adicionar atributo contentDescription a imagenes del home


![imagen](https://user-images.githubusercontent.com/98704646/205525521-55fb2694-9b67-446a-81b8-d1adf5f45b41.png)


* Corregir colores de titulos de los fragmentos para mantener el contrates minimo requerido


![imagen](https://user-images.githubusercontent.com/98704646/205525485-48ab4051-b6ff-48a9-b541-1300db98a875.png)

