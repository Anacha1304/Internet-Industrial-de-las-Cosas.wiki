# Introducción 

Este proyecto explora cómo la automatización industrial puede utilizarse para monitorear y controlar niveles de líquido en un tanque químico, reduciendo consumo de energía y desperdicio de líquidos específicamente químicos.
Se usaron herramientas como CODESYS para la simulación (HMI y lógica Ladder) y OPENPLC para validación con hardware real.

# Justificación 
La implementación de un sistema automatizado para el control de niveles de liquido en tanques es muy importante porque permite garantizar procesos industriales más seguros, eficientes y sostenibles. Al automatizar la supervisión de los niveles de líquido se evitan riesgos como el desbordamiento o el vaciado completo, los cuales podrían ocasionar pérdidas económicas, daños en la infraestructura e incluso riesgos para la seguridad de los funcionarios del proceso. Además, al utilizar herramientas como CODESYS para la simulación y OPENPLC para la validación en hardware real, se fomenta el aprendizaje práctico de estándares internacionales de automatización en diferentes procesos  y se aplican soluciones que optimizan el uso de energía y reducen el desperdicio de recursos, alineándose con las buenas prácticas de la ingeniería moderna.

# Metodología

Para la realización de esta actividad, se puede dividir la metodología en diferentes etapas o pasos que explicaré a continuación: 

Paso 1: Definición del problema y alcance

- Objetivo: monitorear y señalizar el nivel de un tanque con 3 sensores (B1, B2, B3) y 5 indicadores (H1–H5).

- Lógica: 1 = sensor cubierto por líquido; 0 = sensor seco.

Paso 2: Modelado lógico

- Se construyó la tabla de verdad con las 8 combinaciones de B1, B2, B3, definiendo salidas válidas (Vacío, Bajo, Correcto, Alto) y detectando combinaciones inválidas como Error.

- A partir de la tabla se obtuvieron las expresiones booleanas mínimas (K-map) para cada salida.

Paso 3: Diseño de circuitos lógicos

- Con las ecuaciones simplificadas se elaboraron esquemáticos con compuertas (AND/OR/NOT) para cada salida y el circuito completo.

- Este paso sirve como puente entre la teoría (K-map) y la implementación en PLC.

Paso 4: Implementación en CODESYS (simulación)

- Se tradujeron las ecuaciones a Ladder (IEC 61131-3): rungs para H1–H5.

- Se diseñó un HMI (tanque con nivel y lámparas) para visualizar el comportamiento en tiempo real.

- Se probaron los 8 casos de entrada y se corrigieron detalles hasta cumplir la tabla de verdad.

Paso 5: Portabilidad a OPENPLC (validación en PLC abierto)

- Se definieron las variables IEC (%IX entradas, %QX salidas) y se mapearon a pines del hardware (Arduino/ESP/RPi) desde el Runtime Web UI.

- Se descargó el programa y se verificó que las señales coincidan con la simulación.

Paos 6: Montaje y cableado del prototipo

- Se armó el circuito en protoboard con: LEDs para H1–H5, resistencias limitadoras y DIP switch para simular B1–B3.

- Se adoptaron resistencias pull-up/pull-down según la placa y se documentó el cableado.

Paso 7: Plan de pruebas y resultados

* Realización de pruebas:

- Casos válidos: 000 (Vacío), 100 (Bajo), 110 (Correcto), 111 (Alto).

- Casos inválidos: 001, 010, 011, 101 → Error.

- Para cada caso se registró: entradas aplicadas, lámparas encendidas y resultado esperado vs. observado (CODESYS y hardware).

Paso 8: Criterios de aceptación

- Coincidencia 1:1 entre simulación CODESYS y ejecución en OPENPLC/hardware.

- Ausencia de estados ambiguos; Error activo en combinaciones físicamente imposibles.

Paso 9: Documentación y entrega

- Se integraron en la Wiki: tabla de verdad, K-maps y esquemáticos, diagrama Ladder, capturas del HMI, mapeo %IX/%QX, fotos del protoboard y video de demostración.


# Materiales
- Programas:
  - CODESYS
  - OPENPLC
- Físico:
  - Diodos LED ×5
  - DIP switch 
  - Resistencias (220 Ω)
  - Resistencias (330 Ω)
  - Cable UTP
  - Jumpers
  - Arduino Uno o ESP32

# Definición de Entradas y Salidas 

De acuerdo con la acitivdad a realizar se tuvo que identificar cuales eran las diferente entradas y salidas para el proceso. Cabe aclarar que para la actividad tanto las entradas como las salidas son digitales, lo que quiere decir que solo pueden tomar dos valores, 1 que hace referencia al modo activo y 0 que hace referencia al modo Apagado o No Activo.

