
- **Alumno:** Jhoseen Lopez Zambrano
- **Bloque:** B1 — Entorno
- **Fase / ejercicio:** Fase B.1
- **Fecha de inicio:** 27/11/2026
- **Fecha de entrega:** 27/11/2026

---

## 🎯 Qué se pedía

Sustituir por completo la copia antigua del repositorio `B1_Entorno` por la versión reorganizada desde `bloque-1-entorno` (con tres carpetas de laboratorio y cuatro opciones para `B1.16a`), asegurando antes de borrar que no se pierdan apuntes personales y dejando esta bitácora documentada.

## ⌨️ Comandos y pasos importantes

- `cd ~` — lleva el terminal a tu carpeta de usuario (`HOME`) para trabajar desde una ruta base limpia. -
- `git clone git@github.com:TU-USUARIO/bloque-1-entorno.git B1_Entorno` — descarga el repositorio en tu equipo y le asigna exactamente el nombre de carpeta local `B1_Entorno`. 
- `ls` — lista los archivos y carpetas del directorio actual para comprobar que aparecen las tres carpetas de laboratorio. 
- `git log --oneline -1` — muestra el último commit en una línea para verificar que corresponde a la versión actualizada (`2026-11-26`).
## 🛠️ Qué he hecho

1. Revisé la carpeta local y el repositorio antiguo para comprobar que no había notas personales guardadas ahí (o que estaban en `apuntes-sor-t1`). 
2. Eliminé el repositorio anterior en GitHub desde `Settings → Danger Zone → Delete this repository` confirmando el nombre completo. 
3. Cerré VS Code y los terminales abiertos dentro del proyecto para evitar bloqueos, y borré la carpeta local `B1_Entorno`. 
4. Entré en el repositorio de plantilla (`sor-iesjj/bloque-1-entorno`), pulsé **Use this template → Create a new repository**, le puse el nombre `bloque-1-entorno` en modo público y lo creé. 
5. En Git Bash, me situó en `~` y cloné mi nuevo repositorio indicando `B1_Entorno` como nombre de carpeta local. 
6. Verifiqué con `ls` las carpetas del repositorio y con `git log --oneline -1` la fecha del último commit (`2026-11-26`).

## 🚩 Qué me ha fallado y cómo lo he resuelto

(El mensaje de error LITERAL y qué hiciste. Si no falló nada, escribe "nada"
— pero piénsalo dos veces antes.)

## 🤔 Respuestas a las preguntas

1. **Tres carpetas del repositorio nuevo y qué guarda cada una:** El repositorio reorganiza las fichas de laboratorio en tres carpetas: `B1_Lab_VirtualBox` (prácticas/fichas orientadas a VirtualBox), `B1_Lab_HyperV` (las orientadas a Hyper-V) y `B1_Lab_Comun` (material o fichas comunes al entorno de laboratorio, además de la estructura actualizada donde `B1.16a` cuenta con las opciones A a D).
2. **Por qué el segundo argumento de `git clone` es obligatorio y qué habría pasado sin él:** El profesor exige poner `B1_Entorno` como segundo argumento para mantener el nombre de carpeta local que espera el flujo de trabajo del bloque. Si no se indica ese segundo argumento, Git crea por defecto una carpeta llamada `bloque-1-entorno` (igual que el nombre del repositorio en GitHub), lo que rompería el nombre de carpeta esperado. 
3. **Qué se puede deshacer:** Borrar la carpeta local `B1_Entorno` en tu equipo puede recuperarse (por ejemplo, volviéndola a clonar desde GitHub o recuperándola de la papelera si no se borró de forma permanente). En cambio, eliminar el repositorio en GitHub desde la *Danger Zone* es irreversible y no se puede deshacer. 
4. **Comando para comprobar la versión nueva y qué tiene que decir:** Con `git log --oneline -1` (junto con `ls` para ver las carpetas). El último commit tiene que mostrar la fecha `2026-11-26` (y `ls` debe mostrar las tres carpetas de laboratorio). 
5. **Qué es *Use this template* y en qué se diferencia de un *fork*:** *Use this template* crea un repositorio nuevo e independiente a partir de una plantilla, iniciando un historial limpio como proyecto propio sin quedar vinculado como bifurcación directa del original. Un *fork*, en cambio, crea una copia vinculada al repositorio original pensada para seguir su historial o proponer cambios mediante *pull requests*. 
6. **Si había algo mío en el repositorio viejo y dónde se guardó:** No no tenia nada mío en el anterior repositorio  
## 🔗 Enlaces

- **Vídeo de esta fase:** https://youtu.be/r0OfSDAvvXo?si=da1L9BAH3Azf2imj
- **Playlist:** B1_Entorno 
https://youtube.com/playlist?list=PLTcjI5V7U6eM&si=4eew_jQU173ONlO3
## 💭 Dudas / a repasar

- ninguna 