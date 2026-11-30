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
| **README.md** | El archivo principal que se ve nada más entrar en un repositorio y donde se explica qué es el proyecto. |
| **.gitignore** | Un archivo donde apuntas los ficheros o carpetas que quieres que Git ignore para no subirlos nunca a GitHub. |
| **LICENSE** | El archivo que indica qué permisos tiene la gente para usar, copiar o modificar tu código. |
| **Markdown** | Una forma rápida de dar formato a un texto normal (negritas, títulos, listas, tablas) usando símbolos como `#` o `*`. |
## El ciclo de trabajo

1. **Cambiar archivos:** Creas, editas o borras archivos dentro de la carpeta de tu proyecto en el ordenador.
2. **Preparar (`add`):** Seleccionas qué cambios de los que has hecho quieres incluir en el próximo guardado.
3. **Confirmar (`commit`):** Guardas esos cambios en el historial de Git escribiendo un mensaje que resuma qué has modificado.
4. **Subir (`push`):** Envías tus commits locales a GitHub para que se guarden también en la nube.

> Es mejor hacer commits cortos y explicar bien qué has cambiado en cada uno, porque si luego algo falla te ahorra muchísimo tiempo buscando el error.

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
```
- git config --list: Lo usé para ver la configuración de Git y comprobar qué usuario estaba logueado en el equipo.

- git init: Sirve para crear un repositorio local de Git desde cero en la carpeta donde estás.

- nano prueba.txt: Abre el editor de texto en la misma terminal para crear y editar el archivo prueba.txt.

- git add .: Pasa todos los archivos nuevos o modificados de la carpeta a la zona de preparación para el siguiente commit.

- git commit: Guarda los cambios en el historial. Si lo pones sin nada más, te abre el editor por defecto para escribir el mensaje (que a veces da error o lía un poco si no lo tienes configurado).

- git commit -m "Añadido comit inicial": Hace el commit directamente poniendo el mensaje entre comillas para evitar que se abra ningún editor.

- git push: Sube los commits que has hecho en tu PC al repositorio remoto en GitHub.

- gh: Ejecuta la herramienta de comandos de GitHub para poder gestionar cosas de tu cuenta desde la terminal.

- gh repo create gitnoviembre --private --source=. --remote=origin --push: Crea directamente en mi cuenta de GitHub un repositorio privado llamado gitnoviembre, lo enlaza con mi carpeta local y sube los cambios de una vez.
## Mi repositorio
![Mi repositorio](img/captura-repo.png)

## Qué me ha costado más
Al principio me costó un poco pillar por qué había que hacer add y commit por separado en vez de guardar el archivo y ya está.
## Lista de comprobación
Mirar qué usuario tenía logueado en Git.

- [x] Iniciar el repositorio local y hacer el commit inicial.

- [x] Crear el repositorio en GitHub desde la terminal y subirlo.

- [x] Hacer la captura y meterla en img/captura-repo.png.

- [ ] Completar el README.md.

- [ ] Mirar en Preview que se vea bien.

## Enlaces

- [Mi perfil de GitHub](https://github.com/mariosnchz)
- [Documentación oficial de Git](https://git-scm.com/doc)

