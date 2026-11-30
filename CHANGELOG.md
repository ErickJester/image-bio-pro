# Historial de versiones

Las reglas para numerar las versiones están en [`docs/versionado.md`](docs/versionado.md). Cada commit de `main` que cambia el sitio es una versión. Los que solo tocan guiones, mazos o documentos no llevan versión.

**En producción: 1.0.0.** El repositorio va en 1.16.3.

## 1.16.3 (30 de noviembre de 2026)

- Nosotros: dejan de mostrarse en el equipo el Dr. Saúl Jiménez Jiménez, el Dr. Juan Villegas Cortez, Gerardo Mejía Hernández y el Biól. Isaac Emanuel Mani Arellano. Sus fichas quedan comentadas en `app/sitio.py` y sus fotos se conservan. Los demás integrantes se mantienen.

## 1.16.2 (8 de noviembre de 2026)

- Videos: "Frontend: el sitio funcionando" pasa a ser el último de la lista (el 13) y ya se reproduce con su enlace de YouTube. Los videos de Backend, inferencia, medición y Colab suben un lugar, del 8 al 12. Todos los videos de la lista ya tienen enlace.

## 1.16.1 (8 de noviembre de 2026)

- Cabecera en celular: los logos del proyecto y de la UAM se hacen más chicos y quedan simétricos, uno a cada lado de "BioImage-Repro UAM", y el lema va centrado debajo. En tableta y escritorio no cambia.

## 1.16.0 (8 de noviembre de 2026)

- Videos: la lista del curso ya no se divide en "Red neuronal" y "Sitio web"; son una sola lista en el orden del curso, y el encabezado del reproductor dice el módulo y el número de video.
- Videos: se cargan el 12 y el 13 (cuaderno de Colab, primera y segunda parte) con sus enlaces de YouTube.
- Videos: se quitan de la lista el 14 (despliegue en la nube) y el 15 (Nginx, dominio y HTTPS). El curso queda en 13 videos; solo el 8 (Frontend) sigue como marcador.

## 1.15.0 (7 de noviembre de 2026)

- Videos: ya se reproducen en la página los videos 1 al 7 y el 9, 10 y 11 del curso, con los enlaces del canal de YouTube del proyecto. Siguen como marcador el 8 (Frontend), el 12 y el 13 (Colab) y el 14 y el 15 (despliegue y Nginx), hasta que se suban.

## 1.14.3 (7 de noviembre de 2026)

- Nosotros: el enlace de Google Académico ya no se encima con los datos de la persona; los datos y el enlace van en un solo bloque de la tarjeta.
- Nosotros: la foto de Isaac Emanuel Mani Arellano se reencuadra para que su rostro quede al centro.

## 1.14.2 (7 de noviembre de 2026)

- Nosotros: se restauran el Dr. Juan Villegas Cortez, Gerardo Mejía Hernández (ahora con acentos) y el Biól. Isaac Emanuel Mani Arellano, que se habían quitado por error al aplicar la lista del documento de correcciones.
- Nosotros: nuevos colaboradores, el Dr. Noé Salinas Arreortúa (con foto) y el Dr. Gerardo Blancas Flores (con el icono de perfil sin foto).
- Nosotros: enlaces de Google Académico del Dr. Saúl Jiménez Jiménez y de la Dra. Sheila Irais Peña Corona.

## 1.14.1 (6 de noviembre de 2026)

- Banco de imágenes: toda imagen nueva queda "Pendiente de aprobación". Una persona administradora la aprueba, la rechaza o la regresa a pendiente desde Administración → Banco de imágenes, donde también hay filtros por estado. Columna nueva `estado` en `imagen_banco`, que se agrega sola a las bases anteriores, y columna `estado` en el CSV.
- El estado de cada imagen se ve en la página del banco y en Mi perfil, en la nueva sección "Mis imágenes del banco".
- Formularios: el texto de introducción del banco va justificado, las casillas y botones de opción dejan espacio con su texto y las preguntas tienen el mismo tamaño que las etiquetas.

## 1.14.0 (6 de noviembre de 2026)

- Banco de imágenes (`/banco/`): las personas con cuenta aportan fotografías con nombre, institución, especie, órgano reproductivo, tipo de tinción y, si fue en un experimento, el número de aceptación del comité de cuidado y uso de animales. Piden autorización para entrenar el modelo; sin ella no se guarda nada. Se aceptan BMP, PNG, TIFF y JPG, hasta 20 por envío y 60 MB cada una, y se comprueba que el archivo sea de verdad una imagen.
- Las imágenes se guardan en el disco del servidor (`instance/banco/`). Hay un tope del banco (`BANCO_LIMITE_GB`, 30 por omisión) y un margen de disco libre (`BANCO_MARGEN_GB`, 5 por omisión). Tabla nueva `imagen_banco`.
- Administración: el panel tiene "Banco de imágenes", con los datos de cada imagen, el espacio usado, descarga de cada archivo y exportación de la tabla en CSV.
- Menú: nueva opción "Banco de imágenes".
- Documentos: requisitos RF-54 a RF-57, README y guía de despliegue con el espacio en disco.

