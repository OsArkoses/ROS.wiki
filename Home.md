# Introducción
ROS es una plataforma software de código abierto que proporciona una colección de herramientas, bibliotecas y convenciones que tienen como objetivo simplificar la tarea de crear un comportamiento robusto y complejo en una amplia variedad de plataformas robóticas, implementado en ambientes comerciales e investigación.  La primera versión de ROS se asociada a una distribución de Linux, concretamente a una versión de Ubuntu, en cambio la segunda versión de ROS puede ser instalada en Windows 10, a nivel de programación se emplean dos lenguajes C++ y Python. El presente taller tiene como objetivo proporcionar a los participantes los recursos y conocimientos necesarios para iniciar en proyectos de robótica con arquitectura distribuida, implementando ROS para el desarrollo de software complejo, eficiente y robusto.


# Recursos Importantes
* Máquina virtual configurada:
https://unahedu-my.sharepoint.com/:u:/g/personal/oghernandez_unah_edu_hn/EUjjaobfrFJMmPzPji3fq5oBXG1W4mXmhAr3sGj2xB4v5Q?e=FPfFnP

* Presentación:
https://docs.google.com/presentation/d/19ywEAVcxpGZKIkhZIIxZSNQP6BpxL0AvIk9_zjiHVIc/edit?usp=sharing


# Objetivos
## Objetivo General
* Proporcionar una visión completa del alcance y aplicaciones de ROS como plataforma de software para robótica.
## Objetivos Específicos
* Facilitar a los participantes las áreas de aplicación de ROS, así como su disponibilidad en la programación de la mayoría de los robots existentes. 
* Lograr que los participantes comprendan los principales elementos involucrados en ROS, mediante la creación, programación y comunicación de nodos.

# Conocimientos previos
Para poder asistir al taller, los participantes deben tener los siguientes conocimientos previos:
1.	Conocimiento básico sistema Linux
a.	Comandos principales (gestión de carpetas, archivos, gestión de permisos)
b.	Instalación de paquetes
2.	Conocimientos básicos de Python
a.	Nota: El taller se desarrollará con Python, sin embargo, existe la flexibilidad de incorporación de participantes que tengan conocimiento en lenguajes de programación: Java o C++.


# Implicaciones futuras 
1.	ROS es el estándar actual en el área de la robótica esencial para temas de investigación y saber utilizarlo es una habilidad importante para acceder a cualquier puesto laboral relacionado con la robótica.
2.	Muchos robots personalizados comparten espacios de trabajo con personas, se han creado nuevos empleos, mejorando la calidad de vida, robots ayudando en la medicina, industria, entre otras áreas. Con los avances en el procesamiento y manejo de la información, inteligencia artificial, hardware asequible, esto permite que la robótica sea un tema académico y prioritario en la formación de los nuevos profesionales. 


# Conceptos importantes

## Nodo Maestro:
* Nodo principal de la arquitectura ROS, es el primero que se debe ejecutar, el maestro será donde se registran los nodos y donde acuden a buscar a otros nodos.
* El maestro queda a la escucha hasta que otro nodo se inicia.
* Cuando se inicia un nodo cualquiera, se registra en el nodo maestro indicando toda la información que puede resultar útil para el resto de nodos.
* El enfoque de ROS consiste en facilitar la comunicación entre nodos, ejemplo: en el  software de control de un robot recibiremos información de múltiples sensores, aplicaremos un control y enviaremos información a los actuadores.

## Nodes
Son los procesos que realizan las distintas tareas necesarias para nuestro robot, como por ejemplo leer información de un sensor de distancias laser o enviar una referencia de velocidad a una rueda de nuestro robot.

## Parameter Server
El servidor de parámetros permite el almacenamiento de valores en base a una clave de forma centralizada y común a todos los nodos. El “Parameter Server” utiliza YAML como leguaje de marcado.

## Messages
Los nodos se comunican entre ellos pasándose mensajes. Un mensaje es simplemente la definición de una estructura de datos para modelar la información que compartirá. La descripción se guarda en un archivo .msg.

## Topics
Una de las formas de comunicarse entre nodos es mediante “Topics”. Un Topic es el nombre que recibe el canal de comunicación. Los nodos pueden publicar o suscribirse a un Topic, normalmente suele ser una arquitectura 1 publica N suscriben.

## Service
Los servicios son la otra forma que tiene ROS de comunicar entre nodos. Pero en los servicios el nodo puede enviar una petición y recibir una respuesta.



# Comandos Principales



<table>
<tr><td><b>Comando</b></td><td><b>Descripción</b></td></tr>
<tr><td> printenv | grep ROS  </td><td>  Ver variables de entorno ROS   </td></tr>
<tr><td>source devel/setup.bash 
cd ~/catkin_ws/src
  </td><td>   Definir el espacio de trabajo de ROS, ubicados en la carpeta catkin_ws  </td></tr>
<tr><td> catkin_create_pkg package_name std_msgs rospy roscpp  </td><td>   Creación de paquete con las dependencias requeridas  </td></tr>
<tr><td>rostopic list   </td><td>Lista de tópicos activos     </td></tr>
<tr><td>catkin_make   </td><td>Construir un espacio de trabajo catkin y obtener el archivo de configuración     </td></tr>
<tr><td>rostopic echo topic_name   </td><td>Imprimir información del tópico     </td></tr>
<tr><td>rostopic pub <topic_name> <message_type> <value>

rostopic pub -1 /turtle1/cmd_vel geometry_msgs/Twist -- '[2.0, 0.0, 0.0]' '[0.0, 0.0, 1.8]'   </td><td>Publicar en topic     </td></tr>
</table>


# Código Base

## Publisher

`#! /usr/bin/env python`

