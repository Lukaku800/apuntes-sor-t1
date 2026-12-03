# b1-16a · Red básica entre dos Windows 11 (Básico)
- Alumno: Lucas Chico
- Bloque: B1 — Preparar el entorno (`01_Entorno`)
- Fase / ejercicio: B1.16a (Edición Básico — Opción A)
- Fecha de inicio: 03/12/2026
- Fecha de entrega: 03/12/2026

## 🎯 Qué se pedía
Importar en VirtualBox dos máquinas Windows 11 Pro ya preparadas desde los OVA de la carpeta `Limpio` (`B1-W11-SRV.ova` y `B1-W11-CLI.ova`), conectarlas a una Red NAT llamada `B1_LAB`, comprobar nombres y SIDs distintos, leer y entender los datos de red, habilitar ping en red privada y dejar el servidor con IP fija `192.168.100.10` tras reiniciar.

## ⌨️ Comandos y pasos importantes
* `hostname` — muestra el nombre del equipo en la red (`W11-SRV` o `W11-CLI`)
* `whoami /user` — muestra el usuario actual y su SID (los tres bloques centrales corresponden al SID del equipo)
* `ipconfig /all` — muestra toda la configuración de red detallada (IP, máscara, puerta de enlace, DNS, DHCP y dirección física/MAC)
* `Get-NetRoute -DestinationPrefix 0.0.0.0/0` — muestra la ruta por defecto y el `NextHop` (puerta de enlace)
* `nslookup www.google.es` — consulta al servidor DNS para resolver el nombre de dominio a una IP
* `Get-NetConnectionProfile` — consulta el perfil de red activo (`Public` o `Private`)
* `Set-NetConnectionProfile -InterfaceAlias "Ethernet" -NetworkCategory Private` — cambia el perfil de red de la interfaz a Privada
* `New-NetFirewallRule -DisplayName "LAB - Ping entrante (ICMPv4)" -Direction Inbound -Protocol ICMPv4 -IcmpType 8 -Action Allow -Profile Private` — crea la regla de firewall para permitir ping entrante (ICMPv4 tipo 8) únicamente en perfil Privado
* `ping <IP>` — comprueba conectividad básica enviando paquetes ICMP de eco
* `arp -a` — muestra la tabla ARP que relaciona direcciones IP de vecinos/puerta de enlace con direcciones MAC
* `$dns = (Get-DnsClientServerAddress -InterfaceAlias "Ethernet" -AddressFamily IPv4).ServerAddresses` — guarda el servidor DNS asignado por DHCP antes de pasar a IP estática
* `Set-NetIPInterface -InterfaceAlias "Ethernet" -Dhcp Disabled` — deshabilita DHCP en la interfaz `Ethernet`
* `New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 192.168.100.10 -PrefixLength 24 -DefaultGateway 192.168.100.1` — asigna la IP fija `192.168.100.10/24` y la puerta de enlace `192.168.100.1`
* `Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses $dns` — configura el servidor DNS guardado previamente[cite: 1]

### Tabla de datos de red (Paso 0 / Paso 4 / Paso 5)

| Dato | `W11-SRV` | `W11-CLI` |
| :--- | :--- | :--- |
| SID del equipo | [Completar con `whoami /user`] | [Completar con `whoami /user`] |
| Dirección IP | `192.168.100.4` (luego fija `192.168.100.10`) | `192.168.100.3` |
| Máscara | `255.255.255.0` | `255.255.255.0` |
| Puerta de enlace | `192.168.100.1` | `192.168.100.1` |
| Servidor DNS | `10.239.3.7` / `10.239.3.8` | `10.239.3.7` / `10.239.3.8` |
| Servidor DHCP | `192.168.100.2` (desaparece al fijar IP) | `192.168.100.2` |
| Dirección física (MAC) | `08-00-27-8B-04-32` | `08-00-27-A8-99-A1`[cite: 1, 3]