## 1.13.4 (6 de noviembre de 2026)

- Menú: la página activa pasa de amarillo a azul institucional con letra blanca, para que contraste menos con la barra y coincida con los botones y la ruta de navegación.

## 1.13.3 (6 de noviembre de 2026)

- ¿Qué es BioImage-Repro UAM?: la introducción explica con palabras más sencillas las dos secciones de la plataforma, sin "frontend" ni "backend".
- Nosotros: Pérez con acento en Luis Enrique Pérez Caltzontzin, cargos con la misma mayúscula (Profesor-Investigador), "M. en C." en Juan Isaac Chávez Corona y "Dra." en Xelhua Elihut Marcos Benítez.
- Nosotros: la foto de la Dra. Patricia Mora Medina se muestra completa, con franjas a los lados, para no cortar el rostro.

## 1.13.2 (6 de noviembre de 2026)

- Nosotros: las tarjetas del equipo comparten filas de una cuadrícula, así que fotos, nombres y datos quedan a la misma altura aunque un nombre ocupe varias líneas.
- Nosotros: se reencuadran las fotos de la Dra. Laura Olivia Arvizu Tovar, la Dra. Patricia Mora Medina y el Dr. Xelhua Elihut Marcos Benítez.

## 1.13.1 (6 de noviembre de 2026)

- Ruta de navegación (Inicio › página): pasa a una píldora con icono de casa, flechas como separador y la página actual resaltada en azul. El HTML es ahora un `<nav>` con lista en las 19 páginas que la usan.

## 1.13.0 (6 de noviembre de 2026)

- Nombre unificado: "BioImage-Repro UAM" en la cabecera (sin mayúsculas), el bloque de infografías y el PDF. El subtítulo pasa a minúsculas.
- Inicio: imagen principal con un análisis de ejemplo y un párrafo que aclara que hay dos modelos (fluorescencia y campo claro), ambos preliminares.
- Menú: "Nosotros" pasa a "¿Qué es BioImage-Repro UAM?", "Aliados" pasa a "Nosotros" y se agregan "Artículos" y "Calendario del microscopio".
- Nosotros: 18 personas con los cargos y el orden del documento del cliente y 11 fotos nuevas. Salen tres personas que no estaban en esa lista.
- Contacto: mapa de la UAM Iztapalapa. Aviso de privacidad con el texto sobre uso, registro y conservación de imágenes.
- Calendario del microscopio: formulario para dejar el correo y recibir la invitación. Tabla nueva `solicitud_calendario`.
- Roles: las cuentas son `usuario` o `admin`. Columna nueva `rol` en `usuario`, que se agrega sola a las bases anteriores. El comando `flask --app run crear-admins` crea a los dos administradores iniciales con contraseñas de prueba guardadas en `instance/admins_iniciales.txt`.
- Administración (`/admin`): lista de cuentas con botón para dar o quitar el rol de administrador, correos del calendario y gestión de artículos.
- Artículos (blog): listado público y editor en Markdown con subida de imágenes para administradores. Tabla nueva `articulo`. Dependencias nuevas: Markdown y bleach.
- Mi perfil: cambio de contraseña.

## 1.12.0 (3 de noviembre de 2026)

- Cabecera: pasa a una banda azul institucional, con los logos y el nombre del proyecto en blanco, al estilo de la cabecera de la UNAM.
- Botones principales: de verde con letra negra a azul institucional con letra blanca, para que haya contraste. El enlace "Ver todas las infografías" se ve más oscuro y en negrita.
- Analizar imagen: sin cuenta, el aviso dice "Para el análisis de imágenes se requiere el acceso con una cuenta" y hay dos botones, "Iniciar sesión" y "Crear cuenta", que llevan a cada formulario de la página de acceso.
- Inicio: nuevos textos en la descripción, el objetivo, las tres tarjetas del recorrido de una imagen, los resultados y la sección de análisis. La red se describe como de aprendizaje supervisado y el estudio estadístico como descriptivo.
- Correo de contacto oficial: bioimareprouami@gmail.com, en el pie, en Contacto y en el aviso de recuperar contraseña.
- Tipografía: títulos en Playfair Display y texto en Source Sans 3, con una escala de tamaños más marcada en todo el sitio.
- Colores: azul marino con detalles dorados y mayor contraste en textos, bordes y botones; la cabecera lleva degradado.
- Infografías: el bloque de la página de IA se llama "Infografías ImageRepro UAM", va centrado y deja ocho huecos en dos filas.
- Contador de visitantes en el pie: suma una vez por sesión del navegador y no guarda datos de la persona. Usa la tabla nueva `contador`, que se crea sola al arrancar.
- Aliados: fotos del Dr. Roberto Carlos Lazzarini Lechuga y del Dr. Jorge Eduardo Vieyra Durán, y un icono de perfil sin foto para el Dr. Saúl Jiménez Jiménez, mientras llega la suya.

