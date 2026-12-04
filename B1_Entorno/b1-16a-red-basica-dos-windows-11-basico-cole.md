b1-16a-red-basica-dos-windows-11-basico-cole

- **Alumno:** Jhoseen lopez
- **Bloque:** B1 — Entorno
- **Fase / ejercicio:** B1.16a Básico
- **Fecha de inicio:** 30/11/2026
- **Fecha de entrega:** 4/12/2026

---

## 🎯 Qué se pedía

Importar en VirtualBox los dos Windows 11 Pro ya preparados (OVA) en la Red NAT B1_LAB, leer su configuración de red, conseguir ping en los dos sentidos y poner IP fija al servidor.

## ⌨️ Comandos y pasos importantes

Con ventanas:
- Administrador de red → Redes NAT → Crear — crear la red B1_LAB.
- Archivo → Importar servicio virtualizado — importar cada OVA.
- Configuración → Sistema → Información — comprobar el nombre del equipo.
- `Win + R` → `ncpa.cpl` → Ethernet → Detalles — ver IP, máscara, puerta de enlace, DNS, DHCP y MAC.
- Configuración → Red e Internet → Ethernet — poner la red como privada.
- `Win + R` → `wf.msc` → Reglas de entrada — permitir el ping solo en red privada.
- `ncpa.cpl` → Ethernet → Propiedades → IPv4 — poner la IP fija.

Solo con comando:
- `whoami /user` — muestra el SID.
- `Get-NetRoute -DestinationPrefix 0.0.0.0/0` — muestra la ruta por defecto.
- `nslookup www.google.es` — comprueba que el DNS traduce nombres.
- `ping 192.168.100.X` — comprueba si el otro equipo contesta.
- `arp -a` — relaciona la IP de cada vecino con su MAC.

## 🛠️ Qué he hecho

Lo hice con las ventanas; usé comandos donde no hay ventana.

1. Creé la Red NAT B1_LAB (192.168.100.0/24) con DHCP.
2. Importé los dos OVA, una vez cada uno, generando MAC nuevas.
3. Comprobé el adaptador de red de cada VM e hice la instantánea "00 Importadas".
4. Entré con los usuarios b1w11srv y b1w11cli y comprobé el nombre y el SID.
5. Anoté los datos de red de las dos máquinas.
6. Comprobé la puerta de enlace y el DNS.
7. Puse la red como privada, permití el ping y lo probé en los dos sentidos.
8. Puse IP fija al servidor.
9. Reinicié, verifiqué e hice la instantánea "Red OK".

### Tabla de red

| Dato                   | `W11-SRV`                                       | `W11-CLI`                                     |
| :--------------------- | :---------------------------------------------- | :-------------------------------------------- |
| SID del equipo         | S-1-5-21-1594276760-2885898813-1044-757917-1001 | S-1-5-21-4089146859-3882491105-810667344-1001 |
| Dirección IP           | 192.168.100.4(PREFERIDO)                        | 192.168.100.3(PREFERIDO)                      |
| Máscara                | 255.255.255.0                                   | 255.255.255.0                                 |
| Puerta de enlace       | 192.168.100.1                                   | 192.168.100.1                                 |
| Servidor DNS           | 10.239.3.8                                      | 10.239.3.7                                    |
| Servidor DHCP          | 192.168.100.2                                   | 192.168.100.2                                 |
| Dirección física (MAC) | 08-0027-F4-AA-73                                | 08-00-27-42-CC-18                             |

Los datos DHCP son los anteriores a poner la IP fija. IP fija final del servidor: 

## 🚩 Qué me ha fallado y cómo lo he resuelto

nada

## 🤔 Respuestas a las preguntas

1. - **IP:** identifica mi equipo en la red. Si está mal o repetida, la comunicación falla.
   - **Máscara:** indica qué equipos son vecinos. Si está mal, el equipo puede buscar fuera a un vecino, o al revés.
   - **Puerta de enlace:** es la salida hacia otras redes. Si está mal, no se llega a Internet.
   - **DNS:** traduce nombres a IP. Si está mal, no puedo entrar usando nombres como www.google.es.
   - **DHCP:** reparte la configuración de red. Si falla, el equipo puede quedarse sin una configuración válida.
2. Porque con IP fija la configuración la pongo yo a mano y ya no la entrega ningún servidor DHCP.
3. El ping al cliente seguiría funcionando porque está en la misma red y no necesita puerta de enlace. `nslookup` fallaría si el DNS está fuera de la red 192.168.100.0/24, porque no habría salida para llegar a él.
4. Mis máquinas y las de mi compañero tendrían las mismas MAC. Si están en la misma red, el DHCP podría darles la misma IP y la conexión fallaría.
5. [CAMBIA el ejemplo por uno tuyo] Si me conecto a la wifi de una cafetería con el perfil público, la regla no se aplica y no permite que otros me hagan ping.
6. ARP solo guarda las MAC de la red local. Google está fuera, así que los paquetes se entregan a la MAC de la puerta de enlace.
7. El SID es el identificador interno de cada instalación de Windows, como [PON un ejemplo tuyo distinto del DNI]. El profesor selló la base con Sysprep (Generalizar) para que cada clon creara su propio SID.
8. El OVA es como un DNI ya rellenado: importarlo dos veces o clonar la máquina copia el mismo SID. La base sellada era el impreso en blanco. En esta práctica el ping funcionaría y `whoami /user` mostraría SID iguales; en B1.16b la carpeta compartida diría que la contraseña no es válida.
9. Porque la red es configuración de mi VirtualBox y no de la máquina. Se crea antes para que las tarjetas de los OVA tengan una red B1_LAB a la que conectarse.

## 🔗 Enlaces

- **Vídeo de esta fase:** B1.16a Básico Cole · Red básica entre dos Windows 11
- **Parte 1:** https://youtu.be/cg-fw027cLw
- **Parte 2:** https://youtu.be/bcgP01IIwm0
- **Playlist:** B1_Entorno https://www.youtube.com/playlist?list=PLTcjI5V7U6eM

## 💭 Dudas / a repasar

- NINGUNA
