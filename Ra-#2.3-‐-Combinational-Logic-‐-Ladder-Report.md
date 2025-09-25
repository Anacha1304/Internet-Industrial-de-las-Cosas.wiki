# Introducción 

Este proyecto explora cómo la automatización industrial puede utilizarse para monitorear y controlar niveles de líquido en un tanque químico, reduciendo consumo de energía y desperdicio de líquidos.
Se usaron herramientas como CODESYS para la simulación (HMI y lógica Ladder) y OPENPLC para validación con hardware real.

# Justificación 
La implementación de un sistema automatizado para el control de niveles de liquido en tanques es muy importante porque permite garantizar procesos industriales más seguros, eficientes y sostenibles. Al automatizar la supervisión de los niveles de líquido se evitan riesgos como el desbordamiento o el vaciado completo, los cuales podrían ocasionar pérdidas económicas, daños en la infraestructura e incluso riesgos para la seguridad de los funcionarios del proceso. Además, al utilizar herramientas como CODESYS para la simulación y OPENPLC para la validación en hardware real, se fomenta el aprendizaje práctico de estándares internacionales de automatización en diferentes procesos  y se aplican soluciones que optimizan el uso de energía y reducen el desperdicio de recursos, alineándose con las buenas prácticas de la ingeniería moderna.

# Metodología

Para la realización de esta actividad, se puede dividir la metodología en diferentes etapas o pasos que explicaré a continuación: 

* Paso #1: Para comenzar se definió la tabla de verdad con las diferentes combinaciones de las entradas y salidas que iban a generar la solución propuesta.

* Paso #2: Luego, teniendo en cuenta las condiciones necesarias para lograr el objetivo de la actividad se implementó la lógica en lenguaje Ladder usando la herramientas CODESYS.

* Paso #3: Con esto, se logró hacer el diseño del HMI en esta misma herramienta, CODESYS para así poder simular gráficamente el nivel del tanque según los diferentes actuadores.

* Paso #4: Se corrió la simulación en CODESYS para hacer una validación de la lógica y asegurar que lo que se diseño y construyo efectivamente funciona de manera correcta. 

* Paso #5: Luego de la validación, se exportó o trasladó la programación a OPENPLC para poder lograr una ejecución en hardware real.

* Paso #6: Se hicieron las conexiones y pruebas con sensores y actuadores físicos, con los materiales necesarios, que se verán a continuación.

* Paso #7: Se realizó una verificación del funcionamiento frente a los casos definidos en la tabla de verdad. 

* Paso #8: Documentación de ada etapa en formato Wiki. 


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

# Diseño e implementación lógica

## Tabla de verdad

La tabla de verdad describe el comportamiento del sistema de monitoreo de nivel con los tres sensores ya anteriormente expuestos: B1_Tank_Empty, B2_Minimum_Level y B3_Overflow. El valor 1 indica que el sensor está cubierto por líquido y 0 que está seco. Con esto, los únicos cuatro estados físicos coherentes del tanque son:

- Vacío (000 → se enciende H4_Empty)
- Nivel bajo (100 → solo B1 mojado, se enciende H2_Too_Low)
- Nivel correcto (110 → B1 y B2 mojados con B3 seco, se enciende H1_Correct) 
- Nivel alto/sobrellenado (111 → los tres mojados, se enciende H3_Too_High).

Cualquier otra combinación (001, 010, 011, 101) implica que un sensor superior está mojado mientras uno inferior está seco, lo cual no es físicamente posible en un tanque vertical, por lo tanto se marca como condición de error y se activa H5_Error. Esta codificación garantiza lecturas consistentes y permite diagnosticar fallas de sensores o cableado.

<img width="1580" height="386" alt="image" src="https://github.com/user-attachments/assets/1728d920-ed17-48c9-87b8-84a3246f9499" />

## Circuitos Lógicos

Los circuitos a continuación se clasificaron por cada uno de los actuadores, en donde se hizo individualmente la tabla de verdad, el mapa de karnaugh, y su circuito lógico con el fin de entender y demostrar el funcionamiento con los tres sensores con cada uno de los actuadores.

