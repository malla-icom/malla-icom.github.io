# Plan de Carrera · Ingeniería Comercial USM — v4.0

## Actualización v1.3

Esta versión incorpora:
- Colores suaves por departamento, con leyenda y filtro.
- Matemática aparece primero en el orden vertical de cada semestre.
- Malla sin barra de desplazamiento horizontal: 10 columnas en pantallas amplias y distribución en filas en pantallas más pequeñas.
- La tarjeta completa marca/desmarca la aprobación; el nombre del ramo queda tachado cuando está aprobado.
- Botón pequeño “i” para abrir los detalles y prerrequisitos del ramo.
- Separación entre prerrequisitos que son asignaturas del plan y códigos externos o de planes anteriores. Los sufijos Y/T se reconocen como ayudantías/talleres complementarios y no como requisitos.
- Resolución automática de equivalencias declaradas en el propio PDF cuando son inequívocas.
- Los códigos externos no se agregan como ramos; se pueden confirmar manualmente en el detalle cuando no hay una equivalencia oficial inequívoca.
- Orden visual de asignaturas por departamento en cada semestre.
- Nombre completo y sigla de cada ramo interno en los prerrequisitos.
- Leyenda de departamentos debajo de la malla y botón de aprobación más pequeño.

## Cómo actualizar GitHub Pages

1. Descomprime este ZIP.
2. En GitHub, abre el repositorio `plan-carrera-icom`.
3. Selecciona **Add file → Upload files**.
4. Arrastra los cinco archivos: `index.html`, `styles.css`, `data.js`, `app.js` y `README.md`.
5. GitHub indicará que son archivos existentes; confirma la actualización y presiona **Commit changes**.
6. Espera a que GitHub Pages vuelva a publicar. Recarga la página con `Ctrl + F5`.

## Importante sobre los prerrequisitos

Los requisitos se transcriben de la columna del PDF. Si el código coincide con una asignatura del plan, se valida con el estado de esa asignatura. Si coincide con una equivalencia única declarada en el mismo PDF, se vincula a esa asignatura. Los sufijos Y/T identifican ayudantías y talleres asociados a la cátedra base; no son prerrequisitos y se excluyen de la evaluación. Otros códigos externos o de planes anteriores se identifican y requieren confirmación en el historial SIGA cuando no existe equivalencia inequívoca en el PDF.

La disponibilidad calculada es orientativa y no sustituye la validación de SIGA o Secretaría de Estudios. En particular, ICS315 contiene códigos ICS213 y HAH103 que no aparecen en esta malla; ICS399 contiene ICS387 como alternativa externa y exige además 143 SCT aprobados. Confirma esos casos con Secretaría.

El progreso se conserva en el almacenamiento local de ese navegador y dispositivo; no se sincroniza automáticamente entre dispositivos.


## Ajustes v1.5
- La aprobación se representa con una tacha diagonal burdeos sobre toda la tarjeta, manteniendo el estilo clásico de la referencia.
- Se eliminó el tachado horizontal del texto.
- Las palabras se ajustan por espacios; no se parten arbitrariamente en mitad de una palabra.
- Se amplió el área útil del nombre del ramo y se dio un poco más de altura a las tarjetas.
- Se usa Inter para una tipografía más neutra y legible; Manrope se conserva en títulos.


## Identidad visual ICOM
Se incorporan `favicon.png` y `favicon.ico` con el identificador ICOM en azul marino y blanco. El título de la pestaña se actualiza a «Malla ICOM USM».


## Identidad visual v1.7
El favicon ahora representa la fachada de la Casa Central USM de Valparaíso, con su torre central y reloj, en ilustración lineal institucional azul marino, marfil y dorado.


## Actualización v1.8
- El favicon utiliza el logotipo oficial de la USM alojado en el sitio institucional.
- El encabezado de cada semestre ahora es interactivo: un clic marca como aprobados todos sus ramos; si ya están todos aprobados, otro clic quita las marcas.
- El encabezado muestra el contador de ramos aprobados del semestre.
- La aprobación masiva respeta los filtros visuales: actúa sobre todos los ramos del semestre, incluso si alguno está oculto por una búsqueda o filtro.


## Identidad visual v1.9
La marca se simplifica a las letras «ICOM» en azul marino y blanco, sin escudo, edificio ni símbolos adicionales. Se incluyen favicon.svg, favicon.png y favicon.ico; el encabezado también muestra únicamente «ICOM».


## Ajuste v2.0
El encabezado interactivo de cada columna muestra únicamente «N° semestre». Al pulsarlo, aprueba todos los ramos de ese semestre; si todos ya están aprobados, un segundo clic quita las marcas. Se eliminaron SCT, cantidad de ramos y contador de aprobaciones del encabezado.


## Ajuste de encabezados v2.0
Los botones de semestre muestran únicamente el número de semestre y la línea «SCT · cantidad de ramos». Se quitó el texto de progreso (por ejemplo, «4/7 aprobados» o «Quitar marcas»); la acción de aprobar o desmarcar el semestre sigue funcionando al hacer clic.


