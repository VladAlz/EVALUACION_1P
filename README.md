# Universidad [Universidad Tecnica de Ambato]  
## Facultad de [Ingenieria en Sistemas Electronica e Industrial]  
### Carrera de [Software]  

**Asignatura:** Manejo y Configuración de Software  
**Nombre del Estudiante:** Vladimir González
**Fecha:** 08/04/2026

---

# Evaluación Práctica de Git y GitHub

## Instrucciones Generales

- Cada pregunta debe ser respondida directamente en este archivo **(README.md)** debajo del enunciado correspondiente. 
- Es importante que se coloque capturas de pantalla como evidencia de la parte práctica. Se recomienda crear una carpeta `images/` para almacenar las capturas de pantalla.
- Cada respuesta debe ir acompañada de uno o más **commits**, según se indique en cada pregunta.
- Cuando se indique, deberán realizarse acciones prácticas dentro del repositorio (como creación de archivos, ramas, resolución de conflictos, etc.).
- Cada pregunta debe estar **etiquetada con un tag**, únicamente en el commit final correspondiente, con el formato: `"Pregunta 1"`, `"Pregunta 2"`, etc.

---

## Pregunta 1 (1 punto)

**Explicar la diferencia entre los siguientes conceptos/comandos en Git y GitHub:**

- `git clone`  
- `fork`  
- `git pull`

### Parte práctica:

- Realizar un **fork** de este repositorio en la cuenta personal de GitHub del estudiante.
- Luego, realizar un **clone** del fork en el equipo local.
- En este README, describir el proceso seguido:
  - ¿Cómo se realizó el fork?
  - ¿Cómo se realizó el clone del fork?
  - ¿Cómo se verificó que se estaba trabajando sobre el fork y no sobre el repositorio original?
- Realizar en la rama `main` todo lo que corresponde a esta pregunta.

**📝 Respuesta:**
* **git clone:** Es un comando que descarga una copia exacta y completa de un repositorio remoto a la máquina local del desarrollador.
* **fork:** Es una funcionalidad de GitHub (no de Git) que crea una copia independiente de un repositorio ajeno en tu propia cuenta de GitHub, permitiendo hacer cambios sin afectar el proyecto original.
* **git pull:** Es un comando que descarga las últimas actualizaciones del repositorio remoto y las fusiona inmediatamente con la rama local en la que estás trabajando.

**Proceso seguido:**
1. **Fork:** Fui al repositorio original en GitHub y presioné el botón "Fork" en la esquina superior derecha para llevarlo a mi cuenta.
2. **Clone:** En mi terminal, ejecuté el comando `git clone https://github.com/VladAlz/EVALUACION_1P.git` para descargarlo a mi computadora.
3. **Verificación:** Ejecuté `git remote -v` en la terminal. Comprobé que las URLs de fetch y push apuntaban a mi usuario (VladAlz) y no al repositorio original.

![Evidencia P1 - Fork](images/p2_remote.png)
![Evidencia P1 - Git Remote](images/p1_remote.png)
<!-- Escribe aquí tu respuesta a la Pregunta 1 -->

---

## Pregunta 2 (1 punto)

**Configurar un archivo `.gitignore` para que ignore:**

- Todos los archivos con extensión `.log`.
- Una carpeta llamada `temp/`.
- Todos los archivos `.md` y `.txt`de la carpeta `doc/`. (Probar agregando un archivo `prueba.md` y un archivo `prueba.txt` dentro de la carpeta y fuera de la carpeta.)

### Requisitos:

1. Realizar un **primer commit** que incluya únicamente el archivo `.gitignore` con las reglas de exclusión definidas.
2. Realizar un **segundo commit** que incluya las creación de los archivos de prueba.
2. Realizar un **tercer commit** donde se explique en este README la función del archivo `.gitignore` y se muestre evidencia de que los archivos y carpetas indicadas no están siendo rastreadas por Git.

**Importante:**  
- Solo el **tercer commit** debe llevar el **tag `"Pregunta 2"`**.

**📝 Respuesta:**

