# Segundo examen parcial- Automatización y control de procesos
### Integrantes: Juan David Cárdenas Rincón, Ángel David Gómez Sánchez, Nicolás 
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

# Código en OpenPLC
Posterior a la realización del diagrama de secuencia, se diseñó lo que sería la solución en OpenPLC, a continuación se muestra el archivo con el código hecho en diagrama ladder

# Desarrollo e implementación del proceso de automatización