`import rospy`

`from std_msgs.msg import Int32 `

`rospy.init_node('topic_publisher')`

`pub = rospy.Publisher('/counter', Int32, queue_size=1)`
`rate = rospy.Rate(2)`

  `count = Int32()`

     `count.data = 0`

     `while not rospy.is_shutdown():`

     ``pub.publish(count)`

     `count.data += 1`

     `rate.sleep()`





## Suscritor

`#! /usr/bin/env python`

`import rospy`

`from std_msgs.msg import Int32 `


`def callback(msg): `

     `print msg.data`


`rospy.init_node('topic_subscriber')`

`sub = rospy.Subscriber('counter', Int32, callback)`

`rospy.spin()`


## Launch

`<launch>`

     `<node pkg="pkg1" type="simple_topic_publisher.py" name="counter"  output="screen"></node>`

`</launch>`











# Prácticas

## Práctica No. 1: Hola Mundo
1.	Terminal 1: Ejecutar el nodo maestro

`roscore`

2.	Terminal 2: Ejecutar la simulación de ejemplo

`rosrun turtlesim turtlesim_node`


3.	Terminal 3: Ejecutar nodo para controlar la tortuga mediante el teclado

`rosrun turtlesim turtle_teleop_key`


4.	Terminal 4: Ver nodos y tópicos

`rosrun rqt_graph rqt_graph`













## Práctica No. 2: Publicador

1.	Crear un nuevo paquete con dependencias std_msgs y rospy

`cd src`

`catkin_create_pkg practica2 std_msgs rospy`

`cd practica2/src`


2.	Crear nodo publicador.py, con el siguiente código

`#! /usr/bin/env python`


`import rospy`

`from std_msgs.msg import Int32 `


`rospy.init_node('topic_publisher')`

`pub = rospy.Publisher('/counter', Int32, queue_size=1)`

`rate = rospy.Rate(2)`

`count = Int32()`

`count.data = 0`


`while not rospy.is_shutdown(): `

  `pub.publish(count)`

  `count.data += 1`

  `rate.sleep()`


3.	Dar permisos de ejecución al nodo

`sudo chmod +x publicador.py`


4.	Ejecutar el nodo directamente

`rosrun practica2 publicador.py`


5.	Terminal 2: Ver información del topic

`rostopic echo /counter`


Resultado esperado:
 
6.	Definir el launch
•	Crear la carpeta de launch en el paquete
•	Crear el archivo publicador.launch con el contenido:
`<launch>`


   `<node pkg="practica2" type="publisher.py" name="counter"  output="screen">`


   `</node>`


`</launch>`



7.	Ejecutar el launch

`roslaunch practica2 publicador.launch`



## Práctica No. 3: Suscriptor
 
1.	Crear un nuevo paquete con dependencias std_msgs y rospy

`cd src`

`catkin_create_pkg practica3 std_msgs rospy`

`cd pkg_suscriptor/src`


2.	Crear nodo suscriptor.py, con el siguiente código

`#! /usr/bin/env python`

`import rospy`

`from std_msgs.msg import Int32 `


`def callback(msg): `

  `print msg.data`


`rospy.init_node('topic_subscriber')`

`sub = rospy.Subscriber('counter', Int32, callback)`

`rospy.spin()`


3.	Dar permisos de ejecución al nodo

`sudo chmod +x suscriptor.py`


4.	Ejecutar el nodo directamente

`rosrun practica3 suscriptor.py`



5.	Definir el launch
•	Crear la carpeta de launch en el paquete
•	Crear el archivo suscriptor.launch con el contenido:

`<launch>`


   `<node pkg="practica3" type="suscriptor.py" name="counter"  output="screen">`


   `</node>`


`</launch>`



6.	Ejecutar el launch

`roslaunch practica3 suscriptor.launch`
















## Práctica No. 4:  Mover robot Mira con un publicador

1.	Iniciar todos los servicios de Gazebo

`roslaunch gazebo_ros empty_world.launch`


2.	Agregar objeto al ambiente gazebo


`roslaunch my_mira_description start_mira_with_controllers.launch `


3.	Ver lista de tópicos


`rostopic list`



4.	Publicar valor en un  topic

`rostopic pub /mira/roll_joint_position_controller/command std_msgs/Float64 "data: 0.2"`

 
 
 
# Práctica No. 4.1:  Asignación

Crear tres nodos en ROS publicador para los siguientes tópicos:
* Modificar el valor del tópico: /mira/roll_joint_position_controller/command en 0.2
* Modificar el valor del tópico: /mira/pitch_joint_position_controller/command en 0.2
* Modificar el valor del tópico: /mira/yaw_joint_position_controller/command en 0.2

Para esta asignación es importante conocer:

1.	Información del nodo

`rostopic info /<Nodo>`

`rostopic info /mira/roll_joint_position_controller/command`



2.	Información del mensaje

`rosmsg show <message>`

`rosmsg show std_msgs/Int32`


Ejemplo Twist:

1.	Ver información
 
2.	Definir el tipo de datos

`from geometry_msgs.msg import Twist`

`move_circle = Twist()`

`move_circle.linear.x = 0.2`

`move_circle.angular.z = 0.2`

3.	Publicar información

`my_pub = rospy.Publisher('/cmd_vel', Twist, queue_size=1)`

`my_pub.publish(move_circle)`


# Práctica No. 5: Mover robot Jaco

Terminal 1:

`roslaunch jaco_on_table jaco_on_table_gazebo_controlled.launch`

Terminal 2:

`roslaunch jaco_on_table_moveit jaco_on_table_moveit.launch`

Terminal 3:

`roslaunch jaco_on_table_moveit jaco_on_table_rviz.launch`

 
 


