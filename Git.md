# Instalación
Tiene que bajarse algun cliente git.
Desde Linux: `apt-get install git`

# Comandos basicos
Solo detallo los comandos que vamos a usar siempre para commitear y updatear.

**Nota:** Recomiendo usar los comandos de git en la carpeta root del proyecto.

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
* `git add -p` Es un comando interactivo, te mustra cambio por cambio y vos elegis si agregarlo o no.


### git commit
Este comando hace el commit de lo que subimos hacie nuestro repositorio local.
`git commit -m "algun comentario"`

### git push
Este comando sube al repositorio remoto todos los commits.
* `git push origin master` sube todos los commits de master (no deberiamos usarlo)
* `git push origin mi_branch` Sube todos los commits de mi_branch a mi_branch del repositorio remoto
* `git push origin HEAD` Sube todos los commits del branch en donde estemos parados. 

# Paso a paso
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

# Cosas útiles
Archivo `.gitconfig` en este archivo pueden settear algunas cosas, como por ejemplo, para que no te pida el usuario cada vez que vas a hacer un push, podes settear esto <pre>
[user]
  
name = Marcelo Pasut

mail = pasutmarcelo@gmail.com

email = pasutmarcelo@gmail.com </pre>

Les paso como yo tengo configurado mi .gitignore
<pre>
[alias]
  ft = fetch
  ftp = fetch -p
  st = status
  stt = status -s
  sttt = status -s .
  ci = commit
  cim = commit -m
  ciam = commit -a -m
  unstage = reset HEAD
  uncommit = reset --soft HEAD^
  br = branch
  bra = branch -a
  co = checkout
  cob = checkout -B
  df = diff
  l = log --graph --color --decorate=short
  lg = log --stat
  up = pull --rebase origin master
  upwith = pull --rebase origin
#  udeleteallremotemerged = branch -r --merged master | sed 's/ *origin///' | grep -v 'master$' | xargs -I% git push origin :%
  lsremotemerged = branch -a --merged|grep -v 'remotes/origin/HEAD'|grep -v remotes/origin/master|grep -v ^'*'
  dc = diff --cached
  ph = push origin HEAD
  phf = push origin HEAD -f
  #cleanmb = branch --merged |grep -v "*" |xargs -n 1 git branch -d
[color]
  ui = auto

[color "branch"]
  current = yellow reverse
  local = yellow
  remote = green

[color "diff"]
  meta = yellow bold
  frag = magenta bold
  old = red bold
  new = green bold

[color "status"]
  added = yellow
  changed = green
  untracked = cyan

[user]
  name = Marcelo Pasut
	mail = pasutmarcelo@gmail.com
  email = pasutmarcelo@gmail.com

[core]
  editor = vim

[includeIf "gitdir:~/informatica1/"]
    path = ~/informatica1/.gitconfig
</pre>

# Para no tener que poner usuario y password
* **Generar SSH key:** Escribir el siguiente comando: <pre>ssh-keygen -t rsa -C "your_email@youremail.com"</pre>
* **Copiar la Key:** Es todo el archivo "id_rsa.pub" que aparece en la ruta que dice. Abrir el archivo con un editor de texto y copiar **TODO** exactamente.
* **Agregar la KEY a github:** acá: [[https://github.com/settings/ssh]], seleccionar (en el menu de la izquierda) SSH and GPG Keys,  y agregar una nueva key, en "New ssh Key" hay que poner el contenido del archivo "id_rsa.pub" generalmente se encuentra la carpeta "~/.ssh"
* **Configurar Usuario:** ir a la consola de git y ejecutar el comando <pre>git congig --global user.mail "tumail"</pre>

**Nota:** Tanto `.gitconfig` como `.ssh` son archivos ocultos.