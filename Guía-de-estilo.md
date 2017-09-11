Las plantillas que utilizamos en los apuntes contienen herramientas que permiten crear documentos legibles y bien estructurados. Para ello solo es necesario seguir algunas pautas:

- Utiliza los entornos apropiados entre los proporcionados. Para ello simplemente hay que utilizar  `\begin{entorno} ... \end{entorno}` con unos de los siguientes entornos:

  | Entorno  | Descripción |
  | ------------- | ------------- |
  | nth  | Teoremas  |
  | nprop  | Proposiciones  |
  | ncor  | Corolarios  |
  | lema  | Lemas  |
  | ndef  | Definiciones  |
  | nota  | Notas  |
  | ejemplo  | Ejemplos de ejercicios  |
  | ejer  | Enunciado de un ejercicio  |
  | sol  | Solución de un ejercicio  |
  | proof  | Demostraciones  |

- Divide los apuntes en secciones y subsecciones. Para mejorar la legibilidad de los apuntes es conveniente estructurar el contenido. Divide los apuntes en secciones de forma que cada una de ellas sea coherente de forma independiente.
- A la hora de crear gráficos lo mejor sería utilizar TikZ y PGF ya que es el formato que mejor se adapta al documento. Lo mejor es generarlos en documentos `.tex` separados en la carpeta `recursos` y luego incluirlos mediante `\includegraphics`.