# Segundo examen parcial- Automatización y control de procesos
### Integrantes: Juan David Cárdenas Rincón, Ángel David Gómez Sánchez, Nicolás José Gonzales
# Definición del proceso
La empresa Jugos Sabana Centro S.A desea automatizar su línea de producción, específicamente el proceso de embotellamiento (envasado y sellado), proceso del cual todo se está realizando de forma manual. Actualmente, los operarios reciben el jugo de naranja pasteurizado y refrigerado en un contenedor de 1000L, un operario vierte el jugo en un contenedor de botellas, abriendo una válvula hasta completar el llenado de cada botella, para posteriormente pasar las botellas sobre una banda activada de forma manual en donde se coloca una tapa de presión utilizando una máquina selladora.

Con el proceso de automatización, el objetivo es aumentar el proceso de producción a 1000 lotes diarios, reduciendo desperdicios en el proceso. Para llevar a cabo esto, se establecieron los siguientes requerimientos mínimos:
> 1. Automatizar el proceso utilizando PLC, sensores y actuadores.
> 2. La automatización debe permitir a un operador iniciar el proceso y pararlo en caso de emergencia desde una interfaz HMI (Human Machine Interface) y por medio de interruptores físicos. Adicionalmente, se debe indicar que el proceso está en funcionamiento a través de indicadores de luz piloto.
> 3. El HMI debe proporcionar en tiempo real los estados de cada etapa del proceso (por medio de “animaciones”), de sensores y actuadores (por medio de indicadores luminosos), i.e., un HMI que simule claramente la dinámica del proceso automatizado. El HMI se debe desarrollar en Codesys. La programación se debe realizar en lenguaje Ladder y empleando una aproximación de proceso controlado por tiempo.>
> 4. Por medio de un prototipo funcional (equipos y componentes reales), se debe demostrar al Gerente de la empresa las funcionalidades de la automatización diseñada y desarrollada para el proceso descrito. Para el montaje físico del prototipo, utilice plataformas que soporten OpenPLC, el cual correrá la lógica Ladder desarrollada en OpenPLC, que lee los sensores reales y maneja los actuadores reales considerados en el diseño (e.g., motores, sensores de proximidad, indicadores luminosos) para ejecutar la automatización del proceso, empleando una aproximación de proceso controlado por sensores

# Diagrama de secuencia del proceso a automatizar
Con el objetivo de tener claros los procesos a seguir para completar con los requisitos, se presenta el siguiente diagrama:
<div align="center">

![Diagrama en blanco](https://github.com/JuanCarri007/Auto-SegundoCorte/assets/71296301/1e07daec-30fe-4f27-b50d-c652b3851098)

</div>

# Propuesta de solución
Dado que las actividades mencionadas previamente se hacen de forma manual, se realiza la siguiente propuesta de solución de automatización del proceso:
1. El transporte de las botellas se puede realizar de mediante la banda transportadora, pero el trabajo manual de activación y desactivación de la banda se plantea automatizar de la siguiente manera:
> 1. Las botellas vacías van a colocarse sobre la banda transportadora, donde avanzarán hasta la zona de llenado, momento en el que se detendrá la máquina.
> 2. Para cuando la botella sea llenada, la banda transportadora volverá a activarse, para posteriormente llegar a la sección de sellado.
> 3. Luego de realizar el sellado de la botella, se volverá a activar la banda transportadora para realizar la entrega al proceso de alistamiento y despacho.

Cabe resaltar que, las llegadas y la finalización de los diferentes procesos serán controladas por medio de sensores de proximidad.
2. El proceso de vertido de jugo de naranja se propone de la siguiente manera:
> 1. El llenado de botellas se va a implementar mediante un proceso automático, que se va a encargar de vertir el jugo de naranja desde el contenedor de la botella mediante una válvula que se encargue de controlar el flujo. El proceso comienza cuando llega una botella vacía desde la banda, y el final cuando la botella llene a una capacidad de 1 litro, lo cual será detectado mediante un sensor infrarrojo posicionado a la altura de su máxima capacidad.
> 2. Por otra parte, el contenedor va a contar con una alerta visual mediante un led al vaciarse, lo cual será detectado mediante un sensor infrarrojo.
3. Para el proceso de llenado, se realizará mediante una máquina selladora la cual, al llegar una botella con el jugo se encargará de sellarla y indicará la correcta finalización del proceso mediante un sensor infrarrojo que, detecte la tapa en la parte superior.
4. Finalmente, cuando el producto preparado sale a proceso de alistamiento y despacho, se contará un producto más en la producción para medir la productividad.
De manera transversal, el sistema contará con 2 botones: De inicio y fin de la línea de producción.

# Desarrollo e implementación del proceso de automatización
## Definición de variables
Las variables globales para el proyecto son las siguientes:
<div align="center">

![image](https://github.com/JuanCarri007/Auto-SegundoCorte/assets/71296301/a61cfdcb-be7c-4dbc-b2c8-6de33b283205)

</div>

## Lógica Ladder
La lógica Ladder basada en codesys es la siguiente

<div align="center">

![image](https://github.com/JuanCarri007/Auto-SegundoCorte/assets/71296301/82dc472b-3a9f-41ec-93b9-cf68a21128b4)

</div>

# Retos
* Uno de los principales retos encontrados durante el proceso tuvo relación con la adaptación a las tecnologías y los componentes que abarcan estos desarrollos.

# Conclusiones
Durante el proceso de diseño de la solución del segundo corte de Automatización y control de procesos, se llegó a las siguientes conclusiones:
* El desarrollo de proyectos enfocados a la Automatización y control de un proceso requiere de conocimientos avanzados que nos permiten guiar el proceso de manera más efectiva.
* Por otra parte, es importante que el diseño del sistema se revise para adaptarlo a las condiciones del entorno en el que se va a implementar.
* Es necesario identificar a tiempo los desafíos técnicos que representa la elaboración de un proyecto a tal magnitud.
* Es esencial revisar críticamente los errores y problemas que surgieron durante la implementación y utilizarlos para mejorar los futuros proyectos.