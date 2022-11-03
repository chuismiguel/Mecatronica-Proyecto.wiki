En este apartado de la wiki vamos a cubrir los diferentes apartados y decisiones de diseño que hemos tomado para nuestro robot. Hablaremos acerca de:

* Partes externas utilizadas en el diseño
* Partes comunes a ambos robots
* Partes específicas
* Diseño Mecánico

Comenzemos hablando acerca de las decisiones de diseño que hemos tomado para crear nuestros robots. Debido a la posibilidad de poder trabajar constantemente utilizando una impresora 3D gracias a uno de los miembros del proyecto, hemos decidido que el diseño será impreso en su totalidad. Para ello, deberemos generar una serie de partes que serán comunes a ambos robots, maneras de integrar los componentes electrónicos que hemos visto previamente en el cuerpo del robot e integrar una serie de principios mecánicos para poder crear y manejar las armas.

# Partes externas utilizadas en el diseño

Primero vamos a hablar de los modelos que hemos obtenido externamente. Tener un modelo 3D de los motores, controladores, sensores, baterías etcétera que vamos a utilizar es muy importante: Si las medidas son reales, **podemos importarlos en FreeCAD y diseñar sobre ellos**, ya que dichas proporciones se mantendrán a la hora de imprimir la pieza.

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


