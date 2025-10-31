# TP 2 - Algoritmos y Estructuras de Datos 1 - Año 2025

## Este TP debe realizarse en forma grupal, en grupos de mínimo 2 y máximo 3 integrantes. NO SE ACEPTARÁN ENTREGAS INDIVIDUALES.

La integridad académica es un principio esencial en todos los aspectos de la educación. En el contexto de los exámenes esto es `fundamental`.
El plagio y el pasar el trabajo de otros como propio representan una grave violación de este valor. El plagio implica copiar o parafrasear el trabajo de alguien más sin atribuir adecuadamente la autoría. Pasar el trabajo de otros como propio es aún mas grave, ya que no refleja el conocimiento adquirido.
La integridad académica demanda `originalidad`, `honestidad` y `respeto` hacia el trabajo `propio` y de `otros`. Promover y mantener altos estándares de integridad académica es esencial para preservar la calidad y el valor de la educación.

En caso de detectarse un posible caso de plagio o copia, la entrega será puesta bajo observación, se informará a las autoridades departamentales y se evaluarán los pasos a seguir. Asimismo, algunos estudiantes podrán ser seleccionados, en caso de que el equipo docente lo considere necesario, para explicar oralmente la resolución de los ejercicios. Si no logran responder adecuadamente a la solicitud del docente, se descontarán puntos a ambos integrantes del grupo. Esto implica que `TODOS` los miembros deben participar activamente en la resolución de cada ejercicio.

Se recomienda utilizar herramientas de inteligencia artificial de manera responsable y como herramienta de apoyo. Lo más valioso para su proceso de aprendizaje es que intenten resolverlos por su cuenta, pensando la solución. Recuerden que en caso de encontrarse con dificultades, pueden recurrir a la ayuda de los profesores.

## **\*\*\*\***\*\***\*\*\*\***\***\*\*\*\***\*\***\*\*\*\***

## FECHA DE ENTREGA: Viernes 07 de Noviembre hasta las 23:59:59 hs

## **\*\*\*\***\*\***\*\*\*\***\***\*\*\*\***\*\***\*\*\*\***

## Situación Problemática

Las sopas de letras son un pasatiempo clásico en el que se deben encontrar palabras ocultas dentro de una grilla de letras dispuestas en filas y columnas. Más allá de su carácter recreativo, este tipo de problemas constituye un excelente punto de partida para abordar conceptos fundamentales de representación de datos, recorrido de estructuras y búsqueda algorítmica dentro del campo de la programación.

En términos computacionales, una sopa de letras puede modelarse como una matriz de caracteres, donde cada celda representa una letra ubicada en una posición específica. Resolver una sopa de letras implica, entonces, buscar una secuencia de letras consecutivas (que forman una palabra) en distintas direcciones posibles: horizontal, vertical o diagonal, tanto en sentido directo como inverso. Este problema, que a simple vista parece sencillo, requiere un diseño cuidadoso para poder recorrer eficientemente la grilla, verificar coincidencias parciales, y manejar correctamente los límites del tablero.

Por ejemplo, si la palabra a buscar es CASA, y la grilla contiene la letra C en la posición (0, 0), el programa deberá explorar todas las direcciones posibles a partir de esa celda (hacia la derecha, hacia abajo, en diagonal, etc.) verificando si las letras siguientes coinciden con las esperadas. Una búsqueda completa deberá ser capaz de detectar todas las apariciones de la palabra, incluso si se encuentra más de una vez en el tablero.

Como parte de este trabajo práctico, se propone diseñar e implementar en Haskell un solucionador de sopas de letras, que reciba como entrada una grilla de letras y un conjunto de palabras, y devuelva todas las posiciones en las que cada palabra aparece. El desarrollo permitirá aplicar y reforzar conceptos tales como:

- Representación de datos estructurados (listas, tuplas, definición de tipos propios).

- Recorridos y búsquedas en estructuras bidimensionales.

- Composición de funciones y uso de orden superior.

- Modularización y diseño de funciones puras.

## Actividad

