- **Alumno:** Jhoseen Lopez Zambrano
- **Bloque:** B1 — Entorno
- **Fase / ejercicio:** B1.16c — Permisos por usuario en la carpeta compartida (Windows y Windows)
- **Fecha de inicio:** 12/12/2026
- **Fecha de entrega:** 12/12/2026

---

## 🎯 Qué se pedía

Configurar los permisos NTFS de `C:\Compartida` en `W11-SRV` para que `juan` y `pedro` tengan **Modificar**, `maria` tenga **Lectura y ejecución** y `ana` no aparezca en la lista, comprobando el acceso efectivo y probando desde `S:` en `W11-CLI` con cada usuario.

## ⌨️ Comandos y pasos importantes
- Propiedades de `C:\Compartida` → **Seguridad** → **Opciones avanzadas** → **Deshabilitar herencia** → **Convertir los permisos heredados en permisos explícitos en este objeto**. 
- Quitar `Usuarios autentificados`, `Usuarios` y `CREATOR OWNER` (sin quitar `Administradores` ni `SYSTEM`) y asignar permisos a `juan`, `pedro` y `maria`. 
- Revisar **Acceso efectivo** para `maria` y `ana`.
- Probar en `W11-CLI` en la unidad `S:` iniciando y cerrando sesión con cada usuario (`juan`, `pedro`, `maria`, `ana`). 
- *(Opcional / Plan B)* `icacls C:\Compartida`, `Get-Content S:\pedro_2.txt`, `net view \\W11-SRV`.

**1. Tabla de predicción (antes de hacer las pruebas)**

| Usuario | Ver que existe `Compartida` | Abrir la carpeta | Leer un archivo | Crear un archivo | Borrar un archivo |
| ------- | :-------------------------: | :--------------: | :-------------: | :--------------: | :---------------: |
| juan    |             Sí              |        Sí        |       Sí        |        Sí        |        Sí         |
| pedro   |             Sí              |        Sí        |       Sí        |        Sí        |        Sí         |
| maria   |             Sí              |        Sí        |       Sí        |        Sí        |        Sí         |
| ana     |             Sí              |        Sí        |       Sí        |        Sí        |        Sí         |
**2. Tabla De Resultados Reales**

| Usuario | Ver que existe `Compartida` | Abrir la carpeta | Leer un archivo | Crear un archivo | Borrar un archivo |
| ------- | :-------------------------: | :--------------: | :-------------: | :--------------: | :---------------: |
| juan    |             si              |        si        |       si        |        si        |        si         |
| pedro   |             si              |        si        |       si        |        si        |        si         |
| maria   |             si              |        si        |       si        |        no        |        no         |
| ana     |             si              |        no        |       no        |        no        |        no         |
## 🛠️ Qué he hecho

1. He iniciado las máquinas virtuales `W11-SRV` y `W11-CLI` desde el estado de la práctica B1.16b.
2. He accedido a `C:\Compartida` en el servidor para revisar los permisos existentes.
3. He consultado los permisos NTFS y he identificado cuáles eran heredados y cuáles se habían añadido manualmente.
4. He deshabilitado la herencia seleccionando la opción de convertir los permisos heredados en permisos explícitos.
5. He eliminado los permisos de `Usuarios autentificados`, `Usuarios` y `CREATOR OWNER`, conservando los de `Administradores` y `SYSTEM`.
6. He asignado a `juan` y `pedro` permisos de **Modificar**.
7. He asignado a `maria` permisos de **Lectura y ejecución**.
8. He comprobado que `ana` no aparezca en la lista de permisos.
9. He revisado el acceso efectivo de `maria` y `ana` para comprobar qué acciones pueden realizar.
10. He preparado las pruebas desde el cliente `W11-CLI`, utilizando la unidad `S:` con cada usuario.

## 🚩 Qué me ha fallado y cómo lo he resuelto

(El mensaje de error LITERAL y qué hiciste. Si no falló nada, escribe "nada"
— pero piénsalo dos veces antes.)

## 🤔 Respuestas a las preguntas

1. **Por qué cortar la herencia no fue suficiente para quitarle a** `**maria**` **el permiso de borrar:**
    
    Porque deshabilitar la herencia no elimina automáticamente los permisos que ya tenía la carpeta. Al convertir los permisos heredados en explícitos, estos permanecen en la lista. Por eso también hay que quitar los grupos `Usuarios` y `Usuarios autentificados`, ya que María pertenece a ellos y podría seguir teniendo permisos para borrar archivos.
    
1. **Recurso compartido en** _**Todos: control total**_ **(por qué no borra** `maria` **y qué pasaría con** `juan si fuera _Todos: leer_):
    
    María no puede borrar porque los permisos NTFS son más restrictivos y solamente tiene Lectura y ejecución. Windows aplica el permiso más restrictivo entre el recurso compartido y NTFS.
    
    Si cambiáramos el recurso compartido a Todos: Leer, Juan tampoco podría crear ni borrar archivos desde la red, aunque tuviera permisos de Modificar en NTFS.
    
2. **Ejemplo real en el que convendría que** `ana ni siquiera supiera que `Compartida` existe:
    
    En una empresa puede existir una carpeta con información confidencial de clientes, como documentos personales, datos bancarios o contratos. Si una persona de mantenimiento informático no necesita acceder a esa información, sería mejor que ni siquiera pudiera ver que existe esa carpeta, para proteger la privacidad de los clientes.
    
3. **Cómo organizar mejor la entrada de tres becarios más como** `maria:
    
    Lo mejor sería crear un grupo llamado `Becarios` e introducir dentro a María y a los tres nuevos becarios. Después se asignarían al grupo los permisos de Lectura y ejecución.
    
    Así, cuando entre un nuevo becario, solamente habría que añadirlo al grupo, sin tener que modificar los permisos de la carpeta cada vez.
    
4. **Comparación entre la tabla de predicción y la de resultado:**
    
    Según los permisos configurados, la predicción coincide con los resultados esperados. Juan y Pedro pueden leer, crear y borrar archivos porque tienen Modificar. María solamente puede leerlos, y Ana puede ver que existe el recurso compartido, pero no puede entrar.
    
    Lo más importante de esta práctica es comprender que cada usuario tiene unos permisos diferentes según el trabajo que realiza y que un acceso denegado también demuestra que la seguridad está funcionando correctamente.
    
5. **Por qué** `Administradores` **y** `SYSTEM` **deben estar siempre en una carpeta de datos:**
    
    Administradores necesita Control total para poder gestionar la carpeta, modificar permisos y solucionar problemas cuando sea necesario.
    SYSTEM también necesita Control total porque es una cuenta interna de Windows utilizada por servicios del sistema, como las copias de seguridad y otras tareas de mantenimiento. Si se eliminan estos permisos, pueden aparecer problemas para administrar o mantener correctamente la carpeta.

## 🔗 Enlaces

- **Vídeo de esta fase:** https://youtu.be/xmpfVPqUHtI
- **Playlist:** B1_Entorno https://youtube.com/playlist?list=PLTcjI5V7U6eM&si=LKOkVhVAY2K2eh4q

## 💭 Dudas / a repasar

- ninguna 