## 1.11.1 (30 de octubre de 2026)

- Configuración: `requirements-modelo.txt` ya no dice que PyTorch es opcional, porque el sitio necesita los modelos para analizar.
- Las instrucciones del proyecto para el desarrollo pasan a `.claude/CLAUDE.md` y se agrega `.vscode/settings.json` para el editor.

## 1.11.0 (28 de octubre de 2026)

- Recuperar contraseña: Entrar lleva el enlace "¿Olvidaste tu contraseña?". La persona escribe su correo y recibe un enlace para elegir una contraseña nueva; el enlace dura una hora y sirve una sola vez.
- La respuesta es la misma exista o no la cuenta, para no revelar quién está registrado.
- El sitio manda correo por SMTP con las variables `MAIL_SERVIDOR`, `MAIL_PUERTO`, `MAIL_USUARIO`, `MAIL_REMITENTE` y `MAIL_CLAVE`, que van en el archivo `.env` del servidor (no se sube a Git). Si faltan, se avisa a la persona que escriba al correo de contacto.

## 1.10.3 (28 de octubre de 2026)

- Pie de página: los logos del proyecto y de la UAM se muestran en blanco para que no se pierdan en el fondo azul.

## 1.10.2 (28 de octubre de 2026)

- Pie de página: más discreto, con letra, espacios y logos más chicos, y en celular se ve como una sola columna centrada.

## 1.10.1 (28 de octubre de 2026)

- Pie de página: se quita la fila de enlaces a las páginas y las redes oficiales de la UAM Iztapalapa pasan a ser iconos blancos (Facebook, X, Instagram y YouTube) en lugar de texto.
- Fondo: el difuminado de color ya no se repite, así que no se corta con una línea en las páginas largas como Nosotros.

## 1.10.0 (28 de octubre de 2026)

- Pie de página: pasa a una banda oscura centrada con el nombre del proyecto, el domicilio, el teléfono, el correo, los logos del proyecto y de la UAM, los enlaces, las redes y la leyenda legal.
- Correo de contacto provisional: uamiztapalapa62@gmail.com, en el pie y en Contacto.
- Aliados: los colaboradores aparecen al final de la lista.

## 1.9.0 (27 de octubre de 2026)

- Aliados: se agregan las fotos de Isaac Emanuel Mani Arellano y de Gerardo Mejia Hernandez, y Gerardo Mejia Hernandez aparece como colaborador.

## 1.8.1 (27 de octubre de 2026)

- Videos: los videos 1, 2 y 3 vuelven a quedar comentados en `app/sitio.py`; la página muestra el marcador hasta que se publiquen.
- Aliados: se quitan Gerardo Blancas Flores, Juan José Pérez Rivero, Marcela Vergara Onofre y Jesús Eduardo Barrera Morales.

## 1.8.0 (26 de octubre de 2026)

- Infografías y Videos pasan a ser dos páginas distintas, cada una con su entrada en el menú y en el pie.
- Infografías (`/infografias`) muestra solo el mosaico y su ventana. Videos (`/videos`) muestra el reproductor y la lista del curso.
- La página de Inteligencia Artificial enlaza solo a las infografías.

## 1.7.0 (26 de octubre de 2026)

- Infografías y videos: los videos 1, 2 y 3 del curso (módulo 1) ya se reproducen en la página, con el reproductor de YouTube. Los otros 12 siguen como marcador hasta que se suban.

## 1.6.2 (26 de octubre de 2026)

- Nosotros: cada párrafo de la sección "Cómo está hecha" termina con "(Artículo en preparación)".

## 1.6.1 (25 de octubre de 2026)

- Infografías y videos: el video seleccionado ya no lleva la franja verde a la izquierda; se distingue por el borde y el fondo.

## 1.6.0 (25 de octubre de 2026)

- Aliados: se agregan las fotos de la Dra. Sheila Irais Peña Corona, la Dra. Edith Arenas Ríos, la Dra. María del Rosario Tarragó Castellanos, el Dr. Juan Villegas Cortez y Luis Enrique Perez Caltzontzin, en cuadros del mismo tamaño.
- Aliados muestra la foto del equipo arriba de la lista.

## 1.5.1 (25 de octubre de 2026)

- El video 1 queda comentado en `app/sitio.py`: la página lo muestra como marcador hasta que el video se publique.

## 1.5.0 (25 de octubre de 2026)

