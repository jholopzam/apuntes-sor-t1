
- **Alumno:** Jhoseen lopez
- **Bloque:** B1 — Entorno
- **Fase / ejercicio:** B1.16a Básico
- **Fecha de inicio:** 30/11/2026
- **Fecha de entrega:** 6/12/2026

---

## 🎯 Qué se pedía

Importar en VirtualBox los dos Windows 11 Pro ya preparados (OVA) en la Red NAT B1_LAB, leer su configuración de red, conseguir ping en los dos sentidos y poner IP fija al servidor. Ese era el plan A. 
(Al no poder con las OVAS toco hacerlo al modo cani seria darle siguiente siguiente en cada pasa para instalar los Windows 11 Pro.)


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

**1. ¿Por qué Windows 11 exige EFI y TPM, y qué pasaría si no los activas?**

Por seguridad. EFI permite el arranque seguro, que comprueba que no se cargue nada manipulado al encender, y el TPM 2.0 guarda claves de cifrado. Si no los activo, el instalador normalmente se detiene y dice que el equipo no puede ejecutar Windows 11.

**2. ¿Por qué se instala Windows con el cable desconectado? ¿Qué te ahorras?**

Para que no descargue actualizaciones ni apps durante la instalación. Me ahorro tiempo y datos, es más fácil crear una cuenta local, la máquina queda limpia y se evitan fallos de Sysprep.

**3. Explica con tus palabras los cinco datos de red, con el ejemplo de tu tabla.**

- **IP** [t[[]]u IP]: identifica a mi equipo en la red.
- **Máscara** [tu máscara]: indica qué equipos están en mi misma red.
- **Puerta de enlace** [tu puerta]: por donde salgo a otras redes e Internet.
- **DNS** [tu DNS]: traduce nombres como [www.google.es](http://www.google.es) a direcciones IP.
- **Servidor DHCP** [tu DHCP]: me da la configuración automáticamente.

**4. ¿Por qué la puerta de enlace es la .1 en esta red?**

Porque VirtualBox asigna la .1 al router virtual de la Red NAT: 192.168.100.1. En otras redes puede ser otra.

**5. Has clonado una máquina en vez de instalar dos veces. ¿Qué comprobación lo detecta, y qué fallará después?**

Con `whoami /user` en las dos: si el SID del equipo es igual, son gemelas (pasa al clonar sin Sysprep). El ping funcionará, pero fallarán las carpetas compartidas, las impresoras o el escritorio remoto, con errores como "la contraseña no es válida".

**6. ¿Por qué el ping falla la primera vez, si las dos máquinas están bien conectadas?**

Porque el firewall de Windows bloquea por defecto el ping que llega. Se soluciona poniendo la red como privada y permitiendo ICMPv4 en ese perfil.

**7. ¿Qué cambia en la tarjeta del servidor después del Paso 8? Mira las líneas «DHCP habilitado» y «Servidor DHCP».**

"DHCP habilitado" pasa de Sí a No y la línea "Servidor DHCP" desaparece, porque la IP la he puesto yo a mano.

**8. ¿Por qué el servidor lleva IP fija y el cliente no?**

Porque los demás tienen que encontrar el servidor siempre en la misma dirección. El cliente es el que pide los servicios, así que su IP puede cambiar.

**9. En una empresa, ¿qué equipos llevarían IP fija y cuáles DHCP? Explícalo con el caso de la gestoría.**

IP fija: el ordenador de la jefa, que tiene las carpetas de clientes, la impresora de red y el router. DHCP: el ordenador de la administrativa, los portátiles y los móviles.

## 🔗 Enlaces

- **Vídeo de esta fase:** B1.16a Básico Cole · Red básica entre dos Windows 11
- **Parte 1:** https://youtu.be/cg-fw027cLw
- **Parte 2:** https://youtu.be/bcgP01IIwm0
- **Playlist:** B1_Entorno https://www.youtube.com/playlist?list=PLTcjI5V7U6eM

## 💭 Dudas / a repasar

- NINGUNA
