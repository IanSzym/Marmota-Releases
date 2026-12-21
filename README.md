# Marmota · Simple Life

Editor cooperativo de mapas para PC con Windows x64. Cada participante necesita Steam abierto, una cuenta propia, el juego base instalado y la misma versión del editor.

**[Descargar la última versión](https://github.com/IanSzym/Marmota-Releases/releases/latest)**

| Si es tu caso | Cómo empezar |
| --- | --- |
| Primera instalación | En la publicación descargá **Marmota-…-Windows.zip**. Extraelo completo en una carpeta con permiso de escritura y abrí **Iniciar Marmota.cmd**. |
| Ya tenés la 0.9 | Cerrá el editor. Guardá [MarmotaLauncher.exe](https://github.com/IanSzym/Marmota-Releases/releases/latest/download/MarmotaLauncher.exe) junto a **Marmota.exe**. Abrí el lanzador y elegí **Actualizar**. |
| Ya tenés la 0.10.0 o posterior | Abrí **Iniciar Marmota.cmd**. Si hay una actualización, podés instalarla o dejarla para después. |

El lanzador verifica la firma del aviso de versión y comprueba la descarga. Conservá la carpeta **MarmotaCache** para reutilizar los mods. Las descargas son públicas y se pueden hacer sin una cuenta de GitHub. Los mapas y recursos se obtienen por separado desde Steam.

### Primera sesión

1. En **Anfitrión**, elegí el mapa y creá una sala. **Verde** sirve para practicar con un mapa pequeño.
2. En **Unirme**, buscá al anfitrión. Podés entrar incluso después del inicio.
3. En **Level → Objects** abrí **Catálogo de objetos** para ver las fotos. Buscá por nombre, ID o GUID y elegí una categoría o mod. Pasá el mouse sobre un modelo para verlo girar. Un clic lo selecciona y vuelve al mapa. **Esc** vuelve sin cambiar de pieza. Con la silueta donde la quieras, hacé clic o pulsá **E** para colocarla.
4. Seleccioná varias piezas con **Shift + clic** o arrastrando un recuadro. Podés mover, girar, escalar, copiar o borrar la selección en conjunto.
5. **Exterior** permite colocar objetos fuera del borde jugable, dentro de las regiones del nivel. **Alt + rueda** regula la altura del plano y **Alt + botón central** toma la altura de una superficie.
6. Usá **Ctrl+Z** para deshacer tu cambio y **Ctrl+Y** para rehacerlo. **F10** muestra el historial de la sala. El anfitrión puede retroceder y avanzar para todo el equipo.

### Herramientas de la 0.14

Actualicen **ambos** desde el lanzador. La sala de la 0.14 requiere el mismo protocolo en todas las PC.

* El anfitrión abre **Tab → Administración**, elige al invitado por nombre y SteamID, marca el rol y pulsa **Aplicar**. **Lectura** permite observar. **Editor** permite editar y deshacer cambios propios. **Admin** también puede retroceder y avanzar en el historial de todo el equipo. Solo el anfitrión concede permisos. La elección se recuerda por cuenta y mapa. Un invitado nuevo comienza en Lectura.
* **Environment** se abre sin reservar toda la pestaña. Calles, Iluminación, Nodos y Navegación tienen turnos independientes. Una persona puede trazar una calle mientras otra trabaja el terreno o la luz. Cada herramienta de entorno sigue teniendo un solo autor a la vez.
* En **Environment → Roads**, elegí **Suave**, **Recta** o **Manual**. Mové el cursor para ver el tramo y el ancho antes del clic. Elegí un ángulo o mantené **Shift** para ir en recta. **X** termina el trazo. Con el trazo suelto, tocá el asfalto para editar una calle o **Alt + clic** para empezar otra encima. **Suavizar nodo** ajusta las tangentes del punto elegido. Las guías solo se ven en tu selección.
* En **Terrain → Heights**, probá **Detalle**, **Colina**, **Suavizar**, **Meseta** y **Rampa suave**. En Meseta el primer clic toma la altura. Para la rampa, arrastrá entre dos puntos. **Mi pincel** recupera tus ajustes.
* Los árboles se sincronizan por separado con el permiso de Terreno. El destinatario conserva los árboles que siguen iguales. Los recursos sin modelo disponible requieren el mod correspondiente.
* Se eliminó el cupo de 1.024 objetos editados. Se conservan los controles de integridad del guardado y el tamaño máximo de los mensajes físicos. El número de cambios guardados es independiente del historial temporal de deshacer.

### Si la sala detecta un conflicto

Actualicen los dos desde **Iniciar Marmota.cmd**. En la sala, pulsen **Botón solucionador de conflictos** para volver a comparar los recursos. Si la diferencia persiste, **Reparar … en esta PC** valida únicamente el paquete indicado con SteamCMD. Cada participante decide si repara su copia. Si cambiaron archivos, usen **Cerrar y abrir el lanzador** y vuelvan a entrar. Una versión de Marmota incompatible requiere actualizar el editor.

Trolli baila mientras carga la sala. Tocá al personaje o elegí **Otro baile** para cambiar el paso. **Pausa** y **Seguir** solo controlan la animación.

### Herramientas de la 0.13

* Apuntá a una pieza y pulsá **F** para copiar su modelo y estilo. **Shift + F** enfoca la selección. Con **Alt** al empezar a arrastrar una flecha de movimiento, duplicás la selección en un solo paso.
* En el catálogo, **clic derecho** amplía el modelo. Arrastrá para girar y usá la rueda para hacer zoom. **Ctrl + rueda** cambia el tamaño de las fotos de la cuadrícula. **Favoritos**, **Recientes** y **Carpetas** son personales. **Equipo** comparte favoritos en la sala.
* Sobre una foto, pulsá **1 a 9 o 0** para asignarla a tu barra. En el mapa usá la misma tecla para elegir la pieza. **Ctrl + número** asigna la pieza actual y **clic derecho** libera un casillero.
* En **Environment → Roads**, hacé clic para trazar, **Shift + clic** para prolongar en línea recta y **X** para terminar. **Base automática** pinta bajo los tramos a nivel y retira el pasto reconocible. Para una calle existente, seleccioná un punto y usá **Pintar base**. **Quitar base** recupera el suelo original.

Distribución gratuita y no comercial para PC. El uso y la redistribución están sujetos al acuerdo de U3 SDK incluido en **LICENSE.txt**. Consultá **LEEME.txt** y **THIRDPARTYNOTICES.txt** dentro de la descarga.
