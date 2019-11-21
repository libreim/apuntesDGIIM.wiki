## Requisitos

Las dependencias necesarias para compilar los apuntes son

- `texlive`, en su versión completa (`texlive-full` o `texlive-most` dependiendo de la distribución),
- `pandoc` (para los apuntes de informática) y
- `make`.

Los apuntes están diseñados para ser compilados con la última versión disponible de ambos programas en macOS o Linux; si no puedes compilar los apuntes con las versiones que aparecen en la siguiente sección, rellena [una incidencia](https://github.com/libreim/apuntesDGIIM/issues/new). El sistema de `make` no tiene compatibilidad completa con Windows.

Puedes encontrar fácilmente en Internet guías de instalación de estos programas para tu sistema operativo.

### Versiones compatibles con los apuntes

La siguiente tabla resume la compatibilidad de los apuntes con distintas versiones del sistema operativo.
":heavy_check_mark:" indica que **todos** los apuntes han podido compilarse correctamente, mientras que ":x:" indica que hay algún error.

|  | `texlive` 2018 | `texlive` 2019 |
|--------------|--------------|--------------------|
| `pandoc` 1.x | :x: | :x: |
| `pandoc` 2.7.x | :x: | :heavy_check_mark: |


## Compilación manual de una asignatura

El `Makefile` define automáticamente un objetivo para cada asignatura cuyos apuntes siguen la [estructura](https://github.com/libreim/apuntesDGIIM/wiki/Estructura-de-los-apuntes) soportada.

Para compilar una asignatura con nombre `asignatura` (en **minúsculas**) la orden a ejecutar es
```shell
make asignatura
```

El archivo compilado (de nombre `asignatura.pdf`) se produce por defecto en la carpeta `.out/`. 
Podemos modificar el nombre de la carpeta de salida mediante la variable `OUT`.
Por ejemplo, para obtener el pdf en la carpeta raiz, haríamos
```shell
make OUT=. asignatura
```

## Compilación de todas las asignaturas

Podemos obtener un `.tar.gz` con todos los apuntes con el objetivo por defecto de `make`, esto es, ejecutando
```shell
make
```

El nombre del archivo puede modificarse con la variable `TARGET`.
La carpeta de salida puede modificarse de la misma forma que en el caso de compilación individual.

