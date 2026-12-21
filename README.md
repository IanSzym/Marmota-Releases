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

### Calles en equipo · 0.16

Actualicen todos a la **0.16.0** desde **Iniciar Marmota.cmd**. En **Environment → Roads** pueden trabajar en calles distintas a la vez. Cada uno conserva su selección. Si dos cambios coinciden en la misma calle, queda el primero que confirma el anfitrión y aparece un aviso. Para deshacer una edición de calles desde el historial, primero salgan todos de Roads.

1. En **Veredas**, elegí la textura de **Calle** y la de **Vereda**. Podés empezar con **Barrio**, **Avenida** o **Sendero**. Los perfiles ajustan los lados, el ancho, la altura y las sendas. En una calle seleccionada, cambiar el asfalto tiene efecto inmediato.
2. Activá **Izquierda**, **Derecha**, **Inicio** y **Final** en cualquier combinación. Para una franja de frente, dejá activo solo un extremo. Con **Nuevas · Automático** se repite el diseño al dibujar. En una calle existente pulsá **Aplicar a esta calle**. **Quitar veredas** conserva el asfalto.
3. En **Trazar**, usá **Puntos** para definir tramos, **A mano** para arrastrar y soltar o **Curva** para marcar inicio, paso y final. Con **Paralela** seleccioná una calle abierta a nivel y hacé clic a un lado. **Ctrl + clic** sobre un eje inicia un ramal en modo Puntos, con el trazo anterior terminado. **Alt** suelta el imán. **X** termina o cancela el boceto.
4. Al cruzar dos calles a nivel se recortan las veredas y se redondean las esquinas. **Sendas** marca los cruces peatonales donde hay dos veredas. Los frentes se ocultan en los extremos ocupados. En **Editar → Nivelar terreno** pasá el cursor para ver la zona, ajustá la banquina y hacé clic para nivelar cuando Terreno esté libre.

Las esquinas se calculan entre calles distintas. Las veredas y sendas se guardan en Marmota y se generan al abrir la partida. La exportación de estas mallas a Unturned estándar sigue pendiente. Evitá autocruces y empalmes casi paralelos. Las entradas particulares y los rebajes de cordón requieren ajustes manuales. La nivelación conserva la pendiente a lo largo de la calle y omite tramos elevados.

### Prefabs del equipo · 0.15

1. En **Level → Objects**, arrastrá un recuadro alrededor de la construcción. Con **Shift + clic** podés sumar o quitar piezas.
2. Pulsá **P** o **Prefabs**. Revisá la vista 3D de **Tu selección**, escribí un nombre y elegí **Guardar prefab**.
3. Tu compañero abre **Prefabs**, busca el nombre, elige la construcción y pulsa **Colocar en el mapa**. El visor gira, se puede arrastrar y admite zoom con la rueda.
4. Apuntá al terreno. **R** gira 15°, **Shift + R** gira 90° y la rueda ajusta la altura. **Clic** pega, **Shift + clic** repite y **Esc** o **X** cancela. Cada copia se deshace completa con **Ctrl + Z**.

La biblioteca se guarda con la partida del anfitrión y se sincroniza al entrar. En Lectura podés consultar los prefabs. Editor y Admin pueden guardar y colocar. Solo Admin y el anfitrión pueden borrar un prefab tras confirmarlo. Las copias del mapa siguen siendo independientes.

Cada prefab conserva las piezas seleccionables de Objects, sus posiciones relativas, rotaciones, escalas y ajustes de material. Terreno, árboles de terreno, calles, spawns y volúmenes se editan por separado. Las copias requieren escalas entre 0,25 y 4 por eje y los modelos disponibles. Si la vista 3D es parcial, el pegado sigue incluyendo todas las piezas.

### Calles y veredas

En **Environment → Roads**, **F1** cambia únicamente tu vista. **Puntos** deja las líneas en la calle que elegiste. **Todo** muestra todas las guías y **Oculto** las esconde. Al salir de Roads se ocultan los puntos.

* **Trazar** permite crear o extender calles. Elegí Suave, Recta o Manual y usá **X** para terminar.
* **Editar** permite seleccionar desde el asfalto, la vereda o los puntos sin crear tramos por accidente. El punto activo se marca en amarillo. Usá Anterior, Siguiente o el botón central para ubicarlo. **Supr** elimina el punto y **Borrar calle** pide confirmación. Podés dividir y enderezar tramos, suavizar una curva o toda la calle y regular la altura con **Ctrl + rueda**. **Al suelo** devuelve el punto al terreno.

### Herramientas de la 0.14

La sala requiere el mismo protocolo en todas las PC.

* El anfitrión abre **Tab → Administración**, elige al invitado por nombre y SteamID, marca el rol y pulsa **Aplicar**. **Lectura** permite observar. **Editor** permite editar y deshacer cambios propios. **Admin** también puede retroceder y avanzar en el historial de todo el equipo. Solo el anfitrión concede permisos. La elección se recuerda por cuenta y mapa. Un invitado nuevo comienza en Lectura.
* **Environment** se abre sin reservar toda la pestaña. Calles, Iluminación, Nodos y Navegación tienen turnos independientes. Una persona puede trazar una calle mientras otra trabaja el terreno o la luz. Desde 0.16, Calles admite varios autores simultáneos.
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