### Entradas (Sensores)
- B1_Tank_Empty: Representa cuando el nivel del líquido del tanque es bajo.
- B2_Minimum_Level: Representa cuando el nivel del líquido del tanque es Medio.
- B3_Overflow: Representa cuando el nivel del líquido del tanque es Alto.

### Salidas (Actuadores)
- H1_Correct: En el estado activo hace referencia a que el nivel del líquido del tanque está en una cantidad correcta.
- H2_Too_Low: En el estado activo hace referencia a que el nivel del líquido del tanque está en una cantidad muy baja.
- H3_Too_High: En el estado activo hace referencia a que el nivel del líquido del tanque está en una cantidad muy alta.
- H4_Empty: En el estado activo hace referencia a que el nivel del líquido del tanque está vacío.
- H5_Error: En el estado activo hace referencia a que existe un error en las configuraciones o combinaciones de los sensores.

# Diseño e implementación lógica

## Tabla de verdad

La tabla de verdad describe el comportamiento del sistema de monitoreo de nivel con los tres sensores ya anteriormente expuestos: B1_Tank_Empty, B2_Minimum_Level y B3_Overflow. El valor 1 indica que el sensor está cubierto por líquido y 0 que está seco. Con esto, los únicos cuatro estados físicos coherentes del tanque son:

- Vacío (000 → se enciende H4_Empty)
- Nivel bajo (100 → solo B1 mojado, se enciende H2_Too_Low)
- Nivel correcto (110 → B1 y B2 mojados con B3 seco, se enciende H1_Correct) 
- Nivel alto/sobrellenado (111 → los tres mojados, se enciende H3_Too_High).

Cualquier otra combinación (001, 010, 011, 101) implica que un sensor superior está mojado mientras uno inferior está seco, lo cual no es físicamente posible en un tanque vertical, por lo tanto se marca como condición de error y se activa H5_Error. Esta codificación garantiza lecturas consistentes y permite diagnosticar fallas de sensores o cableado.

<img width="1080" height="286" alt="image" src="https://github.com/user-attachments/assets/1728d920-ed17-48c9-87b8-84a3246f9499" />

## Circuitos Lógicos

Los circuitos a continuación se clasificaron por cada uno de los actuadores, en donde se hizo individualmente la tabla de verdad, el mapa de karnaugh, y su circuito lógico con el fin de entender y demostrar el funcionamiento con los tres sensores con cada uno de los actuadores.

