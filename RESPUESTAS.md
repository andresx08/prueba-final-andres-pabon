# Respuestas

## 1. ¿Qué diferencia hay entre un fork, un clon y una rama?
Copia completa de un repositorio en tu cuenta remota (por ejemplo, en GitHub o GitLab) para trabajar sin alterar el original.

Clon (git clone): Descarga de un repositorio remoto a tu máquina local junto con su historial.

Rama (git branch): Línea de desarrollo independiente dentro de un mismo repositorio para probar cambios o funciones sin afectar la rama principal.
## 2. ¿Cuándo se usa `git revert` y cuándo `git reset --soft`?
git revert: Crea un nuevo commit que deshace los cambios de un commit anterior. Es seguro en ramas compartidas o públicas porque no reescribe el historial.

git reset --soft: Mueve el puntero de la rama a un commit anterior sin borrar los cambios del directorio ni del staging area. Útil en local para rehacer o agrupar commits antes de subirlos.
## 3. Si la versión es 1.2.0, ¿qué versión sigue al agregar una función? ¿Y al corregir un error?
Al agregar una función (retrocompatible): 1.3.0 (incrementa el número MINOR y reinicia PATCH a 0).

Al corregir un error (retrocompatible): 1.2.1 (incrementa el número PATCH).
## 4. ¿Para qué sirve un pull request y por qué debe revisarlo otra persona?
Para qué sirve: Solicita integrar cambios de una rama (o fork) hacia otra rama destino, centralizando discusión, pruebas automatizadas y aprobación antes de fusionar.

Por qué debe revisarlo otra persona: Reduce errores y bugs, valida la legibilidad y el cumplimiento de estándares, detecta casos borde y reparte el conocimiento del código en el equipo.
## 5. ¿Qué archivos se deben mantener fuera del repositorio y cómo se hace? 
Qué excluir: Credenciales, claves API y archivos .env, carpetas de dependencias (node_modules/, vendor/), archivos compilados o de caché, y datos sensibles o temporales.

Cómo hacerlo: Añade las rutas o patrones al archivo .gitignore en la raíz del proyecto. (Si un archivo ya se había subido antes, primero quítalo del índice con git rm --cached <archivo> y haz commit).