El archivo `.gitignore` sirve para decirle a Git qué archivos o carpetas no debe rastrear ni subir al repositorio (como archivos temporales, contraseñas o registros de errores). Como se ve en la captura, al ejecutar `git status`, Git ignora completamente los archivos `prueba.md` y `prueba.txt` creados dentro de la carpeta `doc/`.

![Evidencia P2 - Git Status](images/p2_status.png)

<!-- Escribe aquí tu explicación y evidencia para la Pregunta 2 -->

---

## Pregunta 3 (2 puntos)

**Utilizar Git Flow para desarrollar una nueva funcionalidad llamada `ingresar-encabezado`.**

### Requisitos:

- Inicializar el repositorio con Git Flow, utilizando las ramas por defecto: `main` y `develop`.
- Crear una rama de tipo `feature` con el nombre `ingresar-encabezado`.
- En dicha rama, **completar con los datos personales del estudiante** el encabezado que ya se encuentra al inicio de este archivo `README.md`.
- Realizar al menos un commit durante el desarrollo.
- Finalizar el hotfix siguiendo el flujo de trabajo establecido por Git Flow.

### En la sección de respuesta, se debe incluir:

- Los **comandos exactos** utilizados desde la inicialización de Git Flow hasta el cierre de la rama.
- Una descripción del **proceso seguido**, indicando el propósito de cada paso.
- Una reflexión sobre las **ventajas de aplicar Git Flow**, especialmente en contextos colaborativos o proyectos de larga duración.

**Importante:**

- Deben realizarse varios commits durante esta pregunta.
- **Solo el commit final** debe llevar el **tag `"Pregunta 3"`**.
- El flujo debe respetar la estructura de Git Flow con las ramas `develop` y `main`.

**📝 Respuesta:**

**Comandos utilizados:**
`git flow init -d` (Para inicializar el repositorio con la estructura de Git Flow).
`git flow feature start ingresar-encabezado` (Para crear y saltar a la rama de la nueva funcionalidad).
`git add README.md` y `git commit -m "Completar encabezado con datos personales"`.
`git flow feature finish ingresar-encabezado` (Para cerrar la funcionalidad y fusionarla a develop).

**Proceso seguido:**
Se inicializó el repositorio con las ramas base `main` y `develop`. Se abrió una rama temporal de "feature" para trabajar aisladamente en la edición del encabezado. Una vez finalizados los cambios, se guardaron con un commit y se finalizó el feature, lo que automáticamente fusionó el código a `develop` y eliminó la rama temporal. *(Nota: El instructivo menciona "finalizar el hotfix", pero al ser una funcionalidad nueva, el flujo correcto es feature).*

**Ventajas de Git Flow:**
Mantiene el proyecto altamente organizado. Evita que el código inestable llegue a la rama principal (`main`), ya que todo el trabajo en progreso se concentra en `develop` o en ramas efímeras. Es vital para equipos grandes para evitar que el trabajo de uno rompa el del otro.

![Evidencia P3 - Git Flow](images/p3_flow.png)

<!-- Escribe aquí tu respuesta completa a la Pregunta 3 -->

---

## Pregunta 4 (2 puntos)

**Trabajo con Issues y Pull Requests**

### Parte teórica:

- ¿Qué es un Pull Request y cuál es su función dentro de un flujo de trabajo colaborativo con Git y GitHub?
- ¿Por qué es importante revisar un Pull Request antes de fusionarlo con la rama principal?
- ¿Qué tipo de observaciones o validaciones se suelen realizar durante la revisión de un Pull Request?

### Parte práctica:

- Trabajar en la rama `develop`, ya existente desde la configuración de Git Flow.
- Realizar los cambios necesarios en este archivo `README.md` para responder las preguntas.
- Realizar un **commit** con los cambios de la primera pregunta y subirlo a la rama `develop` del repositorio remoto.
- Crear un **pull request** desde `develop` hacia `main` en GitHub, con el nombre `"Pregunta 4 - Apellido Nombre"`.
- Crear comentarios solicitando: 1. que se agregue la respuesta de la segunda pregunta y luego agregando la respuesta con el respectivo commit; y 2. el mismo procedimiento para la tercera pregunta.
- **Aprobar** el pull request para que se haga el merge respectivo hacia `main`.

