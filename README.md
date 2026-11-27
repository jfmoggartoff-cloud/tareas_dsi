# Encargos DSI

Herramienta de seguimiento de los encargos que la alta dirección de PROINVERSIÓN asigna a la Dirección de Servicios al Inversionista (DSI). Muestra qué persona del equipo está en cada encargo, los plazos y la carga de trabajo, para decidir asignaciones.

## Vistas

| Vista | Para qué sirve |
|---|---|
| **Backlog** | Lista de encargos, del plazo más próximo al más lejano. Título, fechas, responsables, estado y prioridad se editan en la misma fila. |
| **Pipeline** | Tablero por estado (Por iniciar, En curso, En riesgo, En pausa, Completados). Las tarjetas se arrastran entre columnas. |
| **Gantt** | Línea de tiempo por días, semanas o meses, agrupada por encargo o por persona. Las barras se arrastran para mover fechas. |
| **Equipo** | Carga de cada persona en las próximas 12 semanas, encargos atrasados y quién está libre. |
| **Cargar datos** | Formulario de nuevo encargo, gestión del equipo, pegado de filas desde Excel y exportación a CSV. |

Funciona en computadora y en celular. Tiene modo claro y oscuro según el equipo del usuario.

## Dónde se guardan los datos

La herramienta tiene dos modos y elige uno sola al abrirse:

1. **Enlace publicado en Claude** (modo principal). Los datos se guardan en una base compartida y privada: todos los que tienen acceso ven los mismos encargos y los cambios al instante.
2. **Fuera de Claude** (por ejemplo, GitHub Pages o el archivo abierto en el navegador): es una **versión de demostración**. La primera vez que se abre, carga 8 encargos y 5 personas de ejemplo para mostrar todas las funciones. Las fechas se calculan a partir del día en que se abre: siempre hay encargos en curso, uno atrasado, uno en pausa y uno completado. Los cambios se guardan solo en ese navegador, en `localStorage`, y nadie más los ve. La página lo avisa con una franja amarilla.

Los ejemplos son ficticios (por ejemplo, "Especialista Uno") y llevan la etiqueta **Ejemplo**. Se quitan desde *Cargar datos → Exportar y limpiar*. Para volver a verlos, borra los datos del sitio en el navegador y recarga la página.

Este repositorio **no contiene datos reales**: no hay encargos reales ni nombres de personas en ningún archivo.

> Importante: si en el futuro se agregan datos al repositorio y este es público, cualquiera en internet podría leerlos. Los encargos de la alta dirección deben seguir en el enlace de Claude o en un servidor institucional.

## Archivos

| Archivo | Contenido |
|---|---|
| `index.html` | La herramienta completa (HTML, CSS y JavaScript en un solo archivo, con el logo incrustado). |
| `robots.txt` | Pide a los buscadores no indexar el sitio. |
| `.nojekyll` | Hace que GitHub Pages sirva los archivos tal cual. |

No necesita instalación, servidor ni compilación. Solo carga la fuente Poppins desde Google Fonts; sin internet usa Helvetica o Arial.

## Marca

Sigue el Manual de identidad de PROINVERSIÓN: logo oficial con su acento, rojo institucional `#C3261F` y gris `#575756`.

## Modelo de datos

Dos colecciones:

- `tareas`: `titulo`, `origen` (encargado por), `responsables` (lista de ids de personas), `inicio` y `fin` (AAAA-MM-DD), `estado` (`pendiente`, `curso`, `riesgo`, `pausa`, `completada`), `prioridad` (`alta`, `media`, `baja`), `avance` (0–100), `descripcion`, `creada`, `actualizada`.
- `personas`: `nombre`, `funcion`, `equipo`, `color`.

Un encargo se marca como **atrasado** cuando su fecha de fin ya pasó y no está completado.