## Ajuste móvil v2.1
En pantallas de hasta 820 px, la malla mantiene los diez semestres en una sola fila horizontal, igual que en escritorio. Se navega con desplazamiento lateral táctil y barra horizontal visible; se elimina el apilado vertical de semestres. En celulares estrechos las columnas usan 188 px para mantener legibilidad. La vista de escritorio no cambia.


## Modo oscuro v2.2
Se incorpora un interruptor luna/sol en la barra superior. La preferencia se guarda por separado del avance académico en localStorage, se conserva al recargar y actualiza el color de la barra del navegador móvil. La paleta usa carbón/azul noche con texto claro, superficies diferenciadas y conserva los colores de los departamentos.


## Ajustes móviles y limpieza v2.3
- Se eliminaron los filtros de búsqueda/departamento/estado para simplificar la interfaz.
- La barra superior móvil se reorganiza en dos filas: marca y acciones arriba, pestañas completas abajo.
- El botón de modo oscuro deja de superponerse y sigue funcionando en móvil.
- Se mejoraron los íconos de las tarjetas resumen y su nitidez visual.
- Se mantiene la malla horizontal en celular, con desplazamiento lateral.


## Limpieza de mensajes v2.4
Se elimina el texto explicativo bajo el título de cada vista. El aviso «Desliza horizontalmente para ver los semestres» queda oculto en PC y solo aparece en pantallas angostas con interacción táctil.


## Ajuste de avisos v2.5
Se elimina de la leyenda el mensaje «✓ en el círculo = marcar como aprobado» en PC y celular. El aviso de desplazamiento horizontal permanece únicamente en dispositivos táctiles con pantalla angosta; en PC queda oculto.


## Ajustes v2.6
- El aviso de desplazamiento horizontal se muestra únicamente en teléfonos táctiles estrechos (hasta 700 px, sin hover y con puntero coarse); queda forzado a ocultarse en PC, incluso si se reduce el ancho de la ventana.
- Se eliminan los botones de importar/exportar respaldos y sus funciones.
- Se reinicia el avance anterior usando una nueva clave local. Cada persona debe marcar nuevamente sus ramos; desde entonces, el progreso se guarda automáticamente en el navegador de ese dispositivo.


## Ajustes v2.7
- El resumen académico (SCT aprobados, en curso, pendientes y asignaturas aprobadas) ahora aparece debajo de la malla curricular.
- Se implementa el contenido de la leyenda de colores por departamento, que antes estaba vacía: cada color muestra su departamento y cantidad de asignaturas.
- Se mejora la legibilidad de la leyenda en modo claro, oscuro y celular.


## Ajuste visual v2.8
- Se alinea el título «Malla curricular» y la leyenda de estados con el margen interior del bloque principal de Ingeniería Comercial.
- Se ajusta el margen para mantener la simetría en escritorio y celular, sin alterar la distribución de la malla ni las demás vistas.


## Ajuste de espaciado v2.9
- Se aumenta la separación vertical entre el encabezado principal y el título «Malla curricular».
- Se amplía ligeramente el espacio entre el título, la leyenda de estados y el contenido, manteniendo la alineación horizontal.
- Se ajustan los mismos espacios para celular.


## Rediseño visual v3.0
- Nueva identidad minimalista-tecnológica: azul institucional suave, superficies claras, geometría de fondo discreta y tipografía sobria.
- Encabezado simplificado a ICOM | USM.
- Navegación Malla / Avance / Planificación bajo el encabezado principal.
- Indicador circular de avance vinculado al cálculo real de SCT aprobados.
- Leyenda de departamentos junto al título de la malla.
- Malla de escritorio en cinco columnas y dos filas; en celular conserva el desplazamiento horizontal entre semestres.
- Tarjetas de ramos más limpias con acentos pastel por departamento.
- Modo oscuro rediseñado para mantener el mismo lenguaje visual.
- Se preservan los datos académicos, requisitos, estados y tacha diagonal de aprobación.


## Ajustes v3.1
- Se aumenta el espacio entre la navegación y el contenido de la malla.
- En escritorio se muestran los diez semestres en una sola fila, como en la versión anterior.
- En celular se conserva el desplazamiento horizontal entre semestres.


## Ajustes v3.2
- Las pestañas Malla, Avance y Planificación bajan ligeramente para separarse del encabezado.
- El título «Malla curricular» queda alineado al margen izquierdo del contenido.
- La leyenda de estados (Aprobado, En curso, etc.) queda justo debajo del título y alineada a su izquierda.
- La leyenda de departamentos se mueve a la derecha, en la misma línea de la leyenda de estados.
- En celular las leyendas se apilan para evitar que se compriman o se corten.