- Infografías y videos: el video 1 del curso (El problema y la imagen digital) ya se reproduce en la página, con el reproductor de YouTube. Los otros 14 siguen como marcador hasta que se suban.

## 1.4.7 (25 de octubre de 2026)

- Aliados: Luis aparece con su nombre completo, Luis Enrique Perez Caltzontzin.

## 1.4.6 (25 de octubre de 2026)

- El logo de la UAM se separa de la orilla y queda a la misma altura que el logo del proyecto.
- El logo del proyecto es el ícono de la pestaña del navegador y de la pantalla de inicio del celular.

## 1.4.5 (25 de octubre de 2026)

- El encabezado muestra el logo del proyecto en lugar del círculo.
- El logo de la UAM Unidad Iztapalapa va en la esquina superior izquierda del encabezado; en tableta y celular queda arriba del nombre para no encimarse.

## 1.4.4 (25 de octubre de 2026)

- El encabezado del sitio dice "Plataforma Web con Inteligencia Artificial para análisis de imágenes de microscopía de fluorescencia" debajo del nombre.
- En celular el texto baja de línea y el círculo del logo ya no se corta.

## 1.4.3 (25 de octubre de 2026)

- Aliados: la foto va primero y todas son cuadradas y del mismo tamaño, así las filas quedan alineadas aunque el nombre ocupe más de una línea.

## 1.4.2 (25 de octubre de 2026)

- Las reglas de git del proyecto (`CLAUDE.md`) y la guía de versionado piden que el mensaje de cada commit lleve el tipo, dos puntos, el número de versión y el resumen: `fix: v1.4.2 corrige el enlace de contacto`.

## 1.4.1 (25 de octubre de 2026)

- Se agregan las reglas para numerar las versiones (`docs/versionado.md`) y este historial de versiones.
- Cada commit de `main` pasa a ser una versión, y los commits del 24 de octubre quedan etiquetados de la 1.0.1 a la 1.4.0.

## 1.4.0 (24 de octubre de 2026), commit `fc2a806`

- Infografías y videos muestra los 15 videos del curso en dos secciones: desarrollo de la red neuronal convolucional y desarrollo del sitio web.
- Reproductor grande, botones de anterior y siguiente, pestañas por sección y marca de videos vistos, que se guarda en el navegador de cada persona.

## 1.3.0 (24 de octubre de 2026), commit `cb69da2`

- El pie lleva los datos de la UAM Unidad Iztapalapa y sus redes oficiales.
- Contacto con la dirección y el teléfono de Iztapalapa.
- Aliados muestra las 14 personas del proyecto con su cargo, y cada tarjeta puede llevar el enlace a Google Académico.
- Nosotros lleva el texto del cliente y la sección "Cómo está hecha".

## 1.2.2 (24 de octubre de 2026), commit `bfa4014`

- El plan de videos del curso pasa a 15 videos: frontend y backend en el módulo 3 y el cuaderno de Colab en dos videos del módulo 4.

## 1.2.1 (24 de octubre de 2026), commit `2418657`

- Se regeneran los documentos de Word de los guiones con el nombre nuevo.

## 1.2.0 (24 de octubre de 2026), commit `271e3b3`

- El proyecto pasa a llamarse BioImage-Repro UAM en el sitio, el informe en PDF, la documentación y los guiones.

## 1.1.0 (24 de octubre de 2026), commit `3a9658b`

- El módulo 1 pasa de seis videos a tres, con guion en sus dos versiones y Word.
- "Sesión" se cambia por "módulo" en los guiones.

## 1.0.3 (24 de octubre de 2026), commit `72e9bf6`

- Se quita el color y los diez grados de los guiones de los videos 1 y 2, porque el sistema ya no los muestra.

## 1.0.2 (24 de octubre de 2026), commit `62b371e`

- Se reducen las repeticiones de los seis guiones y se varía el vocabulario.
- La descripción del proyecto del video 1 se dice con otras palabras.

## 1.0.1 (24 de octubre de 2026), commit `94ebaf6`

- Se ajustan la apertura y la agenda del guion del video 1.
- Se generan los documentos de Word de los seis guiones.

## 1.0.0 (21 de octubre de 2026), commit `b9aeaa0`

Primera versión en producción.

- Detección con los dos modelos, conteo, área y largo, con media y desviación estándar.
- Gráfica de distribución por imagen y, con varias imágenes, la de promedios.
- Hasta 10 imágenes por análisis, con barra de progreso, avisos y un solo PDF.
- Descarga de CSV y PDF, y "Mis análisis" para volver a ver un análisis.
- Imagen marcada con zoom y datos de cada espermatozoide al pasar el mouse.
- Cuentas, páginas informativas y sitio en español e inglés.

Los commits del 21 al 23 de octubre que van después de la 1.0.0 (guiones de la sesión 1, base de conocimiento y configuración de Nginx) son anteriores a este esquema y no tienen versión.
