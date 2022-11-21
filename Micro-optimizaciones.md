# Micro-optimizaciones

A continuación se listan las micro optimizaciones que se realizaron sobre el codigo de la aplicacion Vynils

### Creacion de objetos en ciclo

En el metodo getAlbums(), al tomar la respuesta de endpoint y recorrer esta respuesta, se estaba creando usando un objeto temporal dentro del ciclo  para recibir los datos y despues asignarlos al objeto Album, se modifica creando el objeto antes del ciclo como se ve en la siguiente imagen. 

![imagen](https://user-images.githubusercontent.com/98704646/202936868-389a2592-55a4-43f9-addd-1480655be4db.png)

Para el caso de getCollectors(), sucede algo similar en este caso dentro del ciclo se estaban creando dos objetos que se usaban para enviar el objeto a la lista que devuelve la función, aparte del cambio comentado en el punto anterior, se elimina la variable collector para enviar directamente el objeto como parametro y adicionarlo a la lista

![imagen](https://user-images.githubusercontent.com/98704646/202937046-9164363b-ae72-4408-b398-901d1c687f33.png)

### Composicion de layout

Se estaba usando un LinearLayout dentro de un constraintLayout, para alinear unos elementos pero, esto genera mayor carga a la hora de renderizar los componentes, el cambio que se implementa es dejar solo el constraintLayout y usar sus atributos para disponer los elementos en la interface evitando esa carga adicional. este ajuste se realiza en el recurso album_item.xml, artist_item.xml y collector_item.xml

![imagen](https://user-images.githubusercontent.com/98704646/202938608-27c5833b-35e1-411b-9cca-953097c4cb53.png)

Mejorar sobrecarga al pintar elementos

<img width="362" alt="image" src="https://user-images.githubusercontent.com/98715201/202945831-0a16970d-fd20-49f1-b8d7-1850820b979b.png">
<img width="359" alt="image" src="https://user-images.githubusercontent.com/98715201/202952768-b7a7aaa0-2671-479f-98f2-2ee486fa50e1.png">

Se retira el loading y se modifica el codigo para que la imagen sea la que muestre el mismo. 

![imagen](https://user-images.githubusercontent.com/98704646/202947387-718b52bc-0a3d-4261-968f-b5b486262295.png)


### Retirar import sin usar
Se hace un barrido por las diferentes archivos y se remueven los import de paquetes o librerias que no se esten usando. 

![imagen](https://user-images.githubusercontent.com/98704646/202944726-94beeb23-877e-4f23-9f0e-98eca2b2534c.png)

![imagen](https://user-images.githubusercontent.com/98704646/202944759-35bb5c4c-f7c7-4d62-a778-e72695ef2eca.png)