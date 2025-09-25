# Combinational Logic - Ladder Liquid Tank Report

## Introducción 

Este proyecto explora cómo la automatización industrial puede utilizarse para monitorear y controlar niveles de líquido en un tanque químico, reduciendo consumo de energía y desperdicio de líquidos.
Se usaron herramientas como CODESYS para la simulación (HMI y lógica Ladder) y OPENPLC para validación con hardware real.

## Justificación 
La implementación de un sistema automatizado para el control de niveles de liquido en tanques es muy importante porque permite garantizar procesos industriales más seguros, eficientes y sostenibles. Al automatizar la supervisión de los niveles de líquido se evitan riesgos como el desbordamiento o el vaciado completo, los cuales podrían ocasionar pérdidas económicas, daños en la infraestructura e incluso riesgos para la seguridad de los funcionarios del proceso. Además, al utilizar herramientas como CODESYS para la simulación y OPENPLC para la validación en hardware real, se fomenta el aprendizaje práctico de estándares internacionales de automatización en diferentes procesos  y se aplican soluciones que optimizan el uso de energía y reducen el desperdicio de recursos, alineándose con las buenas prácticas de la ingeniería moderna.

## Metodología

Para la realización de esta actividad, se puede dividir la metodología en diferentes etapas o pasos que explicaré a continuación: 

Paso #1: Para comenzar se definió la tabla de verdad con las diferentes combinaciones de las entradas y salidas que iban a generar la solución propuesta.

Paso #2: Luego, teniendo en cuenta las condiciones necesarias para lograr el objetivo de la actividad se implementó la lógica en lenguaje Ladder usando la herramientas CODESYS.

Paso #3: Con esto, se logró hacer el diseño del HMI en esta misma herramienta, CODESYS para así poder simular gráficamente el nivel del tanque según los diferentes actuadores.

Paso #4: Se corrió la simulación en CODESYS para hacer una validación de la lógica y asegurar que lo que se diseño y construyo efectivamente funciona de manera correcta. 

Paso #5: Luego de la validación, se exportó o trasladó la programación a OPENPLC para poder lograr una ejecución en hardware real.

Paso #6: Se hicieron las conexiones y pruebas con sensores y actuadores físicos, con los materiales necesarios, que se verán a continuación.

Paso #7: Se realizó una verificación del funcionamiento frente a los casos definidos en la tabla de verdad. 

Paso #8: Documentación de ada etapa en formato Wiki. 


## Materiales
- Programas:
  - CODESYS
  - OPENPLC
- Físico:
  - Diodos LED ×5
  - DIP switch
  - Resistencias 220 Ω
  - Resistencias 330 Ω
  - Cable UTP
  - Jumpers
  - Arduino Uno o ESP32

## Definición de Entradas y Salidas 

De acuerdo con la acitivdad a realizar se tuvo que identificar cuales eran las diferente entradas y salidas para el proceso. Cabe aclarar que para la actividad tanto las entradas como las salidas son digitales, lo que quiere decir que solo pueden tomar dos valores, 1 que hace referencia al modo activo y 0 que hace referencia al modo Apagado o No Activo.

### Entradas
- B1_Tank_Empty: Representa cuando el nivel del líquido del tanque es bajo.
- B2_Minimum_Level: Representa cuando el nivel del líquido del tanque es Medio.
- B3_Overflow: Representa cuando el nivel del líquido del tanque es Alto.

### Salidas
- H1_Correct: En el estado activo hace referencia a que el nivel del líquido del tanque está en una cantidad correcta.
- H2_Too_Low: En el estado activo hace referencia a que el nivel del líquido del tanque está en una cantidad muy baja.
- H3_Too_High: En el estado activo hace referencia a que el nivel del líquido del tanque está en una cantidad muy alta.
- H4_Empty: En el estado activo hace referencia a que el nivel del líquido del tanque está vacío.
- H5_Error: En el estado activo hace referencia a que existe un error en las configuraciones o combinaciones de los sensores.

## Tabla de verdad
En esta tabla de verdad
<img width="1000" height="200" alt="image" src="https://github.com/user-attachments/assets/ea16617a-720b-4f91-933d-6e82682c2d0e" />

## Diagrama de Ladder 

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/fa6864d7-16d8-4c14-ad3b-39146e8ed9d1" />




<img width="1011" height="944" alt="image" src="https://github.com/user-attachments/assets/f71dca13-fb2d-443e-bc7e-23d2034e496d" />

<img width="1071" height="949" alt="image" src="https://github.com/user-attachments/assets/8098e172-4b26-42aa-9f17-589fe233b726" />

<img width="1058" height="931" alt="image" src="https://github.com/user-attachments/assets/3ca0f83a-db8b-4974-95ef-bec322248bb6" />

<img width="1083" height="939" alt="image" src="https://github.com/user-attachments/assets/e4acd4fd-a10b-4923-b9cb-013981ed9102" />

<img width="1083" height="939" alt="image" src="https://github.com/user-attachments/assets/0ddc8879-d480-4b17-bc9a-2ee45bf9c096" />



