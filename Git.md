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
Este comando se usa para varias cosas, pero nosotros solo lo vamos a usar para cambiar de branch en el que estamos. **Importante** Tenemos que crear un nuevo branch para cada tarea que tengamos.

`git checkout mi_branch` Nos paramos en el branch **mi_branch**, a partir de acá vamos a estar trabajando en el branch **mi_branch**.

### git pull
Se usa para bajarse todos los cambios que hay en el repositorio remoto.
`git pull origin master` este comando se trae todo lo que está en el branch master del repositorio remoto.

**Nota:** Hay que tener cuidado de traerse en el branch en el que estamos para no hacer lio, antes de hacer un pull, verificar en que branch estamos haciendo `git branch`.

**Importante:** Siempre deberiamos tener el branch **master** actualizado, no es tan importante mantener actualizado los demas branches.

**Nota:** **origin** es una forma de decirle a que repositorio remoto estamos apuntando, origin es el repositorio remoto por defecto, pero podriamos tener otros repositorios remotos, nosotros solo vamos a usar origin.

### git add
Este comando agrega los cambios al **stage**, esos cambios que se agregan al stage son los que van a entrar en el commit. Podriamos no querer commitear todos los cambios.

* `git add .` Agrega todos los archivos que están en la carpeta actual y los de sus carpetas hijas.
* `git add archivo` Agrega solo el archivo _archivo_
* `git add -p' Es un comando interactivo, te mustra cambio por cambio y vos elegis si agregarlo o no.


### git commit
Este comando hace el commit de lo que subimos hacie nuestro repositorio local.
`git commit -m "algun comentario"`

### git push
Este comando sube al repositorio remoto todos los commits.
* `git push origin master` sube todos los commits de master (no deberiamos usarlo)
* `git push origin mi_branch` Sube todos los commits de mi_branch a mi_branch del repositorio remoto
* `git push origin HEAD` Sube todos los commits del branch en donde estemos parados. 

### Paso a paso
1. Al comenzar una tarea
   * `git pull origin master`
   * `git branch mi_branch`
   * `git checkout mi_branch`
2. Hacer lo que tengamos que hacer y luego
   * `git add .`
   * `git commit -m "algun comentario"
   * `git push origin mi_branch` o `git push origin HEAD`
3. Al terminar (no trabajamos mas en mi_branch
   * `git checkout master`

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
