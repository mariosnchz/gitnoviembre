# Mi primer repositorio
## Mis primeros pasos git


**Mario Sánchez Marín**

## Qué es Git y qué es GitHub

Git es un sistema de control de versiones que se instala en tu propio ordenador para llevar un registro detallado de todos los cambios que haces en los archivos de un proyecto. Funciona como una especie de máquina del tiempo: te permite guardar distintas versiones de tu trabajo y volver atrás si cometes algún error o quieres probar algo nuevo sin romper lo que ya funciona.

Por otro lado, GitHub es una plataforma web en la nube donde puedes subir los proyectos que gestionas con Git. Sirve tanto para tener una copia de seguridad en internet como para compartir tu código con otras personas y colaborar en equipo desde cualquier lugar.

La diferencia principal es que **Git es la herramienta local** que rastrea el historial en tu equipo, mientras que **GitHub es el servicio online** que aloja esos proyectos. Aunque suelen ir de la mano, *Git funciona de manera totalmente independiente sin necesidad de tener conexión a internet*.

## Glosario

| Término | Explicación con mis palabras |
| :--- | :--- |
| **Repositorio (`repo`)** | Es la carpeta principal de un proyecto donde se guardan tanto los archivos como todo el historial de cambios realizados. |
| **Commit** | Es como sacar una foto del estado actual de tus archivos en un momento concreto para dejarlo guardado en el historial. |
| **Staging Area (Zona de preparación)** | Es el paso intermedio donde seleccionas y preparas los archivos modificados antes de guardarlos definitivamente en un commit. |
| **Rama (`branch`)** | Es una línea de trabajo independiente que te permite desarrollar nuevas funciones sin afectar a la versión principal del proyecto. |
| **Main** | Es el nombre que recibe por defecto la rama principal y estable de un repositorio. |
| **Push** | Es la acción de enviar los commits que has guardado en tu ordenador hacia el repositorio remoto en GitHub. |
| **Pull** | Es el proceso contrario al push: descargar los cambios nuevos que hay en GitHub para actualizar tu copia local. |
| **Clonar (`clone`)** | Es descargar por primera vez una copia completa de un repositorio que está en internet a tu ordenador. |

## El ciclo de trabajo

1. **Modificar:** Creas, editas o borras archivos dentro de la carpeta de tu proyecto en el ordenador.
2. **Preparar (`add`):** Seleccionas los cambios que quieres incluir en la siguiente versión pasándolos a la zona de preparación.
3. **Confirmar (`commit`):** Guardas esos cambios preparados en el historial local escribiendo un mensaje claro que explique qué has hecho.
4. **Subir (`push`):** Envías tus nuevos commits al repositorio remoto en GitHub para que queden respaldados y visibles en la nube.

> Un buen mensaje de commit hoy te ahorrará horas de dolores de cabeza cuando tengas que revisar el proyecto dentro de unos meses.

## Comandos que he usado

```bash
git config --list
git init
nano prueba.txt
git add .
git commit -m "Añadido comit inicial"
git push
gh
gh repo create gitnoviembre --private --source=. --remote=origin --push
