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

## Tabla de verdad
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/anach/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/anach/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl66
	{color:#92D050;
	font-weight:700;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl67
	{color:#E49EDD;
	font-weight:700;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl68
	{color:#104861;
	font-weight:700;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl69
	{font-weight:700;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:#4D93D9;
	mso-pattern:black none;
	white-space:normal;}
.xl70
	{font-weight:700;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:#C00000;
	mso-pattern:black none;
	white-space:normal;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


B1 | B2 | B3 | H1_Correct | H2_Too_Low | H3_Too_High | H4_Empty | H5_Error
-- | -- | -- | -- | -- | -- | -- | --
0 | 0 | 0 | 0 | 0 | 0 | 1 | 0
0 | 0 | 1 | 0 | 0 | 0 | 0 | 1
0 | 1 | 0 | 0 | 0 | 0 | 0 | 1
0 | 1 | 1 | 0 | 0 | 0 | 0 | 1
1 | 0 | 0 | 0 | 1 | 0 | 0 | 0
1 | 0 | 1 | 0 | 0 | 0 | 0 | 1
1 | 1 | 0 | 1 | 0 | 0 | 0 | 0
1 | 1 | 1 | 0 | 0 | 1 | 0 | 0



</body>

</html>


## Diagrama de Ladder 

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/fa6864d7-16d8-4c14-ad3b-39146e8ed9d1" />

