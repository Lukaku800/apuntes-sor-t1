b0-p01-cole · Préstamo de portátiles (Cole)
- Alumno: Lucas Chico
- Bloque: B0 — Prerrequisitos
- Fase / ejercicio: Fase 0.8 · Práctica 01 (Cole)
- Estado: Acabado
- Fecha de inicio: 22/10/2026
- Fecha de entrega: 22/10/2026

🎯 Qué se pedía
Crear desde cero una bóveda (`Boveda_HTML_Centro`), un proyecto web de préstamo de portátiles y su repositorio Git dentro de `01_Proyecto` conectado por SSH a GitHub (`sor-web-prestamo-portatiles-cole`). Gestionar tres versiones evolutivas de la web (portada inicial, reserva para mantenimiento y ampliación con normas, contacto e imagen, ignorando dos vídeos locales), consultar el primer commit y regresar a `main`, grabando todo en vídeo sin narración.

⌨️ Comandos y pasos importantes
- `git --version` — comprueba que Git está instalado y muestra su versión.
- `git config --global user.name` / `user.email` — verifica la identidad del autor de los commits.
- `ssh -T git@github.com` — prueba la autenticación SSH con GitHub antes de empezar.
- `pwd` — verifica que la ruta actual termina en `Boveda_HTML_Centro/01_Proyecto` antes de inicializar Git.
- `git init` — inicializa el repositorio Git local en la carpeta actual (`01_Proyecto`).
- `git branch -M main` — establece `main` como nombre de la rama principal.
- `git remote add origin git@github.com:TU-USUARIO/sor-web-prestamo-portatiles-cole.git` — vincula el repositorio local con el remoto vacío de GitHub por SSH.
- `git remote -v` — muestra las URLs de lectura y envío configuradas para `origin`.
- `git status --short --untracked-files=all` — muestra el estado abreviado de los archivos modificados y despliega cada archivo nuevo sin seguimiento por su ruta completa.
- `git diff web/index.html` — compara los cambios sin preparar de la portada respecto al índice (último commit).
- `git check-ignore -v web/videos/revision-01.mp4 web/videos/revision-02.mp4` — comprueba qué regla de `.gitignore` está excluyendo los clips de vídeo.
- `git add <archivo>` — prepara el contenido actual de un archivo concreto para el siguiente commit.
- `git diff --cached --stat` — resume los archivos y estadísticas de los cambios ya preparados en el índice antes de confirmar.
- `git commit -m "Mensaje"` — guarda localmente una nueva versión del proyecto con los archivos preparados.
- `git push -u origin main` / `git push` — sube los commits locales a la rama `main` del repositorio remoto en GitHub.
- `git log --oneline` — lista el historial de commits con su código abreviado y mensaje.
- `git switch --detach <CODIGO_PRIMER_COMMIT>` — permite visitar temporalmente el estado de la primera entrega sin alterar ramas.
- `git switch main` — regresa a la rama principal recuperando la última versión de la web.

🛠️ Qué he hecho
1. Inicié la grabación en OBS y comprobé en Git Bash mi versión de Git, mi nombre/correo configurados y la conexión SSH con GitHub.
2. Creé la bóveda `Boveda_HTML_Centro` en Obsidian (fuera de OneDrive) junto con las carpetas `00_Grabaciones`, `01_Proyecto`, `00_Bitacora` y `web`.
3. Redacté `.gitignore` para excluir archivos multimedia/temporales (`*.mp4`, `*.mkv`, `*.mov`, `.DS_Store`, `Thumbs.db`), creé esta bitácora y escribí la primera versión de `web/index.html` (*Equipo 01: disponible.*), comprobándola en el navegador.
4. Dentro de `01_Proyecto`, verifiqué la ruta con `pwd`, inicialicé el repositorio en la rama `main`, creé el repositorio vacío `sor-web-prestamo-portatiles-cole` en GitHub y lo enlacé por SSH.
5. Guardé y subí la **Versión 1** (`"Crear pagina inicial de prestamos"`).
6. Modifiqué `web/index.html` para indicar *Equipo 01: reservado para mantenimiento.*, revisé el cambio con `git diff` y subí la **Versión 2** (`"Reservar equipo 01 para mantenimiento"`).
7. Añadí `web/normas.html`, `web/contacto.html`, la imagen `web/imagenes/portatil.png` y dos clips locales en `web/videos/` (`revision-01.mp4` y `revision-02.mp4`). Comprobé que los vídeos quedaban ignorados con `git check-ignore -v`, preparé los cuatro archivos válidos uno a uno, revisé con `git diff --cached --stat` y subí la **Versión 3** (`"Anadir normas contacto e imagen de prestamos"`).
8. Consulté el hash del primer commit con `git log --oneline`, viajé a esa versión inicial con `git switch --detach` para verificar en el navegador que solo estaba la portada original y volví a la entrega actual con `git switch main`.
9. Mostré el historial, el remoto y el estado limpio final antes de detener OBS, guardé el vídeo en `00_Grabaciones`, lo subí a YouTube como *No listado* con sus marcas de tiempo y completé esta bitácora para subirla en un cuarto commit documental.

