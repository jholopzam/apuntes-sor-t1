
- **Alumno:** Jhoseen Lopez Zambrano 
- **Bloque:** B1 — Entorno
- **Fase / ejercicio:** Práctica B1.16b · Carpeta compartida para todos (Windows y Windows) Cole
- **Fecha de inicio:** 12/12/2026
- **Fecha de entrega:** 12/12/2026

---

## 🎯 Qué se pedía

El objetivo de esta práctica era configurar un entorno de trabajo compartido en un grupo de trabajo entre dos equipos Windows 11 (`W11-SRV` y `W11-CLI`). Para ello había que crear cuatro usuarios (`juan`, `pedro`, `maria` y `ana`) en ambas máquinas con la misma contraseña, compartir la carpeta `C:\Compartida` del servidor dando permisos completos a todos los usuarios autentificados, conectarla como unidad de red `S:` en el cliente y comprobar que todos podían crear y borrar archivos libremente (viendo además quién quedaba como propietario y qué sesiones registraba el servidor).

## ⌨️ Comandos y pasos importantes

- `ping -4 W11-SRV` — Comprueba la conectividad IPv4 con el servidor resolviendo su nombre en la red local sin necesidad de servidor DNS. 
- `lusrmgr.msc` — Abre la consola gráfica de *Usuarios y grupos locales* para crear las cuentas de usuario.
- `New-LocalUser` / `Add-LocalGroupMember` — Comandos de PowerShell para crear usuarios locales y añadirlos al grupo *Usuarios* (SID `S-1-5-32-545`).
- `New-SmbShare` / `Get-SmbShareAccess` — Crea un recurso compartido por red y muestra sus permisos de acceso. 
- `icacls` — Permite consultar o modificar los permisos NTFS de una carpeta o archivo desde consola. 
- `compmgmt.msc` (`Get-SmbSession`) — Abre *Administración de equipos* para ver en el apartado *Sesiones* qué usuarios están conectados al recurso compartido por red. 
- `net use S: \\W11-SRV\Compartida /persistent:yes` — Conecta la carpeta compartida del servidor como unidad de red `S:` de forma permanente al iniciar sesión.
## 🛠️ Qué he hecho

1. **Activación del uso compartido y detección de redes:** En ambas máquinas (`W11-SRV` y `W11-CLI`), entré en *Configuración de uso compartido avanzado* y activé la *Detección de redes* y el *Uso compartido de archivos e impresoras* únicamente en el perfil de **Redes privadas**, manteniendo activado el uso compartido con protección por contraseña. Desde el cliente verifiqué con `ping -4 W11-SRV` que resolvía correctamente la IP `192.168.100.10`. 
2. **Creación de los cuatro usuarios:** Usando `lusrmgr.msc`, creé los usuarios `juan`, `pedro`, `maria` y `ana` tanto en el servidor como en el cliente, todos dentro del grupo *Usuarios*, usando la misma contraseña de laboratorio y marcando la opción de que la contraseña nunca expira (desmarcando el cambio obligatorio en el primer inicio). 
3. **Preparación de la carpeta y archivos:** En `W11-SRV` activé la visualización de extensiones de archivo, creé la carpeta `C:\Compartida` y dentro generé cinco archivos de texto vacíos (`servidor_1.txt` hasta `servidor_5.txt`). 
4. **Configuración de las dos cerraduras (Compartir y NTFS):** - En la pestaña **Compartir** (*Uso compartido avanzado*), compartí la carpeta como `Compartida` dando permiso de **Control total** al grupo *Todos*. - En la pestaña **Seguridad** (permisos NTFS), agregué explícitamente al grupo *Usuarios autentificados* con permiso de **Modificar**. 
5. **Primera prueba de acceso con `b1w11cli`:** Desde el cliente accedí a `\\W11-SRV`. Como el servidor no conoce al usuario local del cliente, me pidió credenciales e inicié la conexión autenticándome como `W11-SRV\b1w11srv` (sin guardar credenciales). Comprobé en *Administración de equipos → Sesiones* del servidor que aparecía dicha sesión activa y cerré sesión en el cliente. 
6. **Ronda de usuarios en la unidad `S:`:** Fui iniciando sesión en `W11-CLI` uno por uno con `juan`, `pedro`, `maria` y `ana`. En cada sesión conecté `\\W11-SRV\Compartida` como unidad `S:` (sin que pidiera contraseña al coincidir usuario y clave en ambos equipos), comprobé la sesión activa en el servidor y realicé las operaciones de creación y borrado indicadas:

| Usuario | Qué hace | ¿Le ha dejado? |
| :--- | :--- | :--- |
| juan | Crea `juan_1.txt` y borra `servidor_1.txt` | Sí |
| pedro | Crea `pedro_1.txt` y `pedro_2.txt`; borra `servidor_2.txt`, `servidor_3.txt` y `servidor_4.txt` | Sí |
| maria | Crea `maria_1.txt` y borra `juan_1.txt` | Sí |
| ana | Crea `ana_1.txt` y borra `pedro_1.txt` | Sí |
7. **Comprobación final y cierre:** Verifiqué en `C:\Compartida` del servidor que quedaron exactamente 4 archivos (`servidor_5.txt`, `pedro_2.txt`, `maria_1.txt` y `ana_1.txt`) y añadí la columna *Propietario* en el Explorador, comprobando que cada uno pertenecía a la cuenta local del servidor (`W11-SRV\pedro`, `W11-SRV\maria`, `W11-SRV\ana` y `W11-SRV\b1w11srv`). Finalmente apagué ambas VM y creé la instantánea `B1.16b Cole · Compartida OK`. 

