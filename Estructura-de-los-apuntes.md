## Matemáticas
* Los documentos se escriben en LaTeX.
* Una carpeta por cada asignatura
* En cada carpeta cuatro archivos:
	* `asignatura.tex`, el archivo de la plantilla. El nombre de este archivo corresponde con el de las siglas de la asignatura en cuestión, en minúsculas. La plantilla base puede modificarse utilizando el procedimiento descrito debajo. Contiene los apuntes y los ejercicios. Es el archivo que se compila.
	* `config.sty`, el archivo de los comandos personalizados, las rutas de los gráficos y otras configuraciones que remplazan las de la plantilla, como los colores o el contenido de la portada. Se incluye en en  `asignatura.tex` mediante `\usepackage{config}`.
	* `apuntes.tex`, el archivo de los apuntes en sí. No tiene cabecera, simplemente es el contenido. Se incluye  en `asignatura.tex` utilizando `\input{apuntes.tex}`.
	* `ejercicios.tex`, el archivo de los ejercicios. No tiene cabecera, simplemente es el contenido. Se incluye  en `asignatura.tex` utilizando `\input{ejercicios.tex}`. La ventaja de incluir los ejercicios en el mismo archivo que los apuntes es que se puede hacer referencia a los ejercicios dentro de los apuntes.
* Adicionalmente se puede crear una carpeta `recursos` en la que se encuentren los distintos gráficos que se vayan a utilizar en el documento.

## Informática
* Los documentos se escriben en *Markdown* y luego se procesan con `pandoc`, obteniendo así un PDF. Se puede escribir LaTeX en Markdown ya que vamos a utilizar `pandoc`. De esta forma se pueden incluir fórmulas matemáticas o cuadros.
* Utilizan la plantilla definida para los apuntes de informática. Es muy similar a la usada en los apuntes de Matemáticas pero en este caso la utiliza `pandoc`.
* Se crea una carpeta por cada asignatura.
* En cada carpeta de asignatura hay tres archivos:
	* `asignatura.tex` es el archivo de la plantilla. El nombre de este archivo corresponde con el de las siglas de la asignatura en cuestión, en minúsculas. La plantilla base puede modificarse utilizando `config.sty`.  Contiene los apuntes y los ejercicios. Es el archivo que utiliza `pandoc` para compilar los apuntes.
	* `config.sty` es un archivo LaTeX que contiene los comandos personalizados, las rutas de los gráficos y otras configuraciones que remplazan las de la plantilla, como los colores o el contenido de la portada. Se incluye en en  `asignatura.tex` mediante `\usepackage{config}`.
	* `apuntes.md`, el archivo de los apuntes. Es el documento que se compila mediante `pandoc`.
	* `ejercicios.md` es el archivo de los ejercicios. Este documento también se compila mediante `pandoc` .
* Adicionalmente se puede crear una carpeta `recursos` en la que se encuentren los distintos gráficos que se vayan a utilizar en el documento.