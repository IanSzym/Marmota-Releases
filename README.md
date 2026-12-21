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

### Editar calles y suavizar pendientes · 0.17.2

Cerrá el editor y usá **Iniciar Marmota.cmd → Actualizar** en ambas PC. La versión 0.17.2 cambia el protocolo de red para guardar los anchos por calle. Antes de editar, respaldá la carpeta del proyecto de Marmota. El archivo nativo Paths.dat por sí solo conserva el ancho del material y necesita los datos de Marmota para recuperar el ancho personalizado.

En **Environment → Roads** elegí una herramienta.

- **Trazar** muestra una vista previa antes del primer punto. Con **Conexión automática** y el imán activos, arrancá sobre una calle para tomar su textura y su ancho. Si ajustaste el ancho manualmente, se respeta esa medida. **Alt** libera el imán. La barra inferior permite elegir una calzada y mostrar la **Grilla** métrica de referencia. **Medidas** configura la próxima calle. Un toque corto con el botón derecho retrocede un paso. Mantenelo pulsado para volar.
- **Editar** permite seleccionar el asfalto o la vereda incluso con los puntos ocultos por **F1**. Probá materiales, mové los deslizadores o usá **+** y **−**. La calzada se mide de borde a borde, sin las veredas. **Del material** restaura el ancho de la textura. **Aplicar** comparte los cambios en toda esa calle. **Puntos** vuelve a las herramientas sin confirmar la vista previa. Los módulos rígidos de Workshop se editan como objetos.
- **Editar → Terreno** compara el relieve actual en naranja y el propuesto en verde. El suavizado va de 0 a 100. Empezá en 50 y subilo a 85 para redondear las lomas. Ajustá la pendiente objetivo y la banquina. **Nivelar terreno** modifica el terreno por separado y respeta los puentes. Aplicá las medidas de la calle primero. Si la pendiente máxima supera el objetivo, alargá el trazado o revisá las alturas de los cruces.
- **Demoler** resalta la calle en rojo. Hacé dos clics sobre la misma calle dentro de cuatro segundos para quitarla con sus veredas. Al apuntar a otra se cancela la confirmación. **X** sale del modo. **Ctrl + Z** deshace tu cambio.

Los cruces en T siguen el material y las marcas de la vía pasante, incluso en curvas. En cruces de cuatro brazos se mantiene libre el centro.

### Corrección de Workshop · 0.17.1