![WhatsApp Image 2025-09-25 at 11 17 47_eefcfbe8](https://github.com/user-attachments/assets/4bd7104d-e88d-42d6-b4a2-8fdb40aad2e1)

![WhatsApp Image 2025-09-25 at 12 47 56_bf3310db](https://github.com/user-attachments/assets/35a34453-5c5c-433a-aabd-b62cc97a5747)

## Circuito Lógico Digital Completo

El circuito mostrado implementa en compuertas lógicas el comportamiento definido en la tabla de verdad para el control de nivel del tanque. Las entradas B1, B2 y B3 representan los sensores de nivel. A partir de sus combinaciones, se activan las salidas correspondientes a los indicadores: H1_Correct, H2_Too_Low, H3_Too_High, H4_Empty y H5_Error. Cada salida se obtiene aplicando álgebra booleana así como ya se explicó anteriormente con la tabla de verdad. El uso de compuertas AND, OR y NOT permite implementar estas condiciones de forma electrónica, de modo que el sistema pueda monitorear en tiempo real el estado del tanque y reportar tanto niveles correctos como situaciones de error o sobrellenado. Así mismo, nos permite tener una visaulización de coo sería el circuito para el momento de montarlo en físico.

<img width="1112" height="849" alt="image" src="https://github.com/user-attachments/assets/f0f28bd0-3834-4b8f-948b-d74459e17412" />


## Diagrama de Ladder 

La herramienta CODESYS fue fundamental para la realización de esta actividad ya que con este se pudo realizar el siguiente diagrama: 

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/fa6864d7-16d8-4c14-ad3b-39146e8ed9d1" />

En este programa en Ladder, cada línea representa una condición diferente para encender una de los LED's. La primera línea lo que hace es que activa la luz de Correcto cuando el tanque está en un nivel adecuado, es decir, lleno hasta el mínimo y sin llegar al rebose. La segunda línea prende la luz de Muy Bajo cuando solo se activa el sensor inferior, mostrando que hay agua pero en cantidad insuficiente. La tercera línea enciende la luz de Muy Alto cuando los tres sensores detectan agua, indicando que el tanque se ha sobrellenado. La cuarta línea prende la luz de Vacío cuando ninguno de los sensores detecta agua, mostrando que el tanque está totalmente vacío. Finalmente, la última línea corresponde a la luz de Error, que se enciende cuando los sensores marcan combinaciones que no son posibles físicamente, como que el tanque esté vacío en un sensor superior y lleno en uno inferior al mismo tiempo.


## Diseño HMI en CODESYS (Human-Machiine Interface)

La interfaz HMI desarrollada permite visualizar el comportamiento del tanque en tiempo real, mostrando tanto el nivel de agua como el estado de las alarmas. El sistema utiliza indicadores luminosos para señalar condiciones específicadas anteriormente tnato para cad sensor como para cada actuador, mientras que el rectángulo azul simula el llenado del tanque de acuerdo con la activación de los sensores. Gracias a esta representación gráfica, se facilita la comprensión del proceso y la interacción del usuario con el sistema de control.

## Tanque vacío: se enciende la alarma de vacío (H4_Empty), indicando que no hay agua dentro del tanque.

<img width="400" height="344" alt="image" src="https://github.com/user-attachments/assets/f71dca13-fb2d-443e-bc7e-23d2034e496d" />

## Nivel bajo: se ilumina la alarma de nivel bajo (H2_Too_Low), ya que el tanque contiene poca agua y no alcanza el mínimo requerido

<img width="400" height="344" alt="image" src="https://github.com/user-attachments/assets/8098e172-4b26-42aa-9f17-589fe233b726" />

## Nivel correcto: el indicador de nivel correcto (H1_Correct) se activa, mostrando que el agua está en la medida adecuada y segura.

<img width="400" height="344" alt="image" src="https://github.com/user-attachments/assets/3ca0f83a-db8b-4974-95ef-bec322248bb6" />

## Nivel alto: la alarma de nivel alto (H3_Too_High) se prende, advirtiendo que el tanque está cerca de desbordarse.

<img width="400" height="344" alt="image" src="https://github.com/user-attachments/assets/e4acd4fd-a10b-4923-b9cb-013981ed9102" />

## Error: la luz de error (H5_Error) se enciende, representando combinaciones imposibles de sensores que indican una falla en la lectura. 

<img width="400" height="344" alt="image" src="https://github.com/user-attachments/assets/d59ebe4c-a2e6-438e-b076-c91c8a28ed9a" />


# Implementación en OPENPLC 

Otra herramienta fundamental para realizar la actividad fue OpenPLC, la cual nos permitió definir las variables que vamos a utilizar y luego pasarlo a arduin. En la programación del sistema dentro de OpenPLC, fue necesario definir las entradas y salidas que representan tanto los sensores de nivel del tanque como las señales de salida que activan los indicadores de estado. Para ello, se configuraron variables de tipo BOOL (booleanas), facilitando así la representación de estados digitales simples como encendido/apagado o activado/desactivado. Por lo que en el programa se agregan como variables tanto las entradas como las salidas ya expuestas.

<img width="1702" height="429" alt="image" src="https://github.com/user-attachments/assets/13e203e4-8496-475f-ab51-bc5a604559f6" />

Cada variable se asoció a una dirección de memoria en OpenPLC (columna Location), lo que permite que el programa lea las entradas y active las salidas de manera automática en función de la lógica implementada en el diagrama Ladder. De esta forma, la tabla de variables sirve como puente entre el modelo lógico del sistema y la interacción con los elementos físicos o simulados del proceso.

# Implementación Arduino

--


# Implementacizón física

En la implementación física, el sistema que desarrollamos en CODESYS y las variables con OpenPLC fue llevado a una protoboard con el fin de representar de manera tangible el funcionamiento lógico previamente diseñado en el software. Para ello, se emplearon LEDs que actúan como indicadores visuales del estado del tanque (correcto, vacío, demasiado bajo, demasiado alto o error), resistencias para limitar la corriente y un DIP switch que simula las entradas de los sensores de nivel. Con esta configuración, es posible reproducir los distintos escenarios del tanque simplemente cambiando las posiciones del switch que acrúan como los sensores, lo que enciende o apaga los LEDs correspondientes que serían los actuadores. De esta forma, se logra una validación práctica y visible de la lógica implementada, permitiendo verificar que las condiciones de los sensores coincidan con los resultados esperados en la simulación.


<img width="753" height="1167" alt="image" src="https://github.com/user-attachments/assets/bb251ccc-8fbb-46fa-97fb-131975451146" />

<img width="1316" height="786" alt="Screenshot 2025-09-25 142606" src="https://github.com/user-attachments/assets/855ba248-9234-4740-9b02-762cb4d6de62" />







