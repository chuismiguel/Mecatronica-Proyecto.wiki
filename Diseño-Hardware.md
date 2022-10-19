Como hemos visto en el apartado de preproyecto, nos hemos decidido a hacer dos robots de combate. En esta página veremos el hardware utilizado en los robots:

* Componentes electrónicos
* Funcionamiento Mecánico
* Diseño 3D

# Componentes electrónicos del robot
Vamos a ver los diferentes componentes que hemos utilizado para construir los dos robots. Estos componentes son compartidos por los dos robots para simplificar decisiones de diseño y para maximizar la igualdad a la hora de combatir

## Motores: GA12-N20

Los motores elegidos para los robots son los GA12-N20. Cada robot llevará 2 motores, uno controlando cada rueda. De esta manera, podremos controlar la dirección a la vez que la velocidad:

![image-removebg-preview](https://user-images.githubusercontent.com/78983070/196433690-08c3cab2-aa81-442e-974b-c6eb98033e3a.png)

### Par y voltaje elegidos.

De la mano con la [batería](https://github.com/chuismiguel/Mecatronica-Proyecto/wiki/Dise%C3%B1o-Hardware#bater%C3%ADa-betafpv-300mah-2s-lipo) que hemos utilizado, hemos elegido la versión de 6V. Para tener un buen par y poder mover el robot a velocidades decentes, hemos elegido la versión con 1000RPM.

## Batería: BETAFPV 300mAh 2S Lipo

Las baterías que hemos escogido son unas baterías típicas de coche radiocontrol. 
![image-removebg-preview (2)](https://user-images.githubusercontent.com/78983070/196434412-7b6837e4-a1b9-4c90-86a2-5db746a74255.png)

### 2S

2S significa _two shells_. En [este blog](https://blog.ampow.com/2s-vs-3s-lipo-battery-comparison-between-the-two/) se explica un poco la diferencia entre los tipos de baterías LIPO y sus diferencias. En resumen, una batería 2S tiene dos baterías de 3.7 V conectadas en serie, es decir, 7.4V.

### Miliamperios

La batería tiene 300MaH. Es una capacidad más que razonable para controlar un [Arduino](https://github.com/chuismiguel/Mecatronica-Proyecto/wiki/Dise%C3%B1o-Hardware#controlador-arduino-nano), [módulo bluetooth](https://github.com/chuismiguel/Mecatronica-Proyecto/wiki/Dise%C3%B1o-Hardware#comunicaci%C3%B3n-m%C3%B3dulo-bluetooth-hc-05) y los diferentes actuadores. Más tarde realizaremos algunas pruebas para comprobar la duración real de la batería.

# Servomotor: MG996R 360

Hemos elegido un servo MG996R. Estos servos son más grandes y fuertes que los [típicos SG90](https://tienda.bricogeek.com/servomotores/968-micro-servo-miniatura-sg90.html) y nos van a proporcionar más fuerza en las armas de nuestros robots. 

Hemos elegido este servo también porque, al ser un servo utilizado normalmente en las direcciones de los coches radiocontrol, funciona a 7.4V y podemos conectarlo directamente a la batería sin necesidad de regulador de corriente.

![image-removebg-preview (1)](https://user-images.githubusercontent.com/78983070/196433960-3495862c-9493-4700-8300-4af5047a7f8e.png)

# Regulador de corriente: UBEC

Nuestra batería proporciona 7.4V, que es ideal para el servo, pero como hemos visto en el [apartado de motores](https://github.com/chuismiguel/Mecatronica-Proyecto/wiki/Dise%C3%B1o-Hardware#motores-ga12-n20), ambos funcionan a 6V. El UBEC es un regulador de corriente utilizado en los coches radiocontrol que reduce su corriente de entrada a 5 o 6V, dependiendo de la preferencia del usuario. Nosotros lo pondremos a 6V y lo usaremos para regular la corriente que le llegue al [controlador de motores](https://github.com/chuismiguel/Mecatronica-Proyecto/wiki/Dise%C3%B1o-Hardware#controlador-de-motores-l298n)

# Controlador de Motores: L298N

Necesitamos utilizar un controlador de motores para poder comandar las velocidades necesarias a nuestros motores utilizando el [Arduino](https://github.com/chuismiguel/Mecatronica-Proyecto/wiki/Dise%C3%B1o-Hardware#controlador-arduino-nano). Hemos elegido el L298N, bastante común y barato.

![image-removebg-preview (3)](https://user-images.githubusercontent.com/78983070/196653675-4a83c761-1b28-4552-afb7-4ab771816dfe.png)

Una de las ventajas que tiene este controlador de motores es que tiene una salida a 5V, es decir, independientemente de la corriente de entrada que le pasemos (6V), uno de sus pines tendrá una salida a 5V que nos vendrá genial para dar potencia al arduino y al módulo bluetooth.

# Sensores de contacto KY031

Teníamos que tener alguna manera de detectar los contactos en el robot. Para ello, hemos utilizado los sensores de contacto KY-031. Estos sensores tienen un output analógico en función de la presión que sienten. Los podemos utilizar fácilmente con un Arduino. Veremos más detalle de ellos en el apartado de [software](https://github.com/chuismiguel/Mecatronica-Proyecto/wiki/Dise%C3%B1o-Software).

![image-removebg-preview (4)](https://user-images.githubusercontent.com/78983070/196656084-d083cc77-d11f-4f31-9022-8efcfe135111.png)

# Controlador: Arduino NANO

El controlador utilizado es un Arduino NANO. No deja de ser una placa Arduino UNO con menos capacidad de cómputo y más pequeñita. No necesitamos mucho más para analizar señales bluetooth y comandar unos motores. Lo hemos elegido principalmente por su tamaño para poder integrarlo fácilmente en el robot.

![image-removebg-preview (5)](https://user-images.githubusercontent.com/78983070/196656928-f76788e4-0020-4424-879f-8f30a203d5a0.png)

# Comunicación: Módulo Bluetooth HC-05

Finalmente, utilizaremos el módulo bluetooth HC-05 para poder comunicarnos con las aplicaciones del movil que desarrollaremos para el robot. Veremos más acerca de ellos cuando hablemos del [software](https://github.com/chuismiguel/Mecatronica-Proyecto/wiki/Dise%C3%B1o-Software).

![image-removebg-preview (6)](https://user-images.githubusercontent.com/78983070/196659489-6fa98b00-811c-416c-8bd8-bd8f9bd7de2e.png)

