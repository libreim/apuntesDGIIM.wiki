## Requisitos
Para compilar los apuntes es necesario tener instalado `texlive-full` ya que los apuntes necesitan paquetes que requieren de la instalación completa de TeX Live. Para los apuntes de Informática también es necesario `pandoc`.

Puedes encontrar fácilmente en Internet guías de instalación de estos programas para tu sistema operativo.

## Compilación manual de una asignatura
Para compilar una asignatura utilizaremos distintos métodos distinguiendo entre asignaturas de Matemáticas y de Informática.

### Compilar una asignatura de Matemáticas

Para compilar una asignatura de Matemáticas utilizaremos `pdflatex`. Nos situamos en la carpeta correspondiente, donde encontraremos distintos archivos tal y como se describe en [Estructura de los apuntes](https://github.com/libreim/apuntesDGIIM/wiki/Estructura-de-los-apuntes). El archivo que nos interesa es `asignatura.tex`, siendo `asignatura` las siglas de la asignatura en cuestión, en minúsculas. Para compilar simplemente ejecutamos el siguiente comando:

```
pdflatex asignatura.tex
```

Y ya está. El archivo compilado es `asignatura.pdf`.

### Compilar una asignatura de Informática

Para compilar una asignatura de Informática utilizaremos `pandoc`. Nos situamos en la carpeta correspondiente, donde encontraremos distintos archivos tal y como se describe en [Estructura de los apuntes](https://github.com/libreim/apuntesDGIIM/wiki/Estructura-de-los-apuntes). En este caso vamos a necesitar tres archivos: `asignatura.tex` (siendo `asignatura` las siglas de la asignatura en cuestión, en minúsculas), `apuntes.md` y `ejercicios.md`. Para compilar simplemente ejecutamos el siguiente comando:

```
pandoc apuntes.md ejercicios.md -o asignatura.pdf --template asignatura.tex --listings
```

Y ya está. El archivo compilado es `asignatura.pdf`.