🚩 Qué me ha fallado y cómo lo he resuelto
Al intentar ejecutar `git remote add origin git@github.com:TU-USUARIO/sor-web-prestamo-portatiles-cole.git` tras haberlo probado antes con una dirección incorrecta, Git devolvió `error: remote origin already exists.`. Lo resolví revisando los remotos con `git remote -v` y actualizando la URL de `origin` para que apuntara exactamente a `sor-web-prestamo-portatiles-cole.git` antes de hacer el primer `push`.

🤔 Respuestas a las preguntas
1. **¿Por qué `git init` se hizo en `01_Proyecto` y no en la raíz de la bóveda?**
   - Porque `01_Proyecto` es la carpeta del repositorio del proyecto web y su bitácora, mientras que la grabación en `00_Grabaciones` y la configuración de Obsidian (`Boveda_HTML_Centro` / `.obsidian`) quedan fuera del control de versiones del repositorio.
2. **¿Qué mostró `git status` antes de `add`, después de `add` y después de `commit`?**
   - Antes de `add` mostró los archivos nuevos sin seguimiento (o modificados sin preparar); después de `add` mostró esos cambios preparados en el área de preparación listos para entrar en el commit; y después de `commit` mostró la rama `main` limpia y sincronizada sin cambios pendientes.
3. **¿Por qué creaste un repositorio de GitHub propio y lo conectaste con `git remote add origin`?**
   - Para tener un remoto propio y vacío (`sor-web-prestamo-portatiles-cole`) vinculado como `origin` por SSH, permitiendo guardar y publicar el historial de esta práctica independiente en GitHub y entregarlo en la tarea correspondiente.
4. **¿Por qué las páginas nuevas aparecen en `git status` pero no en `git diff web/index.html`?**
   - Porque `git diff web/index.html` compara únicamente la portada (`web/index.html`) respecto al índice/último commit (no muestra archivos nuevos sin seguimiento ni otros ficheros distintos), mientras que `git status` sí lista los archivos nuevos (`??`) presentes en el directorio de trabajo.
5. **¿Cómo has comprobado que los vídeos existen pero no se van a subir?**
   - Comprobando en el gestor de archivos que `revision-01.mp4` y `revision-02.mp4` siguen presentes en el disco y ejecutando `git check-ignore -v web/videos/revision-01.mp4 web/videos/revision-02.mp4` para verificar que el patrón `*.mp4` de `.gitignore` los excluye, además de comprobar que no aparecen en `git status` ni en GitHub.
6. **¿Qué muestra `git diff --cached --stat` después de preparar los cuatro archivos?**
   - Muestra un resumen estadístico de los cuatro archivos preparados en el índice (la portada modificada y los tres archivos nuevos: `normas.html`, `contacto.html` y `imagenes/portatil.png`), indicando las líneas añadidas/modificadas sin mostrar los vídeos ignorados.
7. **¿Qué cambia al visitar el primer commit y qué recuperas al volver a `main`?**
   - Al hacer `git switch --detach` al primer commit, el árbol de trabajo pasa a mostrar solo la portada inicial (`Equipo 01: disponible.`) sin los cambios de mantenimiento ni las páginas nuevas, la imagen o los enlaces; al volver con `git switch main` se recupera la versión ampliada actual y se conserva todo el historial de commits.
8. **¿Por qué esta web necesita historial? ¿Qué aportaría GitHub si otro técnico trabajase contigo?**
   - Porque permite saber qué cambió, cuándo y por qué, comprobar cada entrega y volver a una versión anterior si una modificación sale mal; con GitHub otro técnico podría clonar/sincronizar el repositorio remoto, revisar cambios y colaborar de forma centralizada.
9. **Si mañana corriges una errata en `normas.html`, ¿qué pasos repites y cuáles no?**
   - Repites editar y guardar `web/normas.html`, preparar el cambio (`git add web/normas.html`), crear un nuevo commit (`git commit -m "..."`) y subirlo (`git push`); no repites `git init` ni `git remote add origin`, ya que el repositorio y el remoto ya están creados y configurados.

🔗 Enlaces
- Vídeo de esta fase: https://www.youtube.com/watch?v=LMOwQhN20Co
- Playlist (B0.P01 Cole Préstamo de portátiles con Git y GitHub): https://www.youtube.com/playlist?list=PLeat0BY5EEl4
- Repositorio GitHub: https://github.com/TU-USUARIO/sor-web-prestamo-portatiles-cole

💭 Dudas / a repasar
- Revisar el formato exacto del título del vídeo en YouTube frente al enunciado de la práctica y recordar cómo trabajar con ramas en futuras prácticas.