### En la sección de respuesta, se debe incluir:

- Un resumen del procedimiento realizado con las respectivas preguntas y capturas.
- El número y enlace al pull request.

**📝 Respuesta:**

* **¿Qué es un Pull Request (PR)?** Es una solicitud formal para integrar cambios de una rama secundaria (ej. develop) hacia una rama principal (ej. main) en una plataforma como GitHub.
* **Importancia de revisar:** Previene la introducción de errores en producción, asegura que el código cumpla con los estándares del proyecto y permite el intercambio de conocimientos en el equipo.
* **Validaciones comunes:** Se revisa la lógica de programación, ausencia de conflictos de fusión, que no haya archivos basura, y que la nueva funcionalidad cumpla los requisitos solicitados.

**Resumen del procedimiento:**
Se subió la rama `develop` al repositorio remoto. Se creó el PR en GitHub hacia `main`. Mediante comentarios en la plataforma, se simuló una revisión de código solicitando las respuestas de las preguntas 2 y 3. Una vez subidos esos cambios al mismo PR, se procedió a aprobarlo y hacer el merge.

**Enlace al Pull Request:** [Coloca aquí la URL de tu PR cuando lo crees]

![Evidencia P4 - PR y Comentarios](images/p4_pr.png)
<!-- Escribe aquí tu respuesta completa a la Pregunta 4 -->

---

## Pregunta 5 (2 puntos)

**Resolver conflictos entre ramas y realizar un Pull Request**

### Requisitos:

- Crear dos ramas llamadas `ramaA` y `ramaB`, ambas a partir de la rama `develop`.
- En `ramaA`, crear un archivo llamado `archivoA.txt` con el contenido:  
  `Contenido A`
- En `ramaB`, crear un archivo con el mismo nombre (`archivoA.txt`), pero con el contenido:  
  `Contenido B`
- Intentar fusionar `ramaB` sobre `ramaA`, lo cual debe generar un conflicto.
- Resolver el conflicto combinando ambos contenidos.
- Realizar el merge de `ramaA` hacia `develop`.
- Crear un **pull request** desde `develop` hacia `main`.
- Una vez completado lo anterior, eliminar las ramas `ramaA` y `ramaB`.

### En la sección de respuesta, se debe incluir:

- El procedimiento completo:
  - Cómo se crearon las ramas.
  - Cómo se generó y resolvió el conflicto.
  - Cómo se realizó el merge hacia `develop`.
  - Cómo se eliminaron las ramas al finalizar.
- El enlace al pull request.
- Una breve explicación de qué es un conflicto en Git y por qué ocurrió en este caso.

**📝 Respuesta:**

<!-- Escribe aquí tu respuesta completa a la Pregunta 5 -->

---

## Pregunta 6 (2 puntos)

**Realizar limpieza, explicar versionamiento semántico y enviar cambios al repositorio original**

### Requisitos:

- Trabajar en la rama `develop` del fork del repositorio.
- Eliminar los archivos `archivoA.txt` y `archivoB.txt` creados en preguntas anteriores.
- Realizar un merge desde `develop` hacia `main` en el repositorio local.
- Enviar los cambios de la rama `main` local a la rama `develop` del repositorio remoto (fork). Recuerde incluir todos los tags creados (6 tags).
- Finalmente, crear un **pull request** desde la rama `develop` del fork hacia la rama `main` del repositorio original (del cual se realizó el fork en la Pregunta 1). El titulo del pull request debe ser `"NOMBRE APELLIDOS"`, en la descripción colocar el link de su repositorio de GitHub.

### En la sección de respuesta, se debe incluir:

- Una explicación del proceso realizado paso a paso.
- Una explicación del **versionamiento semántico**, indicando:
  - En qué consiste.
  - Sus tres componentes (MAJOR, MINOR, PATCH).
- Si hace falta agregar alguna evidencia adicional, agregue un tag adicional que sea `Version Final`.

**📝 Respuesta:**

<!-- Escribe aquí tu respuesta completa a la Pregunta 6 -->