## 🚩 Qué me ha fallado y cómo lo he resuelto

nada

## 🤔 Respuestas a las preguntas

1. **En el Paso 5 el servidor te pidió contraseña y en el Paso 6, con `juan`, no. Explica con tus palabras por qué. ¿Qué tendrías que hacer para que `b1w11cli` entrara en `W11-SRV` sin que se la pidiera?** En un grupo de trabajo no hay un servidor central de cuentas; cada equipo gestiona su propia lista de usuarios. En el Paso 5 entré con `b1w11cli`, un usuario que solo existe en el cliente, así que el servidor no lo reconoció y pidió credenciales válidas de su propio sistema. En cambio, en el Paso 6, `juan` estaba creado en ambos equipos con exactamente el mismo nombre y la misma contraseña, por lo que Windows envió sus credenciales automáticamente de forma transparente. Para que `b1w11cli` entrara sin pedir contraseña, habría que crear en `W11-SRV` una cuenta local llamada exactamente `b1w11cli` con la misma contraseña que tiene en el cliente. 
2. **Explica para qué sirve el `juan` del cliente y para qué sirve el `juan` del servidor. ¿Cuál de los dos tiene los permisos sobre la carpeta?** El usuario `juan` de `W11-CLI` sirve únicamente para que la persona pueda iniciar sesión de forma local en su puesto de trabajo. El usuario `juan` de `W11-SRV` es el que utiliza el servidor para autentificar la conexión por red, determinar qué acciones tiene permitidas en el recurso y registrar la autoría de los archivos que crea. Los permisos sobre la carpeta siempre los tiene el `juan` del servidor. 
3. **Explica la diferencia entre permisos del recurso compartido y permisos NTFS. Inventa un ejemplo en el que una deje pasar y la otra no.** Los permisos del recurso compartido regulan únicamente el acceso cuando alguien se conecta a través de la red (`\\equipo\carpeta`), mientras que los permisos NTFS controlan qué se puede hacer con los archivos y carpetas a nivel del sistema de archivos en el disco, tanto si se accede por red como si se está sentado delante del servidor. Por ejemplo, si en el recurso compartido damos **Control total** a *Todos*, pero en la pestaña Seguridad (NTFS) solo damos permiso de **Lectura** a `pedro`, Pedro podrá conectarse a la carpeta por la red y abrir archivos (la primera cerradura le deja pasar), pero cuando intente guardar cambios o borrar un fichero el sistema se lo denegará porque prevalece el permiso más restrictivo (NTFS).
4. **`maria` ha borrado un archivo de `juan`, y `ana` uno de `pedro`. Pon un ejemplo real de oficina en el que esto sea un problema serio. ¿Qué cambiarías?** En una gestoría o despacho contable real, si todos tienen permiso de modificar y borrar sobre toda la carpeta compartida, un empleado puede eliminar por error la declaración de impuestos o la nómina de un cliente que otro compañero acababa de cerrar, y al borrarse en red ni siquiera va a la Papelera de reciclaje. Para evitarlo, cambiaría los permisos NTFS creando carpetas por departamento o asignando permisos granulares por usuario (por ejemplo, que cada empleado pueda crear y modificar sus propios archivos o solo los de su área, y que el resto únicamente tenga permiso de lectura).
5. **En la empresa de tu tío hay 15 ordenadores en grupo de trabajo y 15 empleados. Una empleada cambia su contraseña. ¿Qué hay que hacer para que siga entrando en la carpeta compartida? ¿Qué te sugiere eso?** Si cambia la contraseña solo en su ordenador, dejará de coincidir con la del servidor que aloja la carpeta compartida y Windows volverá a pedirle credenciales cada vez que intente acceder. Habría que ir al servidor (y a cualquier otro equipo donde tenga cuenta) y actualizar manualmente su contraseña para que vuelva a coincidir. Esto demuestra que los grupos de trabajo no escalan bien cuando crece el número de equipos y usuarios, y justifica la necesidad de implantar un **dominio (Active Directory)** donde las cuentas y contraseñas se gestionan de forma centralizada en un único sitio. 
6. **¿Por qué un tutorial que comparte la carpeta con la cuenta de invitado no funciona en Windows 11 actual? Explícalo sin copiar el Fundamento.** Porque las versiones actuales de Windows 11 obligan por seguridad a que todas las conexiones SMB estén firmadas criptográficamente para evitar ataques de suplantación en la red. Como el acceso mediante una cuenta de invitado sin contraseña no permite generar esa firma digital de identidad, Windows bloquea la conexión por defecto aunque se intente habilitar el acceso anónimo.

## 🔗 Enlaces

- **Vídeo de esta fase:** https://youtu.be/965Y7iMbOuk
- **Playlist:** B1_Entorno https://www.youtube.com/playlist?list=PLTcjI5V7U6eM

## 💭 Dudas / a repasar

- (lo que no te ha quedado claro)

> | Usuario | Qué hace | ¿Le ha dejado? |
> | :--- | :--- | :--- |
> | juan | | |
> | pedro | | |
> | maria | | |
> | ana | | |
>