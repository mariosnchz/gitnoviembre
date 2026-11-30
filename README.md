# Mi primer repositorio
## Mis primeros pasos git


# Práctica de Git y GitHub

**Mario Sánchez Marín**
## Qué es Git y qué es GitHub

Git es el programa que instalas en tu ordenador para llevar el control de las versiones de un proyecto. Sirve para ir guardando distintos puntos de tus archivos mientras trabajas; así, si más adelante te equivocas o borras algo sin querer, puedes volver atrás y recuperar cómo estaba antes sin perder todo lo que llevabas hecho.

Por otro lado, GitHub es una web donde subes esos proyectos que tienes guardados con Git. Te vale tanto para tener una copia de seguridad en la nube como para enseñar lo que haces o trabajar en grupo con otras personas en el mismo código.

La diferencia principal es que Git funciona en local dentro de tu propio PC (de hecho, puedes usarlo perfectamente *sin tener internet*), mientras que GitHub es la plataforma online donde alojas esos repositorios para tenerlos disponibles desde cualquier sitio.

## Glosario

| Término | Explicación con mis palabras |
| :--- | :--- |
| **Repositorio (`repo`)** | La carpeta donde está metido todo el proyecto junto con el registro de todos los cambios que se han ido haciendo. |
| **Commit** | Un punto de guardado que haces en un momento concreto para dejar fijado cómo están los archivos, con una nota corta de lo que has tocado. |
| **Historial** | La lista de todos los commits que se han ido guardando, ordenados desde el último que hiciste hasta el primero. |
| **Clone** | Bajarte a tu ordenador por primera vez una copia completa de un repositorio que está subido en GitHub. |
| **Push** | Subir a GitHub los commits nuevos que tienes guardados en tu PC para que se actualice la copia de internet. |
| **Pull** | Traerte a tu ordenador los cambios nuevos que haya en GitHub y que tú todavía no tienes en tu carpeta. |
| **origin** | El nombre corto que usa Git por defecto para referirse a tu repositorio remoto de GitHub. |
| **Stage (preparar)** | El paso intermedio donde eliges qué archivos modificados quieres meter en el siguiente commit antes de guardarlo. |
| **Rama (`branch`)** | Una línea de trabajo aparte para hacer pruebas o añadir cosas nuevas sin tocar la versión principal (`main`). |
| **Merge** | Juntar los cambios que has hecho en una rama dentro de otra para unir el trabajo. |
| **Pull request (PR)** | Una petición en GitHub para que se revisen tus cambios antes de juntarlos con otra rama. |
| **Conflicto** | El fallo que salta cuando dos cambios distintos tocan justo la misma línea de un archivo y Git te pide que elijas cuál vale. |
| **Fork** | Hacerte una copia propia en tu cuenta de GitHub de un repositorio de otra persona para poder modificarlo sin cambiar el original. |
| **Issue** | Una especie de nota o tarea pendiente dentro del repositorio en GitHub para apuntar errores o mejoras que hay que hacer. |
| **Release** | Una versión ya terminada y etiquetada del proyecto (por ejemplo, `v1.0`) lista para publicar. |
| **README.md** | El archivo principal que se ve nada más entrar en un repositorio y donde se explica qué es el proyecto. |
| **.gitignore** | Un archivo donde apuntas los ficheros o carpetas que quieres que Git ignore para no subirlos nunca a GitHub. |
| **LICENSE** | El archivo que indica qué permisos tiene la gente para usar, copiar o modificar tu código. |
| **Markdown** | Una forma rápida de dar formato a un texto normal (negritas, títulos, listas, tablas) usando símbolos como `#` o `*`. |
| **GitHub Pages** | Un servicio gratuito de GitHub con el que puedes publicar un repositorio como si fuera una página web. |

## El ciclo de trabajo

1. **Cambiar archivos:** Creas, editas o borras archivos dentro de la carpeta de tu proyecto en el ordenador.
2. **Preparar (`add`):** Seleccionas qué cambios de los que has hecho quieres incluir en el próximo guardado.
3. **Confirmar (`commit`):** Guardas esos cambios en el historial de Git escribiendo un mensaje que resuma qué has modificado.
4. **Subir (`push`):** Envías tus commits locales a GitHub para que se guarden también en la nube.

> Es mejor hacer commits cortos y explicar bien qué has cambiado en cada uno, porque si luego algo falla te ahorra muchísimo tiempo buscando el error.

## Comandos que he usado
![Mi repositorio](img/captura-repo.png)
```bash
git config --list
git init
nano prueba.txt
git add .
git commit -m "Añadido comit inicial"
git push
gh
gh repo create gitnoviembre --private --source=. --remote=origin --push