## 🛠️ Qué he hecho
* Comprobé el tamaño de los ficheros `B1-W11-SRV.ova` y `B1-W11-CLI.ova` en la carpeta `Limpio` y preparé la estructura de la entrada y la grabación.
* Creé la Red NAT `B1_LAB` con prefijo `192.168.100.0/24` y DHCP habilitado en VirtualBox antes de importar las máquinas.
* Importé una sola vez `B1-W11-SRV.ova` y `B1-W11-CLI.ova` seleccionando generar nuevas direcciones MAC para todos los adaptadores de red.
* Verifiqué que el Adaptador 1 usaba Red NAT `B1_LAB` con cable conectado, anoté las MAC (`08-00-27-8B-04-32` en `W11-SRV` y `08-00-27-A8-99-A1` en `W11-CLI`) y creé las instantáneas iniciales (`00 Importadas`).
* Inicié sesión con los usuarios locales (`b1w11srv` / `b1w11cli`), comprobé nombres (`W11-SRV` y `W11-CLI`), SIDs distintos con `whoami /user`, acceso a Internet y datos de red completos con `ipconfig /all`.
* Comprobé la ruta por defecto (`0.0.0.0/0` hacia `192.168.100.1`), la resolución DNS con `nslookup www.google.es`, cambié el perfil de red a Privada y creé la regla de firewall para ICMPv4 entrante en perfil Privado.
* Probé el ping en ambos sentidos (`192.168.100.3` <-> `192.168.100.4` con 0 % perdidos) y revisé la tabla `arp -a`.
* Configuré la IP fija `192.168.100.10` (máscara `255.255.255.0`, puerta de enlace `192.168.100.1` y DNS `10.239.3.7` / `10.239.3.8`) en `W11-SRV`, reinicié, volví a verificar IP fija, ping en ambos sentidos y DNS/Internet, y tomé las instantáneas finales (`Red OK`)[cite: 1, 2, 3].

## 🚩 Qué me ha fallado y cómo lo he resuelto
* Al hacer el primer `ping` entre máquinas antes de configurar el perfil Privado y la regla de firewall, salía `Tiempo de espera agotado para esta solicitud` porque el Firewall de Windows bloquea por defecto las solicitudes de eco ICMPv4 entrantes. Lo resolví cambiando el perfil de red a Privado en ambas VM y creando la regla de entrada `LAB - Ping entrante (ICMPv4)` solo para el perfil Privado[cite: 1].

## 🤔 Respuestas a las preguntas
1. **Cinco datos de red y qué fallaría si están mal:**
   * **Dirección IP (`192.168.100.3` / `192.168.100.4` → `.10`):** identifica a cada equipo dentro de la red. Si está mal o duplicada, habrá conflictos de direcciones y el equipo no podrá comunicarse con normalidad.
   * **Máscara de subred (`255.255.255.0`):** delimita qué direcciones pertenecen a la misma red local. Si está mal, el equipo puede creer que un vecino está fuera de la red y enviarle el tráfico a la puerta de enlace, o al revés.
   * **Puerta de enlace (`192.168.100.1`):** es el salto hacia redes externas (como Internet). Si falta o es incorrecta, el equipo no podrá alcanzar destinos fuera de su subred.
   * **Servidor DNS (`10.239.3.7` / `10.239.3.8`):** traduce nombres de dominio a direcciones IP. Si falla o está mal configurado, no se resolverán nombres como `www.google.es` aunque haya conectividad IP.
   * **Servidor DHCP (`192.168.100.2`):** asigna automáticamente configuración de red a los clientes. Si no está disponible o da parámetros erróneos, los equipos en modo automático no obtendrán una configuración válida[cite: 1, 3].

2. **Por qué desaparece «Servidor DHCP» tras poner IP fija en el servidor:**
   Porque la interfaz deja de obtener su configuración mediante DHCP y pasa a tener una configuración estática manual, por lo que ya no hay una concesión ni un servidor DHCP que haya asignado esa IP[cite: 1].