## Ajustes v3.3
- Se reduce el espacio entre las pestañas y el título «Malla curricular».
- Se corrige la alineación entre la leyenda de estados y la leyenda de departamentos.
- La leyenda de estados queda alineada con «Malla curricular» y la de departamentos queda alineada a la derecha, compartiendo la misma base visual.
- Se refinan algunas sobreescrituras de espaciado para evitar desajustes de CSS entre versiones.


## Ajustes v3.5
- La leyenda de estados y la leyenda de departamentos quedan a la misma altura en una sola línea en escritorio.
- Se evita que los departamentos se apilen en dos líneas; ahora se compactan en una fila continua.
- Se reduce un poco más el espacio entre las pestañas y el título “Malla curricular”.
- Se refinan detalles de alineación y espaciado para evitar nuevos desajustes visuales.


## Ajuste v3.5
- Corrección del selector CSS de la leyenda de estados: estaba apuntando a un hijo directo, pero el elemento está anidado dentro de `.legend-row`.
- En escritorio, las leyendas de estados y departamentos comparten ahora el mismo eje vertical, sin apilar los departamentos.
- Se conserva el apilado de leyendas en móvil para evitar compresión.


## Ajustes v3.6
- Los ramos disponibles para tomar tienen un fondo azul suave más visible y una etiqueta de estado azul.
- Los ramos que todavía requieren prerrequisitos usan un fondo gris neutro y una etiqueta diferenciada.
- Los ramos que requieren revisión externa se distinguen con un tono ámbar.
- Se mantiene el color de departamento en el borde lateral de cada ramo.
- Se ajustan los mismos estados para el modo oscuro.


## Ajustes v3.7
- Los ramos disponibles recuperan el color propio de su departamento: Matemática, Ingeniería Comercial, Informática, Ingeniería Química y Ambiental, Ingeniería en Diseño, Estudios Humanísticos y DEFIDER.
- El fondo disponible usa un tono pastel más visible del color departamental y su etiqueta también adopta ese color.
- Los ramos con prerrequisitos pendientes siguen en gris neutro para mantener una diferencia clara.
- El modo oscuro conserva el mismo criterio con tonos adaptados al fondo oscuro.


## Ajustes v3.8
- Los ramos con prerrequisitos pendientes mantienen una base gris, con un matiz muy sutil del color de su departamento.
- El borde lateral conserva el color departamental para reconocer el área sin confundir el estado.
- La etiqueta de requisito pendiente recibe el mismo matiz discreto.
- Se aplica el mismo criterio al modo oscuro.


## Auditoría documental y lógica v4.0

### Créditos según plan07.pdf (05/12/2026)
El PDF muestra 0 SCT en cinco asignaturas: ICS164, ICS233, ICS166, ICS700 e ICS701. Se conservan como 0 porque ese es el dato de la fuente. El campo global del PDF indica 0 SCT para el plan, pero los totales semestrales suman 261 SCT; la aplicación mantiene 261.

### Interpretación de conectores
- `+` se interpreta como AND: todos los tokens de un mismo grupo deben cumplirse.
- `ó` se interpreta como OR: basta con cumplir una de las alternativas completas.
- En ICS399, los 143 SCT aprobados se mantienen como requisito adicional junto con la alternativa de asignatura; la agrupación se conserva como interpretación provisional hasta confirmar con SIGA/Secretaría.

### Corrección Y/T
`Y` identifica ayudantías y `T` talleres asociados a la cátedra base. Son actividades complementarias y no prerrequisitos. Se eliminan de la lógica AND/OR, se conserva el texto literal del PDF para consulta y el detalle del ramo explica su significado. Ya no se solicita confirmación manual de esos sufijos.

### Cursos con alternativas OR o requisito compuesto
- INF303: ICI292 OR INF130.
- IQA161: ICS161 OR ICO-012A.
- ICS70825: (ICS161 AND ICS111) OR ICS70425.
- MAT034: MAT013 OR MAT023 OR MATE25, después de excluir MAT034Y (ayudantía).
- ICS294: MAT033 OR MAT034.
- ICS31125: ICS263 OR ICS31025.
- ICS316: ICS214 OR ICS213.
- ICS244: ICS141 OR ICS140.
- ICS296: ICS295 OR ICS010.
- ICS315: ICS213 AND HAH103 AND ICS244.
- ICS399: ICS387 OR ICS701, además del requisito de 143 SCT según la interpretación provisional registrada.

## Corrección académica v4.0
- `Y` significa ayudantía y `T` significa taller; ambos son componentes complementarios de la cátedra con la misma sigla base, no prerrequisitos.
- Se eliminaron todos los tokens Y/T de la lógica AND/OR. El texto original del PDF se conserva y se explica en el detalle del ramo.
- Se quitaron las casillas manuales de confirmación Y/T y se limpian confirmaciones antiguas guardadas en el navegador.
- Los créditos 0 de cinco ramos se conservan porque aparecen así en el PDF. Los totales semestrales suman 261 SCT.
