b1-16c-permisos-por-usuario-windows-cole · Permisos por usuario en la carpeta compartida (Windows y Windows)
- Alumno: Lucas Chico
- Bloque: B1 — Entorno
- Fase / ejercicio: B1.16c · Permisos por usuario en la carpeta compartida (Windows y Windows) (Cole)
- Estado: Acabado
- Fecha de inicio: 11/12/2026
- Fecha de entrega: 11/12/2026

🎯 Qué se pedía
Configurar los permisos NTFS de `C:\Compartida` en `W11-SRV` para aplicar el principio de mínimo privilegio: que `juan` y `pedro` puedan leer, crear, modificar y borrar, `maria` solo pueda leer y `ana` no tenga acceso, comprobando el acceso efectivo y probando desde la unidad `S:` en `W11-CLI` con cada usuario).

⌨️ Comandos y pasos importantes
- `compmgmt.msc` — abre Administración de equipos de forma elevada para gestionar carpetas compartidas y la pestaña Seguridad con permisos de administrador.
- Acceso efectivo (`Opciones avanzadas` → `Acceso efectivo`) — consulta qué permisos efectivos tiene un usuario antes y después de modificar la ACL.
- Deshabilitar herencia (`Opciones avanzadas` → `Deshabilitar herencia` → convertir en permisos explícitos) — corta la herencia de `C:\` para poder quitar grupos heredados o explícitos.
- Pestaña `Seguridad` → `Editar` (`Agregar` / `Quitar`) — quita grupos genéricos como `Usuarios autentificados` o `Usuarios` y asigna permisos individuales a `juan`, `pedro` y `maria` (dejando `Administradores` y `SYSTEM` con Control total).
- Unidad `S:` / `\\W11-SRV` en `W11-CLI` — comprueba en la práctica qué puede hacer y qué le deniega Windows a cada usuario.

🛠️ Qué he hecho
1. Preparé las máquinas virtuales `W11-SRV` y `W11-CLI` desde el estado de B1.16b, inicié la grabación en OBS y me presenté en pantalla.
2. Abrí `compmgmt.msc` en `W11-SRV`, revisé los permisos actuales de `C:\Compartida` (entraban por `Usuarios autentificados` y `Usuarios`) y comprobé el acceso efectivo inicial de `maria` y `ana` (ambas podían crear y borrar).
3. Corté la herencia convirtiendo los permisos heredados en explícitos, quité los grupos por los que entraban todos y configuré las filas individuales: `juan` y `pedro` con `Modificar`, y `maria` con `Lectura y ejecución`, dejando a `ana` fuera de la lista y manteniendo `Administradores` y `SYSTEM` con `Control total`.
4. Comprobé el nuevo acceso efectivo de `juan`, `pedro`, `maria` y `ana`.
5. En `W11-CLI`, inicié sesión con cada usuario para probar en `S:` / `\\W11-SRV`: `juan` y `pedro` crearon y borraron archivos, `maria` pudo abrir/leer pero recibió acceso denegado al intentar crear o borrar, y `ana` recibió acceso denegado al intentar entrar en `\\W11-SRV\Compartida`.
6. Revisé el contenido final de la carpeta y cerré la grabación en OBS con sus marcas de tiempo y enlaces.

🚩 Qué me ha fallado y cómo lo he resuelto
Al seleccionar el usuario `juan` en `Seleccionar usuarios o grupos` durante la configuración de permisos, escribí mal el nombre inicialmente y Windows mostró el aviso de que no se podía encontrar el objeto `juan` hasta que revisé la escritura y pulsé `Comprobar nombres` para seleccionarlo como `W11-SRV\juan`.

🤔 Respuestas a las preguntas

Predicción (Paso 2):
| Usuario | Ver que existe | Abrir la carpeta | Leer un archivo | Crear un archivo | Borrar un archivo |
| --- | --- | --- | --- | --- | --- |
| juan | sí | sí | sí | sí | sí |
| pedro | sí | sí | sí | sí | sí |
| maria | sí | sí | sí | no | no |
| ana | sí | no | no | no | no |

Resultado real (Paso 5):
| Usuario | Ver que existe | Abrir la carpeta | Leer un archivo | Crear un archivo | Borrar un archivo |
| --- | --- | --- | --- | --- | --- |
| juan | sí | sí | sí | sí | sí |
| pedro | sí | sí | sí | sí | sí |
| maria | sí | sí | sí | no | no |
| ana | sí | no | no | no | no |

1. **Explica con tus palabras por qué cortar la herencia no fue suficiente para quitarle a maria el permiso de borrar.**
   - Porque al deshabilitar la herencia y convertir los permisos en explícitos, Windows copia las reglas anteriores pero no borra los grupos (`Usuarios autentificados` o `Usuarios`) ni cambia los permisos existentes; `maria` seguía teniendo acceso de escritura/eliminación hasta quitar esos grupos y dejarla solo con `Lectura y ejecución`.
2. **El recurso compartido sigue diciendo Todos: control total. ¿Por qué maria no puede borrar? ¿Y si lo cambiaras a Todos: leer, qué pasaría con juan?**
   - Porque en Windows conviven los permisos de recurso compartido y los permisos NTFS, y siempre manda el más restrictivo (gana la más estricta); aunque el recurso compartido tenga `Todos: control total`, NTFS bloquea a `maria` para borrar. Si pusieras `Todos: leer` en el recurso compartido, `juan` tampoco podría crear ni borrar por red aunque en NTFS tenga `Modificar`.
3. **ana ve que Compartida existe, pero no entra. Pon un ejemplo real en el que sería mejor que ni siquiera supiera que existe.**
   - En una carpeta de nóminas, expedientes disciplinarios o auditorías internas de la empresa: si un usuario externo o de otro departamento ve que existe una carpeta llamada `Nominas_Directivos` o `Auditoria`, sabe qué información sensible hay ahí y puede intentar ataques o consultas repetidas; ocultarla o no exponerla evita revelar su existencia.
4. **Si mañana entran tres becarios más como maria, tendrías que añadir tres filas a la lista. Propón una forma mejor de organizarlo. Pista: Windows tiene grupos.**
   - Crear un grupo local (por ejemplo `Becarios_Lectura`), asignarle el permiso NTFS `Lectura y ejecución` sobre `C:\Compartida` y meter ahí a `maria` y a los nuevos becarios; así solo administras el permiso en un sitio y basta con añadir los nuevos usuarios al grupo.
5. **Compara tu tabla de predicción con la de resultado. Si alguna casilla falló, explica por qué. Si acertaste todas, explica cuál te costó más predecir.**
   - Coincidieron todas las casillas entre predicción y resultado. La que más conviene revisar con cuidado es la de `ana` al ver si existe (`\\W11-SRV`), ya que aunque no puede entrar en `Compartida` ni usar su contenido, puede ver el recurso listado en el servidor si no se oculta.
6. **¿Por qué Administradores y SYSTEM tienen que estar siempre en la lista de una carpeta de datos?**
   - Porque `SYSTEM` es necesario para que el propio sistema operativo y servicios internos/copias de seguridad trabajen correctamente, y `Administradores` permite gestionar y recuperar el acceso o los permisos de la carpeta sin quedarse bloqueado.
7. **Eres administrador del servidor y, aun así, el Explorador no te dejó entrar en C:\Compartida. ¿Por qué? ¿Y por qué Administración de equipos sí pudo cambiar los permisos?**
   - Porque el Explorador de archivos se ejecuta sin elevación de privilegios por el UAC (y el usuario no estaba en la lista explícita tras quitar los grupos), mientras que `Administración de equipos` (`compmgmt.msc`) se abre como administrador (ventana elevada) con privilegios completos para modificar la ACL.

🔗 Enlaces
- Vídeo de esta fase: https://youtu.be/Rqd-I8w86Mw
- Playlist: https://youtube.com/playlist?list=PLAwSjkqRSvCM&si=13m6QtZFKYL6AfMC

💭 Dudas / a repasar
- Repasar cuándo usar `icacls` desde PowerShell elevado para automatizar o limpiar permisos y comprobar cómo se comporta la visibilidad de carpetas compartidas (`$`) en red.
```[cite: 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35]