3. **Puerta de enlace en blanco en el Paso 8 (`ping` al cliente vs `nslookup www.google.es`):**
   El `ping` a `W11-CLI` (`192.168.100.3`) sí funcionaría porque ambos están en la misma subred local (`192.168.100.0/24`) y se comunican directamente sin pasar por la puerta de enlace; en cambio, `nslookup www.google.es` (y el tráfico hacia fuera de la red local) fallaría porque los servidores DNS (`10.239.3.7` / `10.239.3.8`) están fuera de la red local y sin ruta por defecto (`0.0.0.0/0`) hacia `192.168.100.1` los paquetes no saben salir de la subred[cite: 1, 3].

4. **Importar conservando MAC tú y un compañero en la misma red:**
   Al conservar las MAC, dos tarjetas de red tendrían la misma dirección física; el **DHCP** identifica clientes por su dirección MAC y podría asignar la misma IP a más de un adaptador, provocando colisiones, pings intermitentes y cortes de conexión[cite: 1].

5. **Ejemplo real de regla de ping solo en perfil Privado:**
   [Escribe aquí un ejemplo real tuyo, por ejemplo conectar un portátil al Wi-Fi de una cafetería o estación: al marcarse como red Pública, la regla configurada solo para Privado no abre el ping entrante en esa red no confiable][cite: 1].

6. **Por qué en `arp -a` sale la MAC del servidor pero no la de Google tras `nslookup`:**
   Porque ARP resuelve direcciones IP locales (en la misma subred o la puerta de enlace `192.168.100.1`) a direcciones MAC en el enlace local; Google está fuera de la red local, por lo que el tráfico hacia él pasa por la MAC de la puerta de enlace y no existe una entrada ARP directa para la IP pública de Google[cite: 1, 3].

7. **Qué es el SID con un ejemplo tuyo y qué hizo el profesor con la base:**
   [Escribe aquí tu propio ejemplo distinto del DNI, por ejemplo el número de bastidor grabado en el chasis de una moto frente a su matrícula]. El profesor selló la máquina base con Sysprep (generalizando) antes de clonar para borrar el SID base y que cada clon generara su propio SID único al configurarse[cite: 1].

8. **Por qué no importar dos veces el mismo OVA ni clonar una VM importada:**
   Porque los OVA ya vienen configurados (como un "DNI ya rellenado" y no un "impreso en blanco" sellado), por lo que duplicarlos genera equipos con el mismo SID. En esta práctica el ping puede funcionar, pero en prácticas posteriores (como B1.16b al acceder a recursos compartidos con autenticación) provocará fallos de autenticación como «la contraseña no es válida»[cite: 1].

9. **Por qué la Red NAT `B1_LAB` no viene dentro del OVA y por qué crearla antes:**
   Porque la Red NAT es una configuración de red del entorno VirtualBox del equipo anfitrión, no parte del paquete de la máquina virtual; hay que crearla antes para que el adaptador de red de cada VM pueda conectarse a `B1_LAB` al configurar o arrancar el entorno[cite: 1].

## 🔗 Enlaces
- Vídeo 1 (Máquina Virtual SRV): http://www.youtube.com/watch?v=HtsiYlKfYO4
- Vídeo 2 (Máquina Virtual CLI): http://www.youtube.com/watch?v=ciRz7xmnFow
- Vídeo 3 (Ping entre las 2 máquinas virtuales): http://www.youtube.com/watch?v=lAhI1SrN_YU
- Playlist: https://youtube.com/playlist?list=PLAwSjkqRSvCM&si=2dT6LTnx0d0_YCdO

## 💭 Dudas / a repasar
- Repasar bien cómo funciona la resolución de nombres DNS cuando el servidor DNS está fuera de la subred local y cómo se comporta la autenticación entre equipos con distinto SID de cara a las carpetas compartidas de B1.16b[cite: 1, 3].