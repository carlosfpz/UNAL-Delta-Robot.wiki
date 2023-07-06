<html>
<body>

<h1 align="center"> INTEGRACIÓN DE UN ROBOT DE ARQUITECTURA PARALELA TIPO DELTA A UN SISTEMA DE PRODUCCIÓN VIRTUALIZADO</h1>

<p align="center"> <strong> Trabajo realizado por: Carlos Francisco Pinto Zárate </strong> </p>
<p align="center"> <strong> Director: Pedro Fabián Cárdenas Herrera Ing. Ms. Dr. </strong> </p>
<p align="center"> <strong> Codirector: Victor Hugo Grisales Palacio Ing. Ph.D. </strong> </p>
<p align="center"> <strong> Trabajo de grado presentado como requisito parcial para optar al título de: Magíster en Automatización Industrial </strong> </p>
<p align="center"> <strong> Universidad Nacional de Colombia </strong> </p>
<p align="center"> <strong> Facultad de Ingeniería, Departamento de Ingeniería Eléctrica y Electrónica </strong> </p>
<p align="center"> <strong> Línea de Investigación: Automatización, control y mecatrónica </strong> </p>
<p align="center"> <strong> Bogotá, Colombia </strong> </p>
<p align="center"> <strong> 2023 </strong> </p>

***
<p align="justify"> 
El propósito de este trabajo final de maestría es diseñar, desarrollar, construir e integrar un prototipo de robot de arquitectura paralela tipo delta con un modelo de fábrica virtual de pick and place haciendo uso de un gemelo digital y funcionalidades ciberfísicas; el enfoque planteado contempla el desarrollo e implementación de una arquitectura de hardware y de software que comprenda los diferentes elementos mecatrónicos involucrados en un robot
delta para una aplicación industrial, partiendo de trabajos desarrollados previamente por estudiantes de la Universidad Nacional de Colombia. 
</p>

<p align="justify"> 
Para esto, se inicia con el desarrollo de un gemelo digital que permita comprobar movimientos, posibles colisiones y el espacio de trabajo del robot. Posteriormente, se procede a construir un prototipo de robot delta, se realizan rutinas de control y se implementan los modelos matemáticos de cinemática directa y cinemática inversa dentro del controlador físico del robot. Por último, haciendo uso de funcionalidades ciberfísicas, se integra el prototipo de robot delta construido, con un modelo de fábrica virtual de pick and place.
</p>

<p align="justify"> 
En este documento se presentan las bases matemáticas para poder desarrollar un robot delta de tres grados de libertad haciendo uso de tres actuadores rotacionales, las cuales son válidas para cualquier tamaño de robot, requiriendo la modificación de cuatro valores dimensionales; para su aplicación, demostración y entendimiento, se presenta paso a paso el desarrollo del robot, se realizan ejemplos prácticos de cinemática directa e inversa de manera numérica y gráfica. Para concluir, se describen los resultados obtenidos y las recomendaciones para realizar una aplicación de pick and place, integrando el prototipo de robot delta construido con un modelo de fábrica virtual haciendo uso de funcionalidades ciberfísicas.
</p>

***

<h3 align="center"> Fotos del desarrollo del prototipo </h3>

![](https://github.com/carlosfpz/UNAL-Delta-Robot/blob/main/Fotos/Nuevas/2022-2-2%20Home%20robot.png)

***

<h3 align="center"> Videos demostrativos del desarrollo del prototipo </h3>

[![UNAL Delta Robot - Prueba 1](https://img.youtube.com/vi/BmJoZr46KF0/0.jpg)](https://www.youtube.com/watch?v=BmJoZr46KF0 "UNAL Delta Robot - Nube de puntos con Matlab")

[![UNAL Delta Robot - Prueba 1](https://img.youtube.com/vi/bphvqA-ik4s/0.jpg)](https://www.youtube.com/watch?v=bphvqA-ik4s "UNAL Delta Robot - Prueba 1")

[![UNAL Delta Robot - Prueba 2](https://img.youtube.com/vi/h8qVDlYbM8U/0.jpg)](https://www.youtube.com/watch?v=h8qVDlYbM8U "UNAL Delta Robot - Prueba 2")

[![UNAL Delta Robot - Dibujo de puntos](https://img.youtube.com/vi/DG88HJ6wZWs/0.jpg)](https://www.youtube.com/watch?v=DG88HJ6wZWs "UNAL Delta Robot - Dibujo nube de puntos")

[![UNAL Delta Robot - Dibujo de cuadrado velocidad lenta](https://img.youtube.com/vi/eoansKyiHTk/0.jpg)](https://www.youtube.com/watch?v=eoansKyiHTk "UNAL Delta Robot - Dibujo de cuadrados concéntricos con velocidad lenta")

[![UNAL Delta Robot - Dibujo de cuadrado velocidad media](https://img.youtube.com/vi/72XcBUcUIQQ/0.jpg)](https://www.youtube.com/watch?v=72XcBUcUIQQ "UNAL Delta Robot - Dibujo de cuadrados concéntricos con velocidad media")

[![UNAL Delta Robot - Dibujo de cuadrado velocidad rápida](https://img.youtube.com/vi/ekjVIYUt76k/0.jpg)](https://www.youtube.com/watch?v=ekjVIYUt76k "UNAL Delta Robot - Dibujo de cuadrados concéntricos con velocidad rápida")

[![UNAL Delta Robot - Dibujo de cuadrado velocidad rápida](https://img.youtube.com/vi/ecBf3OzGkUA/0.jpg)](https://www.youtube.com/watch?v=ecBf3OzGkUA "UNAL Delta Robot - Sistemas ciberfísicos (Ejercicio 1)")

[![UNAL Delta Robot - Dibujo de cuadrado velocidad rápida](https://img.youtube.com/vi/WdXk9A-EFS8/0.jpg)](https://www.youtube.com/watch?v=WdXk9A-EFS8 "UNAL Delta Robot - Sistemas ciberfísicos (Ejercicio 2)")

</body>
</html>