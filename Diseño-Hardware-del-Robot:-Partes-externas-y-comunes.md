En este apartado de la wiki vamos a cubrir los diferentes apartados y decisiones de diseño que hemos tomado para nuestro robot. Hablaremos acerca de:

* Bocetos iniciales
* Partes externas utilizadas en el diseño
* Partes comunes a ambos robots

## Primeros bocetos

Ahora que ya tenemos claro como van a ser nuestros robots de combate es hora de ponerse manos a la obra! así que por un momento dejamos de lado el ingeniero que llevamos dentro e intentamos sacar a relucir nuestra cara más artística para plasmar las ideas que nos van surgiendo en forma de boceto. Nuestra idea no es sacar el diseño final de golpe, lo que buscamos es plasmar mas o menos la línea que va a seguir la estructura principal 


Tras una tarde de dibujar y mucho borrar estos son los bocetos que más nos gustaron de todos los que hicimos:

<a href="url"><img src="https://github.com/chuismiguel/Mecatronica-Proyecto/blob/98ed77605a2f33b0191cbd261f4a29e702115992/bocetos/robot1.png" align="left" height="200" width="200"></a>
<a href="url"><img src="https://github.com/chuismiguel/Mecatronica-Proyecto/blob/98ed77605a2f33b0191cbd261f4a29e702115992/bocetos/robot2.png" align="left" height="200" width="200"></a>
<a href="url"><img src="https://github.com/chuismiguel/Mecatronica-Proyecto/blob/98ed77605a2f33b0191cbd261f4a29e702115992/bocetos/robot3.png" align="top" height="200" width="200"></a>


<a href="url"><img src="https://github.com/chuismiguel/Mecatronica-Proyecto/blob/98ed77605a2f33b0191cbd261f4a29e702115992/bocetos/robot4.png" align="left" height="200" width="200"></a>
<a href="url"><img src="https://github.com/chuismiguel/Mecatronica-Proyecto/blob/98ed77605a2f33b0191cbd261f4a29e702115992/bocetos/robot5.png" align="top" height="200" width="200"></a>
<a href="url"><img src="https://github.com/chuismiguel/Mecatronica-Proyecto/blob/98ed77605a2f33b0191cbd261f4a29e702115992/bocetos/robot6.png" align="left" height="200" width="200"></a>

De todos los diseños que hicimos, los que más nos gustaron fueron el primer diseño y el tercero. la estructura del cuerpo será mas o menos y variaremos el morro, el robot que va a llevar el morro más angular, representará a scorpion que, por otro lado el robot con el robot redondeado nos encajaba mas con el diseño de sub zer


Comenzemos hablando acerca de las decisiones de diseño que hemos tomado para crear nuestros robots. Debido a la posibilidad de poder trabajar constantemente utilizando una impresora 3D gracias a uno de los miembros del proyecto, hemos decidido que el diseño será impreso en su totalidad. Para ello, deberemos generar una serie de partes que serán comunes a ambos robots, maneras de integrar los componentes electrónicos que hemos visto previamente en el cuerpo del robot e integrar una serie de principios mecánicos para poder crear y manejar las armas.

# Partes externas utilizadas en el diseño

Tenemos un punto te partida, así que lo siguiente será a hablar de los modelos que hemos obtenido externamente. Tener un modelo 3D de los motores, controladores, sensores, baterías etcétera que vamos a utilizar es muy importante: Si las medidas son reales, **podemos importarlos en FreeCAD y diseñar sobre ellos**, ya que dichas proporciones se mantendrán a la hora de imprimir la pieza.

