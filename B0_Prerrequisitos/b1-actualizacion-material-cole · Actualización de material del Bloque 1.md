
- **Alumno:** Lucas Chico
- **Bloque:** B1 — Entorno
- **Fase / ejercicio:** b1-actualizacion-material-cole (estructura de bitácora Bloque 0 · Fase 0.1)
- **Fecha de inicio:** 27/11/2026
- **Fecha de entrega:** 27/11/2026

## 🎯 Qué se pedía
Sustituir por completo la copia antigua del repositorio de material del Bloque 1 por la versión reorganizada (`bloque-1-entorno`), clonándola en local con el nombre `B1_Entorno`, verificando que está al día y dejando registrada toda la operación en esta bitácora.

## ⌨️ Comandos y pasos importantes
- `cd ~` — sitúa el directorio de trabajo actual en la carpeta personal (`home`) del usuario.
- `git clone git@github.com:TU-USUARIO/bloque-1-entorno.git B1_Entorno` — clona el repositorio por SSH y crea la carpeta local con el nombre exacto `B1_Entorno`.
- `ls` — muestra el contenido del directorio actual para confirmar que están presentes las tres carpetas nuevas.
- `git log --oneline -1` — muestra en una línea el último commit del repositorio para comprobar que figura la actualización `2026-11-26`.

## 🛠️ Qué he hecho
Primero comprobé que no quedara contenido propio dentro del repositorio antiguo, manteniendo los apuntes personales en `apuntes-sor-t1`. Después eliminé el repositorio de GitHub desde *Settings -> Danger Zone -> Delete this repository* confirmando el nombre completo, y cerré VS Code junto con las terminales abiertas para borrar la carpeta local `B1_Entorno`. A continuación, creé un nuevo repositorio público llamado `bloque-1-entorno` mediante *Use this template* a partir de `sor-iesjj/bloque-1-entorno`, lo cloné en `~` como `B1_Entorno` desde Git Bash y comprobé con `ls` y `git log --oneline -1` la estructura de carpetas y el commit `2026-11-26`. Finalmente, redacté este archivo `b1-actualizacion-material-cole.md` en `00_Apuntes/Trimestre_N/B1_Entorno/` con todos los apartados requeridos.

## 🚩 Qué me ha fallado y cómo lo he resuelto
nada

## 🤔 Respuestas a las preguntas
1. **¿Qué tres carpetas tiene el repositorio nuevo y qué guarda cada una?**
   El repositorio cuenta con `B1_Lab_VirtualBox`, `B1_Lab_HyperV` y `B1_Lab_Comun`, que agrupan las fichas de laboratorio separando las prácticas específicas de VirtualBox y de Hyper-V de las que son comunes (incluyendo las cuatro variantes `Opciones A a D` de `B1.16a`).
2. **¿Por qué el segundo argumento de `git clone` es obligatorio? ¿Qué habría pasado sin él?**
   Es obligatorio porque fija el nombre de la carpeta local (`B1_Entorno`) que se crea al clonar. Si se omite, Git nombraría la carpeta local según el repositorio remoto (`bloque-1-entorno`) en lugar de usar el nombre `B1_Entorno` requerido.
3. **¿Qué se puede deshacer: borrar la carpeta local o borrar el repositorio de GitHub?**
   Borrar la carpeta local se puede deshacer o compensar, ya que el repositorio remoto sigue disponible para volver a clonarlo (o recuperarlo si pasó por la papelera). Borrar el repositorio de GitHub en la *Danger Zone* no se puede deshacer.
4. **¿Con qué comando compruebas que estás en la versión nueva? ¿Qué tiene que decir la respuesta?**
   Se comprueba con `ls`, donde deben aparecer las tres carpetas (`B1_Lab_VirtualBox`, `B1_Lab_HyperV` y `B1_Lab_Comun`), y con `git log --oneline -1`, cuyo último commit tiene que indicar `2026-11-26`.
5. **¿Qué es `Use this template` y en qué se diferencia de un `fork`?**
   `Use this template` genera un repositorio nuevo e independiente a partir de una plantilla con un historial inicial limpio para empezar desde cero. Un `fork` crea una bifurcación vinculada al repositorio original pensada para desarrollar cambios o enviar `pull requests` manteniendo su relación con el repositorio base.
6. **¿Había algo tuyo en el repositorio viejo? Si lo había, ¿dónde lo guardaste?**
   No había nada propio en el repositorio viejo, ya que los apuntes van en `apuntes-sor-t1`.

## 🔗 Enlaces
- Vídeo de esta fase: https://youtu.be/aS6eGXfcqKA
- Playlist: B0_Prerrequisitos

## 💭 Dudas / a repasar
Tener siempre presente el orden de cierre de programas y terminales antes de borrar directorios locales, así como verificar el nombre exacto de la carpeta al clonar.