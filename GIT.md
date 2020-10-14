-----**CONSIDERACIONES**-----

-> Primero que todo, instalar GIT: https://git-scm.com/downloads
-> Diferenciar repositorio local de repositorio remoto. Lo mismo con las ramas: si creo una rama local, no estoy creando rama remota, y viceversa.
-> Git es un mundo, como cada tecnología. Asique esto es tan solo la punta del iceberg. (Y yo no conozco todo el iceberg jaja)



-----**INTEGRAR REPO AZURE DEVOPS**-----

Varios caminos que conducen a Roma jaaja

1) Inicializar repo local y empujar a repo remoto _(si el repo remoto no fue inicializado, es decir, está vacío -ni siquiera un readme-)_

	- Pararse en carpeta donde esta el/los proyectos a gestionar por git
	
	`-> git init`

        `-> git remote add origin UrlRepoVacioDevOps`

	`-> git add .`

	`-> git commit -m "first commit"`

	`-> git push`

	_(alerta de rama no trackeada)_

       `-> git push --set-upstream origin master`
	
	LISTO
	- La próxima vez, comandos básicos de trabajo: 
		-> git pull 		_(antes de empezar a trabajar para traerse todo en caso que hubiera cambios en remoto)_
		
        Al terminar mi jornada, la tarea, o querer guardar para asociar el commit con cierta task de azure devops, hacemos:
		-> git add . 		_(el punto indica que agregamos todos los cambios al commit. Se pueden deshacer, o incluir solo los archivos que se quiera, explicitandolo)_
		-> git commit -m "message commit"
		-> git push
		
2) Iniciar repo remoto, clonar a local, y empezar a trabajar desde ahi. Si ya se tenía cosas trabajadas, copy paste adentro del repo. 

	- En Azure DevOps, si crearon un repo vacío, hacer clic en Initialize, lo cual inicia el repo con un README. Si lo crearon ya con el README, saltear paso.
	- Obtener url del repo, el cual se obtiene en el botón clone, en la zona superior derecha.
	
	- Pararse en la carpeta local donde se quiere setear el repo, con git bash, o en vs code.
	-> git clone UrlRepoDevOps
	
	LISTO
	
3) Situación en la que iniciaste un repo local, y también tenes un repo remoto con contenido (aunque sea solo el README, pero tiene contenido).
	- Se supone que ya alguna vez hiciste un git init en el repo local _(verificar con carpeta oculta .git)_, y tenes cierto contenido _(proyecto, notebooks, apis, doc, etc)_.
	- Se supone que ya tenes un cierto contenido en el repo remoto _(aunque fuera solo el README, pero podrías tener de todo)_. 
	
	Como combinar dos repos que vienen siendo distintos?
	
	-> Podrías simplemente hacer el caso 2 en otra carpeta, y meter copy paste del contenido de tu repo local, a la nueva carpeta _(donde ya tambien tenes un repo local, pero que esta trackeado al remoto)_.
	
	ó 
	
	-> git remote add origin UrlRepoDevOps
	-> git push 
	_(alerta de rama no trackeada)_
	-> git push --set-upstream origin master
	_(traerá un error, de que no hay match entre ramas. Esto es porque hay contenido en remoto, que no tenes en local. No podes subir contenido, hasta no tener al menos todo lo remoto en local)_.
	-> git pull origin master 			_(dando por sentado que estas en master local, le pedis que te traiga todo lo de master remoto y lo combine con lo que tenes en local)_.
	-> git status 					_(no lo mencione antes, pero sirve en cualquier paso para revisar en que estado esta el repo -cambios hechos, cambios agregados al commit, etc)_.
	Con git status, ahora debería aparecer listado los archivos que tenes en local pero no en remoto, y ni aparecer los que estan en ambos, justamnete por esa razón. No hay nada nuevo _(salvo que lo modifiques)_.
	
	Y ahora el clásico:
	-> git add . 
	-> git commit -m "commit message"
	-> git push
	_(alerta de rama no trackeada)_ Esto es porque si bien trajiste lo de la rama remota, no significa que las hayas sincronizado, asociado, etc. Ahora si usar el comando que recomienda por linea de comandos.
	-> git push --set-upstream origin master



-----**ANTES DE COMENZAR MI JORNADA**-----
- Siempre es importante actualizar el repo local, porque alguien puede haber subido cambios a remoto, y traerá problemas al momento de realizar push, o merge
	-> git pull _(me traigo el repo actualizado, con o sin cambios)_.



-----SUBIR CAMBIOS-----
- Esto es mas de lo mismo que ya vinimos viendo:

	-> git status
	-> git add .  ó  git add nombreArchivos
	-> git commit -m "mensaje del commit"
	-> git push 



-----**POLÍTICAS DE RAMAS**-----

