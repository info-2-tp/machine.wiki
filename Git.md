# Instalación
Tiene que bajarse algun cliente git.
Desde Linux: `apt-get install git`

# Comandos basicos
Solo detallo los comandos que vamos a usar siempre para commitear y updatear.
** Nota:** Recomiendo usar los comandos de git en la carpeta root del proyecto.

### git status
Para saber si la carpeta en la que estamos está siendo administrada por git, usar el comando :`git status`, este comando te va a dar información de estado de tu carpeta, el espacio de staging y de el repositorio local.

### git clone
Lo tenemos que usar solo la primera vez, este comando se hace una copia del repositorio remoto en la carpeta donde estas, por ejemplo en este caso sería:
`git clone git@github.com:info-2-tp/machine.git` este comando te generará la carpeta **machine**, si entras a la carpeta y haces `git status` te va a mostrar el repositorio local.

### git branch
Este comando sirve para ver, o crear ramas, cuando trabajemos en alguna tarea vamos a hacerlo en una rama separada.

`git branch`: Te muestra en que branch estas, por defecto es **master**

`git branch <mi_branch>`: crea el branch <mi_branch> en el estado actual, por ejemplo, si estoy parado en master y hago `git branch saraza`, git me va a crear un branch llamado "saraza" identico a master. 

**Que es una rama?** Una rama es una copia de un repositorio en un momento dado, que puede evolucionar en paralelo con la rama principal (master), cuando trabajemos en una tarea vas a poder hacer commits y push sin tener problemas de conflictos, porque basicamente cada uno va a estar trabajando en un repositorio<sup>1</sup> diferente. Después cuando se hace un merge, se juntan las dos ramas nuevamente (la rama master y la que estabas trabajando)

<sup>1</sup>En realidad no es un repositorio distinto, pero si, se abre una historia diferente de commits.

Para entender mas sobre branches (ramas) ver este link [Branches](https://es.atlassian.com/git/tutorials/using-branches)

### git checkout
Este comando se usa para varias cosas, pero nosotros solo lo vamos a usar para cambiar de branch en el que estamos.
Este comando lo tenemos que hacerlo una sola vez para bajarnos el proyecto, los parametros se los paso una vez tengamos el proyecto subido.
<pre>
git checkput
</pre>
### add
Este comando sube todos nuestros cambios a nuestro repositorio local desde la carpeta root del proyecto.
<pre>
git add --all
</pre>
Si queremos subir solo algunos archivos o carpetas, nos tenemos que dirigir a la carpeta que lo contiene y:
<pre>
git add file1, file2, carpeta
</pre>
### commit
Este comando hace el commit de lo que subimos hacie nuestro repositorio local.
<pre>
git commit -m "algun comentario"
</pre>
### pull
Este comando me trae a mi repositorio local todos los cambios subidos por los demas integrantes del equipo.
Seria como el "update" o "up" de SVN.
<pre>
git pull origin master
</pre>
"master" es el head del proyecto, si en algun momento tenemos que trabajar sobre un branch ahi va el nombre del branch
### push
Este comando sube al master todos nuestros cambios.
Seria como el "commit" de SVN.
<pre>
git push origin master
</pre>
### Paso a paso
Si solo queremos hacer un update tenemos que hacer un solo paso
Ir a la carpeta del proyecto y hacer un <pre>git pull origin master</pre>
Si queremos subir algo, en ese orden:
* git add --all
* git commit -m "bug fix"
* git pull origin master
* git push origin master

### Manual
Si quieren saber mas, acá está el manual: [[http://schacon.github.com/git/gittutorial.html]]

***

## Maven
Maven es una muy potente herramienta de construcción de proyectos, esta herramienta nos ayuda a armar los entregables y a configurar todas las dependencia entre proyectos y bibliotecas, asi como las configuraciones para los diferentes ambientes.
Incluso hasta puede hacerte el deploy.

### Instalación
Se lo pueden bajar desde acá: [[http://maven.apache.org/download.html]], cualquiera que sea version 3.
Solo tienen que descomprimirlo y settear las variables de entorno.
M2_HOME: es la ruta a la carpeta root de maven
PATH: tienen que agregar la carpeta "bin" seria "%M2_HOME%/bin"

### Uso
Para los que no se van a encargar de la arquitectura (las nenas) solo van a usar dos comandos.
Comando que compila e instala el proyecto
<pre>mvn clean install</pre>

El proximo no se usa siempre, solo se usaria al principio o cada vez que se modifique algo relacionado con la construcción del proyecto.
Es el comando que genera la metadata para transformarlo en un proyecto eclipse, para poder usar el IDE
<pre>mvn eclipse:eclipse</pre>

### Manual
El manual es muy completo e interminable pero pueden ver el quick start: [[http://maven.apache.org/users/index.html]]

***

## Eclipse
### Instalación
Solo se lo tienen que bajar y descomprimir
Tienen que instalarse la version JEE por que vamos a usar la Web tools platform (wtp).

### Android Plugin
**Nota:** seguramente primero tienen que instalarse el SDK que está explicado abajo.
Se van a tener que instalar el plugin de Android, lo pueden instalar siguiendo los pasos despues de haber lebantado eclipse
* Help --> Install new software
* En Work with: boton add
* En el cuadro de dialogo, en name: "ADT" y en location: https://dl-ssl.google.com/android/eclipse/
* seleccionan todo y siguen con los siguientes pasos.

### M2Eclipse plugin
Si quieren tambien pueden bajarse este plugin, para poder usar maven desde eclipse.

***

## ADK (SDK de android)
Ya viene con el AVD para poder crear emuladores de dispositivos.
### Instalación
Se lo pueden bajar de acá: [[http://developer.android.com/sdk/index.html]]
Los pasos para la instalación estan acá: [[http://developer.android.com/sdk/installing.html]] jeje
A la hora de seleccionar las plataforma seguramente vamos a estar usando las versiones 2.x o 4.x
La 1.x es para dispositivos viejos (no touch)
La 2.x es para celulares
la 3.x es para tablets
y la 4.x es para tablests y celulares