Con el editor cerrado, abrí **Iniciar Marmota.cmd → Actualizar** en ambas PC. La primera apertura comprueba los 19 paquetes, conserva los que ya están completos y prepara los faltantes mediante SteamCMD. Incluye Road Expansion, [Road Remastered Expansion de Nardo](https://steamcommunity.com/sharedfiles/filedetails/?id=2278042205) y Traffic Expansion (Fixed IDs). No hace falta borrar la caché ni suscribirse a mano.

### Calles, montaña y perfiles compartidos · 0.17

Hagan una copia del mapa antes de editar. El anfitrión tiene **Ver lista → Calles y tráfico** activado de fábrica. Pueden desactivarlo y se recuerda la elección. Steam prepara Road Expansion, Road Remastered Expansion y Traffic Expansion (Fixed IDs) en los equipos de la sesión. En **Environment → Roads** pulsá **B** o **Calles**.

**Road Expansion** muestra 43 módulos con miniaturas. **Cruce equipado** arma cuatro brazos de calzada con las luces y los semáforos que elegiste. Alterná **Salidas abiertas** y **Con playas y remates** para agregar los dos estacionamientos y los dos finales. Una confirmación coloca todo el cruce como grupo de Objetos. Para deshacerlo, usá **Ctrl + Z**. Probá **RRE Line #1** sobre terreno plano. Arrastrá para repetir tramos de 28 m. Hacé clic para fijar la vista previa y confirmá con **Colocar**. Para continuar, acercá el cursor al extremo de una pieza compatible. El imán ajusta el giro, la altura y el acceso. **Alt** lo desactiva. **Shift** permite diagonales de 45°. Los módulos son objetos rígidos. Usá **Continuo** y **Montaña** para seguir pendientes largas.

**Road Parking Zone #1** viene elegido para estacionamiento. Ocupa 48 × 48 m por módulo. Las dos playas, la vereda, el remate y la rampa de Road Expansion están en la primera página. **Mobiliario** ya trae la farola **#TE Street Light #1 [Lights]** y el semáforo **#TE Traffic Light #1** cuando está cargado el paquete. **Ver conjunto → Colocar** los agrega sobre una calle trazada. Los semáforos sirven de señalización visual.

1. **Trazados → Continuo** permite iniciar una calle en el suelo o sobre otra. Mové el mouse para ver el ancho y la curva. Hacé clic por tramo, **Shift** para alinear, **Alt** para soltar el imán y **X** para terminar. Con **F1** recuperás las guías si las ocultaste. Las miniaturas del panel eligen el material del siguiente trazado. También tenés curvas de tres puntos, trazado a mano, paralelas y manzanas por arrastre.
2. En **Ciudad** podés elegir una rotonda, ajustar su radio y previsualizarla sobre el botón antes de transformar el cruce. Para dejar libre un garaje, seleccioná la calle, elegí **Accesos** y hacé clic sobre la vereda del lado correspondiente. **Cerrar acceso** restaura ese tramo.
3. **Montaña** adapta el terreno a la calzada completa. Elegí la pendiente objetivo de 8, 12 o 18 % y el ancho de banquina. Pasá el cursor sobre **Montaña** para ver el ajuste, luego hacé clic. Si el desnivel exige más pendiente, alargá el trazado con curvas. Se conservan los puentes. El límite de movimiento de tierra por pasada es de 12 m.
4. En **Mobiliario**, elegí iluminación, carteles, árboles, estacionamiento, marcas, semáforos u objeto libre. El visor muestra prefabs del equipo y modelos disponibles. Ajustá lado, distancia, separación y giro. Las marcas siguen el asfalto. El desplazamiento se mide desde el eje. Los semáforos se distribuyen junto a las entradas de un cruce de tres o más brazos. Usá **Vista previa** y **Colocar** para un solo modelo. **Ver conjunto → Colocar** confirma el grupo de objetos. **Al terminar** lo genera en calles nuevas al finalizar el trazo. Los estacionamientos se colocan aparte, por filas o siguiendo el borde. Para dibujar filas elegí la pieza que representa una plaza o línea y arrastrá el eje en el terreno.
5. **Perfiles** guarda el diseño para el equipo junto con los identificadores de los modelos. Si eliminás un prefab que usaba un perfil, volvé a elegirlo. La vista previa del trazo es local. Los cambios confirmados se comparten y las colocaciones se deshacen en grupo.

Pueden editar calles distintas al mismo tiempo. Si ambos cambian la misma, prevalece la primera edición confirmada. Montaña necesita que la herramienta Terreno esté libre. Las veredas, las sendas y los remates generados se ven en Marmota. La exportación de esas mallas al cliente estándar sigue pendiente.

### Calles en equipo · 0.16

En **Environment → Roads** pueden trabajar en calles distintas a la vez. Cada uno conserva su selección. Si dos cambios coinciden en la misma calle, queda el primero que confirma el anfitrión y aparece un aviso. Para deshacer una edición de calles desde el historial, primero salgan todos de Roads.

1. En **Veredas**, elegí la textura de **Calle** y la de **Vereda**. Podés empezar con **Barrio**, **Avenida** o **Sendero**. Los perfiles ajustan los lados, el ancho, la altura y las sendas. En una calle seleccionada, cambiar el asfalto tiene efecto inmediato.
2. Activá **Izquierda**, **Derecha**, **Inicio** y **Final** en cualquier combinación. Para una franja de frente, dejá activo solo un extremo. Con **Nuevas · Automático** se repite el diseño al dibujar. En una calle existente pulsá **Aplicar a esta calle**. **Quitar veredas** conserva el asfalto.
3. En **Trazar**, usá **Puntos** para definir tramos, **A mano** para arrastrar y soltar o **Curva** para marcar inicio, paso y final. Con **Paralela** seleccioná una calle abierta a nivel y hacé clic a un lado. **Ctrl + clic** sobre un eje inicia un ramal en modo Puntos, con el trazo anterior terminado. **Alt** suelta el imán. **X** termina o cancela el boceto.
4. Al cruzar dos calles a nivel se recortan las veredas y se redondean las esquinas. **Sendas** marca los cruces peatonales donde hay dos veredas. Los frentes se ocultan en los extremos ocupados. En **Editar → Nivelar terreno** pasá el cursor para ver la zona, ajustá la banquina y hacé clic para nivelar cuando Terreno esté libre.

Las esquinas se calculan entre calles distintas. Las veredas y sendas se guardan en Marmota y se generan al abrir la partida. La exportación de estas mallas a Unturned estándar sigue pendiente. Evitá autocruces y empalmes casi paralelos. Accesos abre un hueco en la vereda. Nivelar terreno conserva la pendiente a lo largo de la calle y omite tramos elevados.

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
