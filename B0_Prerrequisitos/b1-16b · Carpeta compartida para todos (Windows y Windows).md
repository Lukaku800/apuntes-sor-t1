b1-16b · Carpeta compartida para todos (Windows y Windows)
- Alumno: Lucas Chico
- Bloque: B1 — Entorno
- Fase / ejercicio: Fase 1.16b
- Fecha de inicio: 10/12/2026
- Fecha de entrega: 10/12/2026

🎯 Qué se pedía
Crear los usuarios locales `juan`, `pedro`, `maria` y `ana` tanto en el servidor (`W11-SRV`) como en el cliente (`W11-CLI`) usando la misma contraseña, configurar la carpeta `C:\Compartida` en el servidor con permisos de recurso compartido y NTFS para todos los usuarios autentificados, y demostrar desde el cliente que cada uno puede mapearla como unidad `S:`, crear archivos y borrarlos sin que se les pidan credenciales.

⌨️ Comandos y pasos importantes
- `ping -4 W11-SRV` — verifica desde el cliente que resuelve el nombre del servidor por IPv4 en la red local sin DNS.
- `lusrmgr.msc` — abre la consola de administración de usuarios y grupos locales en Windows para crear las cuentas y comprobar que pertenecen al grupo `Usuarios`.
- `compmgmt.msc` — abre Administración de equipos para revisar en `Carpetas compartidas > Sesiones` qué usuario está conectado al servidor en cada momento.
- `net use S: \\W11-SRV\Compartida /persistent:yes` — conecta la carpeta compartida en red como unidad `S:` de forma permanente al iniciar sesión (equivalente en consola a *Conectar a unidad de red*).
- `whoami /user` — muestra el nombre de usuario y su SID para verificar que ambas máquinas tienen identificadores distintos.

🛠️ Qué he hecho
1. **Activación de red y uso compartido:** En ambas máquinas virtuales (`B1-W11-SRV` y `B1-W11-CLI`) entré en *Configuración > Red e Internet > Configuración de red avanzada > Configuración de uso compartido avanzado* y activé la detección de redes y el uso compartido de archivos e impresoras únicamente en el perfil **Redes privadas**, manteniendo activo el uso compartido con protección por contraseña en todas las redes. Probé conectividad por nombre desde el cliente con `ping -4 W11-SRV`.
2. **Creación de usuarios en ambos equipos:** Abrí `lusrmgr.msc` en el servidor y en el cliente y creé los cuatro usuarios (`juan`, `pedro`, `maria` y `ana`) con la misma contraseña de laboratorio, desmarcando el cambio de contraseña en el siguiente inicio y marcando que nunca expire. Comprobé que los cuatro quedaron dentro del grupo `Usuarios`.
3. **Preparación de la carpeta y permisos:** En `W11-SRV` activé la vista de extensiones de archivo, creé `C:\Compartida` y dentro generé los cinco ficheros de texto (`servidor_1.txt` a `servidor_5.txt`). Después abrí las dos cerraduras: en *Propiedades > Compartir > Uso compartido avanzado* compartí la carpeta como `Compartida` dando **Control total** a `Todos`; y en *Propiedades > Seguridad* agregué a `Usuarios autentificados` con permiso **Modificar**.
4. **Primera prueba de acceso:** Desde `W11-CLI` (con mi usuario `b1w11cli`) accedí a `\\W11-SRV` y abrí `Compartida`. Como el servidor no conocía esa cuenta, me pidió credenciales e inicié la conexión usando `W11-SRV\b1w11srv` sin guardar la contraseña. Luego cerré sesión en el cliente.
5. **Ronda de empleados en la unidad S::** Fui iniciando sesión en `W11-CLI` uno por uno con `juan`, `pedro`, `maria` y `ana`, conectando la ruta `\\W11-SRV\Compartida` como unidad `S:` (sin que pidiera contraseña