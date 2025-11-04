CURSO DE GIT Y GIT HUB 

Alumna: Abril Guerrero Perez 

 

¿QUE APRENDI DEL VIDEO? 

Aprendí que Git sirve para llevar una administración y seguimiento de un proyecto en el caso de agregar, eliminar, o modificar algún archivo de proyecto. También ayuda a ver a detalle cual fue lo que se modificó y tiene la función que permite regresar el cambio que se hizo y a recuperar archivos con distintos comandos. 

 

¿QUE COMANDOS USE? 

En primera use los comandos git.user para introducir mi nombre y mi correo: 

 

 

 

Despues de indicar el directorio donde iba a trabajar y de crear las carpetas 	correspondientes inicialice el repositorio con $git init. 

 

Posteriormente, use el comando $git status, que sirve para ver el estado actual 	del repositorio, y cuales están listos para confirmar y cuales no. 

 

 

Confirme el archivo a trabajar con $git add . 

 

 

Despues, comencé a ver cómo era trabajar con git y modifique el archivo index.html y lo tomo como otro archivo, entonces tuve que volver a confirmarlo. Tambien agregue un comentario que describe el cambio hecho en el documento 	con el comando $git commit –m “comentario” 

 

 

Con el comando $git diff pude ver los cambios que se hicieron en el archivo: 

 

Use $git checkout .  para regresar la modificación  

 

En este caso, borre el titulo y se regreso correctamente 

 

 

Despues de hacer varias pruebas con esos mismos comandos en un mismo 	archivo ahora pase con las pruebas en otras carpetas. 

 

Use el comando $git add css/*.css que sirve para agregar todos los archivos 	con extensión .css que estan dentro de la carpeta css al área de preparación y 	trabajar con ellos. 

 

 

Cree un archivo con extensión scss para probar el comando $git reset 		css/*.scss. Este comando sirve para quitar del area de preparación todos los 	archivos con esa extensión dentro de la carpeta css sin borrar sus cambios 

 

 

Probe el comando $git log que sirve para ver el historial de commits en el 		repositorio 

 

 

Con $hit help ___ ayuda a ver la documentacion de alguno de los  

Comandos como, por ejemplo, commit  y lleva automaticamente a la 		documentación 

 

 

 

Para poder usar algún comando con otro nombre se usa la siguiente estructura: 

$git config - -global alias.nombreQueSeQuieraAsignar 	“nombreOriginalDelComando” 

 

 

Use el $git mv que sirve para poder modificar nombres de archivos 

 

 

$git rm sirve para eliminar archivos del repositorio y prepararlos para que 		la eliminación se registre 

 

 

Para poder revertir alguma modificación se usa el $git log para ver el codigo de la 	modificación y porteriormente ingresarb el comando $git reset - -hard 		codigoDeLaModificacion 

 

 

$git reflog es una forma simplificada de ver los commit, tambien muestra las 	ramas y/o resets 

 

Otra forma parecida es: $get log - -oneline- - decorate - -all - -graph, pero solo 	muestra los commit 

 

 

¿QUE DIFICULTADES ENCONTRE? 

La única dificultad que encontré fue que no encontraba el directorio donde de guardaban los archivos, pero investigué y con el comando pwd pude ver la dirección 

 