Para obtener estas piezas hemos utilizado [GrabCAD](https://grabcad.com/library), un sitio web que permite buscar modelos en 3D de miles de objetos y descargarlos para importarlos en programas de diseño. Nos hemos centrado en los ficheros **.step**, que son bastante detallados. En las siguientes fotos vemos algunos de los diseños escogidos, aunque se verán mucho mejor cuando veamos las piezas del diseño en particular.

![Capture](https://user-images.githubusercontent.com/78983070/199846252-acb7e5d3-1256-499e-81a5-72416ff10ac4.JPG)
![GA12-N20 Motor 3](https://user-images.githubusercontent.com/78983070/199846274-4b3913f6-6888-49f2-9627-fc1f056c7295.JPG)
![INTERRUPTOR BASCULANTE](https://user-images.githubusercontent.com/78983070/199846323-4a61d776-232a-4572-bb50-ba7b95205e9f.PNG)

Hemos conseguido encontar modelos para:

* [Motores](https://grabcad.com/library/ga12-n20-motor-1)
* [Controlador de motores](https://grabcad.com/library/l298n-16)
* [Sensores de contacto](https://grabcad.com/library/ky-031-1)
* [Interruptor de encendido](https://grabcad.com/library/interruptor-basculante-wanshfa-1)
* [Arduino](https://grabcad.com/library/arduino-nano-ch430g-1)
* [Módulo Bluetooth](https://grabcad.com/library/hc-05-bluetooth-module-4)

# Partes comunes a ambos robots

En este apartado vamos a ver las partes que serán comunes a ambos robots y que hemos tenido que diseñar en FreeCAD.

## Ruedas

Las ruedas las hemos realizado utilizando el sketcher de FreeCAD, creando dos circunferencias concénctricas y utilizando restricciones angulares y líneas de apoyo para crear las líneas que asemejan los radios de la llanta.

![Screenshot from 2022-10-24 10-58-17](https://user-images.githubusercontent.com/78983070/199846950-ce3d3334-9212-4ef9-8360-20f80418df46.png)

Para realizar el acople con el motor, hemos cogido el modelo que hemos visto antes y hemos realizado una operación booleana de corte a la pieza ya extruida:

![Screenshot from 2022-10-24 11-03-51](https://user-images.githubusercontent.com/78983070/199847124-3804e7ca-b94f-4b0c-ac7f-738cf7b13a30.png)

Para realizar el zócalo donde irá puesto el neumático hemos creado un anillo exterior y hemos realizado una operación de resta:

![Screenshot from 2022-10-24 11-13-25](https://user-images.githubusercontent.com/78983070/199847218-2d265e67-a4b3-4895-a19f-85edd7de3337.png)

Obteniendo de esta forma el siguiente resultado final:

![Screenshot from 2022-10-24 11-16-05](https://user-images.githubusercontent.com/78983070/199847250-6b297ea0-11f6-4f1b-90c8-2754203effee.png)

Para realizar el neumático, hemos creado de igual manera otro cilindro exterior que se ajuste a la llanta. La idea es imprimir el neumático utilizando filamento flexible para poder tener más agarre a la hora de mover el coche:

![Screenshot from 2022-11-03 23-38-48](https://user-images.githubusercontent.com/78983070/199847752-8c475153-b23c-418e-b8b3-6fc9d474315d.png)

El resultado final impreso, con un motor ajustado a ella, es el siguiente:

![WhatsApp Image 2022-11-03 at 11 37 19 PM](https://user-images.githubusercontent.com/78983070/199847807-54826e22-e52d-4200-94ae-e45d364de780.jpeg)

## Batería

La batería era una pieza para la que no conseguimos encontrar un modelo coherente, así que decidimos que la mejor idea era diseñar una nosotros mismos que se ajustara a las dimensiones de la batería que compramos. Utilizando los sketches de Freecad, creamos el cubo de las dimensiones adecuadas:

![Screenshot from 2022-11-03 23-41-31](https://user-images.githubusercontent.com/78983070/199848070-dfe72981-1530-4a71-a2f4-bcd4805af54b.png)

Y lo extruimos:

![Screenshot from 2022-11-03 23-41-53](https://user-images.githubusercontent.com/78983070/199848212-06d59483-2ce6-4158-be64-ef4f6caff843.png)

La batería tenía en uno de sus extremos una pequeña protuberancia por la que salen los cables, así que decidimos incluirla en el diseño para que a la hora de construir un soporte dentro del robot podamos sacar los cables para realizar las conexiones eléctricas:

![Screenshot from 2022-11-03 23-43-28](https://user-images.githubusercontent.com/78983070/199848870-66f6848c-8ffa-4793-936c-9926edf4aaa6.png)

Que extruida nos daba el siguiente resultado:

![Screenshot from 2022-11-03 23-43-03](https://user-images.githubusercontent.com/78983070/199848944-04a7d760-ee27-4337-a2e1-b03f92637084.png)

## Soportes para las piezas dentro del cuerpo del robot

Más adelante comentaremos los diseños individuales de los robots, pero como ambos tienen los mismos componentes electrónicos, decidimos diseñar unos soportes para cada pieza y poder distribuirlos a lo largo del cuerpo del robot.

### Soporte Controlador de Motores:

Basándonos siempre en el modelo 3D que conseguimos, creamos un soporte para poder anclar los agujeros M3 de las cuatro esquinas de la placa a una base sólida:

![Screenshot from 2022-11-03 23-46-46](https://user-images.githubusercontent.com/78983070/199849461-b5936609-2139-4b7e-8789-efef1a50f613.png)

Extruyéndolo unos pocos milímetros para poder insertar la tornillería adecuada, queda de la siguiente forma, ya con la pieza encima:

![Screenshot from 2022-11-03 23-47-40](https://user-images.githubusercontent.com/78983070/199849803-501a75aa-a3dc-4ee1-9c7b-0bf19347c412.png)

### Soporte Arduino Nano

El soporte del Arduino es muy similar al del controlador de motores, utilizamos los agujeros (en este caso M2) que tiene la placa para anclarlos al suelo del robot de una manera muy similar:

![Screenshot from 2022-11-03 23-51-08](https://user-images.githubusercontent.com/78983070/199849969-ff4f24f6-2eab-42ec-a50b-792f4e8f45ef.png)

![Screenshot from 2022-11-03 23-51-58](https://user-images.githubusercontent.com/78983070/199850067-fee1851f-0a2a-45ff-aade-1314012e6084.png)

### Huecos para los motores

Los motores son algo más complicados. Necesitan estar correctamente fijos para evitar que, al mover la rueda, se muevan ellos también y molesten el movimiento de nuestro robot. Para ello, cerca a las paredes del robot donde se encuentran las ruedas, hemos decidido cercar el motor con tres paredes. Vamos a ver el ejemplo para el motor izquierdo, pero utilizando la simetría de eje hemos simplemente replicado el sketch en el lado derecho.

Partimos del motor colocado exactamente en la posición que queremos que se mantenga fijo. Primero, levantamos dos paredes que vayan a ras del motor para que lo mantengan sujeto por los lados:

![Screenshot from 2022-11-03 23-57-17](https://user-images.githubusercontent.com/78983070/199850708-0c303ba7-dfbf-4aad-bdc5-f07802b16724.png)

Que extruidas quedan de la siguiente manera:

![Screenshot from 2022-11-03 23-57-45](https://user-images.githubusercontent.com/78983070/199850762-c962bc6e-bd72-4f03-b52a-85425fbb8cff.png)

Hemos conseguido que el motor esté fijo lateralmente, pero aún puede oscilar hacia adelante y hacia atrás una vez tenga la rueda acoplada. Para ello, vamos a levantar una tercera pared en la parte trasera del motor. Con esta pared es importante tener cuidado ya que, si la hacemos de la misma altura que las anteriores, ¡nos será imposible introducir el motor en el hueco! Vamos a realizarla de una altura más baja:

![Screenshot from 2022-11-04 00-00-10](https://user-images.githubusercontent.com/78983070/199851047-62834cdc-1fea-4095-821d-04616adf43c8.png)

![Screenshot from 2022-11-04 00-00-34](https://user-images.githubusercontent.com/78983070/199851088-5d80fc69-0453-4dad-913d-6109272992c5.png)

Para asegurarnos de que el motor entra correctamente en el hueco, vamos a aplanar la arista que justo toca el cuerpo del motor para que al deslizarlo diagonalmente para introducirlo tengamos ese margen que nos permita colocarlo correctamente:

![Screenshot from 2022-11-04 00-01-25](https://user-images.githubusercontent.com/78983070/199851204-20f3edeb-e6df-48b7-9ce9-692c3829ff26.png)

Incluyendo las paredes del robot, el motor queda fijo de la siguiente manera:

![Screenshot from 2022-11-04 00-02-20](https://user-images.githubusercontent.com/78983070/199851292-5b6886fd-7697-4eb5-90d8-508bcda03475.png)

También vemos así su acople correspondiente a la rueda.

### Interruptor y hueco

Obviamente el robot tiene que tener una manera de encenderse y apagarse. Usaremos unos interruptores basculantes simples que tenía por casa para controlar esto. Las medidas de este interruptor las hemos encontrado en su ficha de datos en la página donde los compré. Simplemente, realizamos en la pared del robot un sketch con dichas medidas, con algo más de holgura para asegurarnos de que entra correctamente:

![Screenshot from 2022-11-04 00-06-31](https://user-images.githubusercontent.com/78983070/199851763-1a864f24-7183-4220-8d42-9d94e206a0e2.png)

Extruimos dicha pieza y la intersectamos con el cuerpo para crear el agujero:

![Screenshot from 2022-11-04 00-07-15](https://user-images.githubusercontent.com/78983070/199851814-75feb064-8f38-436d-b9ab-422c432a3f5e.png)

Una vez creado, colocamos el modelo que hemos encontrado sobre el agujero para comprobar que el ajuste es correcto:

![Screenshot from 2022-11-04 00-07-56](https://user-images.githubusercontent.com/78983070/199851917-dba6bd75-93bd-4cf6-923a-69490a9e8676.png)

Dando un resultado estéticamente muy satisfactorio:

![Screenshot from 2022-11-04 00-08-23](https://user-images.githubusercontent.com/78983070/199851962-e0aa9100-d337-48a6-8d03-8ad11757da09.png)


### Soporte para los sensores de contacto:

Necesitamos también que los sensores de contacto queden fijados al cuerpo del robot. Hablaremos de por qué los hemos diseñado de esta manera cuando veamos el por qué del diseño hardware para conseguir las funcionalidades del robot. Simplemente, hemos tomado las medidas de nuestro sensor y las hemos plasmado en un sketch:

![Screenshot from 2022-11-04 00-11-59](https://user-images.githubusercontent.com/78983070/199852284-479b4368-e33f-4416-8407-6eb46f1d8c7e.png)

La idea es introducir el sensor en el pequeño de los dos rectángulos, ya que al extruir se formará el siguiente hueco:

![Screenshot from 2022-11-04 00-12-39](https://user-images.githubusercontent.com/78983070/199852366-f422ab5a-a01c-47b1-be32-b1b5f5a8e790.png)

### Hueco para la batería

Como la batería es el elemento que más pesa hemos decidido que lo mejor es situarla centrada para que se mantenga el centro de gravedad centrado. Aprovechando dicha posición, el hueco donde vamos a introducir la batería también servirá de soporte a la tapa superior del robot, aportando así más puntos de apoyo a la hora de cerrarlo. Primero, creamos un sketch bordeando la batería de manera similar a lo que hemos hecho con los sensores de contacto, dejando hueco para los cables:

![Screenshot from 2022-11-04 00-16-52](https://user-images.githubusercontent.com/78983070/199852811-e59565a0-058f-4df4-b208-77b8d3efa53d.png)

Y lo extruimos el mismo tamaño en altura que el tamaño de las paredes del robot:

![Screenshot from 2022-11-04 00-17-27](https://user-images.githubusercontent.com/78983070/199852875-49471386-6a64-4d5f-80f5-e4e97e9ca686.png)

Más adelante veremos su función de apoyo cuando veamos el cuerpo del robot.