- Se suele usar ciertas ramas con objetivos específicos. Aunque hay muchos criterios, este suele ser el mas utilizado:
		-> rama master: Solo se suben versiones productivas. Suele haber pipelines configurados a esta rama, para que todo lo que se sube actualice (implemente) los ambientes de producción.
		-> rama testing: es opcional. Suele tener pipelines asociados para implementar en ambientes de testing (idénticos a producción). Sirven para evaluar como impactarían los cambios en producción.
		-> rama develop: Suele hacer de rama de combinación. En esta rama se unen distintas ramas de trabajo, se integran y se realizan pruebas de esas integraciones.
		-> rama feature_blabla o issue_blabla o task_blabla: el blabla sería la tarea específica que se realiza. Una acción de back, front, docker, etc. Una por tarea. Ej: feature_loginUsuarios. Estas ramas son las que luego se fusionan/mergean a develop.
		-> rama hotfix_blabla: cuando hay que resolver URGENTE un problema en producción. Blabla sería el motivo o causa del problema que se tiene que resolver. Una vez resuelto, se mergea a Testing (opcional),
		se evalúa el impacto y si resuelve el problema, y luego se mergea a master y finalmente a develop para que quede actualizada la rama de desarrollo.
		
		
		
-----**MERGEO DE RAMAS**-----

- Me paro en la rama destino donde quiero que se combinen los cambios, y hago referencia a la rama origen de donde quiero que vengan los cambios.

Ej.: hice un cambio en feature_recuperarContraseña, y quiero mergear a develop. 
	
		-> git checkout develop 	_(me paro en develop)_
		-> git merge feature_recuperarContraseña
		_(si tengo algún conflicto, resolver en IDE)_
		-> git status para confirmar que no quedan conflictos
		Hasta acá mergeamos en local. Pero esto no impacto en remoto aún. Entonces usamos los comandos de -----SUBIR CAMBIOS-----
		-> git add .
		-> git commit -m "merge from feature_recuperarContraseña"
		-> git push
		


-----**ME EQUIVOQUE EN EL MENSAJE DEL COMMIT / NO ME GUSTA EL MENSAJE DEL COMMIT**-----
- Esto obviamente se puede hacer antes del push. Luego del push ya esta todo confirmado y enviado a remoto.
		-> git commit --amend -m "New commit message." 



-----**QUE RAMAS EXISTEN?**-----
		-> git branch 		_(lista ramas locales)_
		-> git branch -a 	_(lista ramas locales y remotas)_
		


-----**QUIERO CREAR UNA RAMA**-----
- Primero que todo, pararse desde la rama desde la cual quiero abrir la nueva:
Por ej.: Tengo solo master y testing, quiero crear develop a partir de master.

	-> git checkout master 		_(me aseguro pararme en master)_
	-> git branch develop 		_(creo rama develop a partir de master)_
	(Pero sigo parado en master aún.)
	-> git checkout develop 	_(para pararme en mi nueva rama)_


-----**QUIERO ELIMINAR RAMAS, HAY DEMASIADAS, MUCHAS VIEJAS SIN SENTIDO**-----
	-> git branch -d nombreBranch 				_(elimino branch local)_
	-> git push origin --delete nombreBranch 		_(elimino branch remota)_



-----**ACTUALIZAR GIT**-----
git update-git-for-windows



-----**ESTRATEGIA PARA VOLVER A COMMIT ANTERIOR**-----
Supongamos que estamos en develop, y quiero volver 2 commits atrás. Lo que tengo que hacer es buscar el ID del commit, pararme sobre el, abrir una rama a partir de el, 
y usar una estrategia llamada "ours" para "pisar" develop con el contenido del commit anterior (pero no me pararía en ese commit, sino que genero un nuevo commit, con igual contenido al anterior).

	-> git checkout develop 		_(me paro en develop)_
	-> git log 				_(veo el historial de commits con sus IDs. Identifco el que busco)_
	-> git checkout idCommit 		_(me paro en el commit al que quiero volver)_
	-> git branch nuevaRama			_(creo una rama a partir del commit)_
	-> git checkout nuevaRama 		_(me paro en la nuevaRama que en realidad viene a ser idéntica a develop en un commit anterior)_
	-> git merge -s ours develop	        _(le estoy indicando que voy a realizar un merge sabiendo lo que tiene develop pero ignorandolo. Es decir, se le va a dar bola al contenido/historial de nuevaRama)_
	-> git checkout develop 		_(me paro en develop)_
	-> git merge nuevaRama			_(mergea nuevaRama -commit anterior- sobre develop, pisando todo el contenido, pero creando un nuevo commit. No vuelva al commit anterior, sino que crea uno nuevo con el mismo contenido -no es lo mismo-)_
	Listo, ahora en develop estoy en un nuevo commit, pero que es idéntico a un commit anterior al que quería volver
	No olvidar que todo esto se produjo en local. Faltarian los siempre útiles: git add . / git commit -m "regreso a commit idCommit" / git push
	
-----**OTROS UTILES**-----

Dejar de rastrear docs o carpetas
$ git rm --cached -r VecindApp/bin


git branch | grep "<pattern>"  --> Veo ramas que cumplen cierta expresion regular (ejemplo "task_")
git branch -a | grep "<pattern>" --> lo mismo con ramas remotas
git branch | grep "<pattern>" | xargs git branch -D --> Eliminacion de ramas multiples.

asociar nombre a repo remoto
git remote add pb https://github.com/paulboone/ticgit
git clone pb