![WhatsApp Image 2025-09-25 at 11 17 47_eefcfbe8](https://github.com/user-attachments/assets/4bd7104d-e88d-42d6-b4a2-8fdb40aad2e1)

![WhatsApp Image 2025-09-25 at 12 47 56_bf3310db](https://github.com/user-attachments/assets/35a34453-5c5c-433a-aabd-b62cc97a5747)

## Circuito Lógico Digital Completo

El circuito mostrado implementa en compuertas lógicas el comportamiento definido en la tabla de verdad para el control de nivel del tanque. Las entradas B1, B2 y B3 representan los sensores de nivel. A partir de sus combinaciones, se activan las salidas correspondientes a los indicadores: H1_Correct, H2_Too_Low, H3_Too_High, H4_Empty y H5_Error. Cada salida se obtiene aplicando álgebra booleana así como ya se explicó anteriormente con la tabla de verdad. El uso de compuertas AND, OR y NOT permite implementar estas condiciones de forma electrónica, de modo que el sistema pueda monitorear en tiempo real el estado del tanque y reportar tanto niveles correctos como situaciones de error o sobrellenado. Así mismo, nos permite tener una visaulización de coo sería el circuito para el momento de montarlo en físico.

<img width="1112" height="749" alt="image" src="https://github.com/user-attachments/assets/f0f28bd0-3834-4b8f-948b-d74459e17412" />


## Diagrama de Ladder 

La herramienta CODESYS fue fundamental para la realización de esta actividad ya que con este se pudo realizar el siguiente diagrama: 

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/fa6864d7-16d8-4c14-ad3b-39146e8ed9d1" />

En este programa en Ladder, cada línea representa una condición diferente para encender una de los LED's. La primera línea lo que hace es que activa la luz de Correcto cuando el tanque está en un nivel adecuado, es decir, lleno hasta el mínimo y sin llegar al rebose. La segunda línea prende la luz de Muy Bajo cuando solo se activa el sensor inferior, mostrando que hay agua pero en cantidad insuficiente. La tercera línea enciende la luz de Muy Alto cuando los tres sensores detectan agua, indicando que el tanque se ha sobrellenado. La cuarta línea prende la luz de Vacío cuando ninguno de los sensores detecta agua, mostrando que el tanque está totalmente vacío. Finalmente, la última línea corresponde a la luz de Error, que se enciende cuando los sensores marcan combinaciones que no son posibles físicamente, como que el tanque esté vacío en un sensor superior y lleno en uno inferior al mismo tiempo.


## Diseño HMI en CODESYS (Human-Machiine Interface)

La interfaz HMI desarrollada permite visualizar el comportamiento del tanque en tiempo real, mostrando tanto el nivel de agua como el estado de las alarmas. El sistema utiliza indicadores luminosos para señalar condiciones específicadas anteriormente tnato para cad sensor como para cada actuador, mientras que el rectángulo azul simula el llenado del tanque de acuerdo con la activación de los sensores. Gracias a esta representación gráfica, se facilita la comprensión del proceso y la interacción del usuario con el sistema de control.

### Tanque vacío: 

se enciende la alarma de vacío (H4_Empty), indicando que no hay agua dentro del tanque.

<img width="400" height="344" alt="image" src="https://github.com/user-attachments/assets/f71dca13-fb2d-443e-bc7e-23d2034e496d" />

### Nivel bajo: 

se ilumina la alarma de nivel bajo (H2_Too_Low), ya que el tanque contiene poca agua y no alcanza el mínimo requerido

<img width="400" height="344" alt="image" src="https://github.com/user-attachments/assets/8098e172-4b26-42aa-9f17-589fe233b726" />

### Nivel correcto: 

el indicador de nivel correcto (H1_Correct) se activa, mostrando que el agua está en la medida adecuada y segura.

<img width="400" height="344" alt="image" src="https://github.com/user-attachments/assets/3ca0f83a-db8b-4974-95ef-bec322248bb6" />

### Nivel alto: 

la alarma de nivel alto (H3_Too_High) se prende, advirtiendo que el tanque está cerca de desbordarse.

<img width="400" height="344" alt="image" src="https://github.com/user-attachments/assets/e4acd4fd-a10b-4923-b9cb-013981ed9102" />

### Error: 

la luz de error (H5_Error) se enciende, representando combinaciones imposibles de sensores que indican una falla en la lectura. 

<img width="400" height="344" alt="image" src="https://github.com/user-attachments/assets/d59ebe4c-a2e6-438e-b076-c91c8a28ed9a" />

<img width="400" height="344" alt="image" src="https://github.com/user-attachments/assets/a578a38f-f2bd-4b73-b59d-673142f0542f" />

<img width="400" height="344" alt="image" src="https://github.com/user-attachments/assets/03ea2f5c-749e-450a-9bc7-f4a50da4d6a7" />

<img width="400" height="344" alt="image" src="https://github.com/user-attachments/assets/312b7057-98ba-4199-894c-d9bcb4fd51b9" />


# Implementación en OPENPLC 

Otra herramienta fundamental para realizar la actividad fue OpenPLC, la cual nos permitió definir las variables que vamos a utilizar y luego pasarlo a arduin. En la programación del sistema dentro de OpenPLC, fue necesario definir las entradas y salidas que representan tanto los sensores de nivel del tanque como las señales de salida que activan los indicadores de estado. Para ello, se configuraron variables de tipo BOOL (booleanas), facilitando así la representación de estados digitales simples como encendido/apagado o activado/desactivado. Por lo que en el programa se agregan como variables tanto las entradas como las salidas ya expuestas.

<img width="1202" height="229" alt="image" src="https://github.com/user-attachments/assets/13e203e4-8496-475f-ab51-bc5a604559f6" />

Cada variable se asoció a una dirección de memoria en OpenPLC (columna Location), lo que permite que el programa lea las entradas y active las salidas de manera automática en función de la lógica implementada en el diagrama Ladder. De esta forma, la tabla de variables sirve como puente entre el modelo lógico del sistema y la interacción con los elementos físicos o simulados del proceso.

<img width="1201" height="641" alt="image" src="https://github.com/user-attachments/assets/15e85443-8e1f-448a-a47e-f84cf968d52c" />

# Implementación Arduino

En la implementación con Arduino fue necesario establecer un mapeo entre las entradas (sensores) y las salidas (indicadores) con los pines digitales de la placa, además de asociar cada uno con las variables declaradas en OpenPLC. En la tabla se observa cómo los sensores que detectan el nivel del tanque (B1, B2 y B3) fueron conectados a los pines digitales D2, D3 y D4, asignándolos a las direcciones de entrada %IX0.0, %IX0.1 y %IX0.2 respectivamente. Estas representan las señales que el PLC recibe para identificar si el tanque está vacío, en nivel mínimo o en condición de rebose.

Por otro lado, las salidas que corresponden a los indicadores luminosos (H1 a H5) fueron configuradas en los pines digitales D8 a D12 del Arduino. Cada uno está vinculado con una dirección de salida en OpenPLC (%QX0.0 a %QX0.4), de modo que, dependiendo de la lógica Ladder programada, el sistema puede encender los LEDs para mostrar el estado real del tanque: correcto, muy bajo, muy alto, vacío o error.


![WhatsApp Image 2025-09-25 at 15 28 22_dd08e46a](https://github.com/user-attachments/assets/f459e8bb-789d-4cbb-a434-8646908a7f9b)



# Implementación física

En la implementación física, el sistema que desarrollamos en CODESYS y las variables con OpenPLC fue llevado a una protoboard con el fin de representar de manera tangible el funcionamiento lógico previamente diseñado en el software. Para ello, se emplearon LEDs que actúan como indicadores visuales del estado del tanque (correcto, vacío, demasiado bajo, demasiado alto o error), resistencias para limitar la corriente y un DIP switch que simula las entradas de los sensores de nivel. Con esta configuración, es posible reproducir los distintos escenarios del tanque simplemente cambiando las posiciones del switch que acrúan como los sensores, lo que enciende o apaga los LEDs correspondientes que serían los actuadores. De esta forma, se logra una validación práctica y visible de la lógica implementada, permitiendo verificar que las condiciones de los sensores coincidan con los resultados esperados en la simulación.

![WhatsApp Image 2025-09-25 at 14 36 12_b7cf0e3f](https://github.com/user-attachments/assets/1414e49f-440c-484f-86ba-5e7d9baa29e5)

![WhatsApp Image 2025-09-25 at 14 34 58_0a5c71e7](https://github.com/user-attachments/assets/16b842f4-2dfa-4a45-8aeb-a982cca64d0d)

Gracias a esta conexión existente entre hardware (Arduino), software (OpenPLC) y lógica (Ladder, CODESYS), se logra una integración completa que permite que el sistema funcione tanto en simulación como en la práctica física, asegurando que lo que se probó en el entorno virtual se refleje fielmente en el prototipo real.

# Estándares de Ingeniería

En el desarrollo de este proyecto se tuvieron en cuenta algunos estándares internacionales de automatización y control industrial. El principal es la norma IEC 61131-3, que define los lenguajes de programación de PLCs, incluyendo Ladder Diagram (LD), utilizado en esta práctica para implementar la lógica de control. Este estándar garantiza que el diseño sea portable y comprensible en diferentes entornos de automatización.

Además, se aplicaron principios de IEC 61508 (Seguridad funcional de sistemas eléctricos/electrónicos programables) al identificar y manejar condiciones de error en la tabla de verdad (estados imposibles), asegurando que el sistema pueda detectar fallas en sensores o cableado.

Por otro lado, el uso de buenas prácticas en el cableado, el dimensionamiento de resistencias y la protección de LEDs se basó en lineamientos de seguridad eléctrica básicos de la IEEE y recomendaciones de fabricantes de microcontroladores como Arduino. Estos estándares y guías permiten que el sistema sea más confiable, seguro y replicable en diferentes entornos de laboratorio o industriales.

# Conclusión

El desarrollo de este proyecto permitió comprender de forma práctica cómo los sistemas de automatización industrial integran hardware y software para resolver problemas reales de control. A través del uso de CODESYS y OpenPLC, fue posible diseñar, simular y validar un sistema que asegura la correcta supervisión de niveles en un tanque químico, garantizando seguridad, eficiencia y reducción de riesgos. La implementación tanto en el entorno virtual como en el prototipo físico con Arduino demostró la importancia de los estándares internacionales y las buenas prácticas en ingeniería, logrando una solución confiable y replicable. En general, esta actividad no solo reforzó conceptos teóricos como tablas de verdad, mapas de Karnaugh y lógica booleana, sino que también mostró cómo estas bases se traducen en aplicaciones concretas que aportan valor en la industria

# Video Demostrativo

En el siguiente video podemos evidenciar de que se trata el proyecto, lo que utilicé para resolver la actividad y todo lo que hice para poder realizar cada paso: 

[Video](https://unisabanaedu-my.sharepoint.com/:v:/g/personal/anachpe_unisabana_edu_co/EWJbWMPr99JMiEmPWzz4PZYBD4-EiyaZxYcr6c-ZOh1GBw?e=qdvypj&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)


# Bibliografía 

[1] OpenPLC Project, OpenPLC Documentation. [Online]. Available: https://autonomylogic.com/docs/openplc-overview/

[2] CODESYS Group, CODESYS Documentation Portal. [Online]. Available: https://www.helpme-codesys.com/library-documentation/

[3] Arduino, Arduino Documentation. [Online]. Available: https://docs.arduino.cc

[4] InfoPLC, Introducción a la programación en CODESYS. [Online]. Available: https://www.infoplc.net/descargas/codesys/introduccion-programacion-codesys#:~:text=CoDeSys%20es%20una%20herramienta