Para dar solución a este problema vamos a empezar resolviendo problemas más simples que nos ayuden a calcular lo que queremos. Se deberán completar las siguientes consignas:

1. Inscribirse en GitHub Classroom y obtener el código base del proyecto.
2. Registrar su nombre de usuario en el siguiente formulario: https://forms.gle/Lh6ZP533pz9pJkcHA
3. Completar los integrates del grupo en el archivo `INTEGRANTES.txt`
4. Implementar todas las funciones marcadas como **undefined** en el archivo `SopaDeLetras.hs`. Se sugiere implementarlas en el orden en que están definidas, ya que algunas pueden requerir usar funciones previas.

**IMPORTANTE:** Se pueden agregar funciones auxiliares en caso de ser necesario. Pero, se deberá respetar el perfil de los métodos ya definidos. Y NO ESTÁ PERMITIDO cambiar el nombre de funciones o archivos ya provistos por los docentes.

## Ejecución de Tests

En esta ocasión al realizar un push en el repositorio no se ejecutaran tests automatizados. Pero, si se provee un listado de tests que se pueden ejecutar de forma local en sus computadoras personales.
Por ello, en este proyecto se utiliza [cabal](https://www.haskell.org/cabal/) un sistema para crear y empaquetar bibliotecas y programas de Haskell, que debería estar instalado por defecto.

La ejecución de los tests es sencilla:

```bash
# Instalar el paquete HUnit (framework para ejecutar tests unitarios)
# Solo una vez debe ejecutarse
cabal install --lib HUnit

# Cada vez que se quiera ejecutar los tests
runhaskell test.hs
```

Además, en caso que se requiera se puede seguir utilizando ghci de forma clásica:

```bash
$ ghci
ghci> :load SopaDeLetras.hs
```

## Envío del proyecto: GitHub Classroom

Utilizaremos GitHub Classroom. Accede al link del trabajo práctico que te enviamos por Classroom y/ó Slack. Unite para tener acceso a la actividad. (Si es la primera vez que utilizas GitHub Classroom te pedirá que otorgues permisos para acceder a tu repositorio de GitHub.)

Para trabajar en los archivos del proyecto, es necesario crear una copia local en tu computadora, agregar tu solución en los archivos locales, y luego subir los cambios a GitHub.

- Abre tu terminal o línea de comandos. Elige un directorio de trabajo donde agregarás tu carpeta con el proyecto a editar y ejecuta el siguiente comando, tendrás una copia local del repositorio:

```
git clone <link de tu repositorio>
```

![git clone](/img/clone.png)

- Una vez clonado, utiliza el siguiente comando para entrar al directorio del proyecto:

```
cd <directorio del repositorio clonado (tu copia local)>
```

- Utiliza tu editor de código favorito (Visual Studio Code, Sublime Text, Atom, etc.) para abrir los archivos del proyecto y realizar los cambios necesarios.

- Git realiza un seguimiento de los cambios que realizas en los archivos. Para registrar estos cambios localmente, utiliza el comando “git add”.

```
git add <nombre-del-archivo>
```

- Cuando esté listo para subir, primero deberás “asegurar tus cambios” con el comando `commit`. Ete comando toma una “foto instantánea” de tu código y permite que tus cambios queden registrados en tu máquina. Deberás agregarle un mensaje descriptivo que identifique los cambios realizados, por ejemplo:

```
git commit -m “Agrego fn factorizar”
```

Es importante destacar que la operación commit no realiza los cambios en el repositorio remoto (el que está subido en gitHub). La operación commit solamente permite guardar los cambios en tu copia local.

- Para enviar todos tus cambios al repositorio remoto de gitHub, utiliza el comando “git push”

```
git push
```

NOTA: Si hiciste 5 commits en tu repositorio local, al hacer "git push" se enviaran todos los cambios hechos en esos 5 commits al repositorio remoto. Es decir el push envía TODOS los cambios realizados al repositorio remoto.

![git push](/img/push.png)

- Otros comandos útiles son

`git status`: permite visualizar el estado actual de tu repositorio (archivos modificados, listos para commit, etc).

`git log`: permite ver el historial de commits
