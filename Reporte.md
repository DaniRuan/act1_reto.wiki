Proyecto: actividad 1 reto

En esta actividad se busca crear una figura que se mueva conforme se presionen las teclas a,s,w,d y cuando lleguea los bordes de la pantalla cambie el color del fondo.

**Explicación**

Primero declare un objeto "figura1" de tipo Figura que será la clase que definiré más abajo. Posteriormente, declare la función void setup() necesaria para que funcione el programa en el cual se declaro el tamano de los pixeles que tendrá la ventana de la simulación (680x680) y los parámetros que tendrá el objeto que se moverá.
Después con la función draw() tipo void se declara el fondo de la simulación al empezar y manda a llamar a las dos funciones necesarias para que el objeto se mueva y se muestre.

![image](https://user-images.githubusercontent.com/93226207/156811168-760299f0-f0ce-4343-8493-dafb251c685a.png)

Ya creando la clase Figura, se declaran los atributos que tendrá
junto con la declaración del constructor en el que se ingresan los parámetros: 
- posición en el plano x, y.
- la velocidad en x y y.
- y el color que no dejará rastro de la figura cuando se mueva.

![image](https://user-images.githubusercontent.com/93226207/156814751-7bea3862-fac9-45b6-b507-dbb1473d4029.png)


se crean las dos funciones que se llamaron anteriormente, en display() se declara los parámetros del rectángulo y en que lugar de la pantalla aparecerá.
En la función move() empieza las condiciones al presionar las teclas AWSD:
Cuando se presiona cada una de las teclas, a la posición de la figura se le suma o resta (respectivamente) la velocidad que se declaró; esto se cumple siempre y cuando no sobrepase los bordes (width & height)

![image](https://user-images.githubusercontent.com/93226207/156814942-df2538b7-8997-4c41-a447-3c295f991e36.png)


Finalmente, se declara las condiciones de que pasa si la figura llega a cierta posición de la pantalla (bordes), se declararon las variables a.b,c que son los parámetros de colores RGB que tendrá la función background en cada condición, esos parámetros cambian en cada condición y al final de las condiciones se usa la función background con los parámetros de la última condición ejecutada para que se mantenga el último color que se ejecuto dependiendo de la tecla. 
- si llega al borde derecho cambia a rosa y la figura reaparece un poco antes del borde.
- si llega al borde izquierdo cambia a morado y la figura reaparece un poco después del borde.
- si llega al borde superior cambia a amarillo y reaparece un poco más abajo.
- si llega al borde inferior cambia a café y reaparece un poco más arriba.

![image](https://user-images.githubusercontent.com/93226207/156813329-b3909c95-8ad6-40b2-bbf7-3602d130c49a.png)

**Conclusiones**

Afortunadamente se logró el objetivo de la actividad y a continuación se mostrará un link con el video demostrativo del programa.

https://drive.google.com/file/d/1aCwwM4mYu9FOXpr4DB3vwPO2RMNOwq8s/view?usp=sharing
