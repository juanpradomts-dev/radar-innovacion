# Radar de Innovación: estado

Punto de entrada para retomar. Actualizado: 2026-12-23, America/Lima. Qué es y cómo se lee: `README.md`.

## Estado

- **En línea:** https://juanpradomts-dev.github.io/radar-innovacion/. El robot de GitHub lo actualiza cada 3 h.
- **En GitHub desde el 23-dic-2026, con el sí de JP:** fechas falsas de Bing y permiso mal dado cuando falla `robots.txt`. 56 de 56 pruebas. Detalle en «Cambio del 22-dic-2026».
- **Publicación con segundo intento:** ya está en GitHub desde el 23-dic (`42b21e9`). Es el mismo arreglo del Radar de Startups.
- **Aplicación de escritorio** (acceso directo «Radar de Innovación»): usa la `plantilla.html` de esta PC y los datos publicados. Sin internet usa `site/datos.json`, renovado el 23-dic.
- **Sin decidir:** `plantilla.html` tiene en esta PC un cambio sin guardar, del 4-dic (buscador y «Guardados»). La aplicación de escritorio ya lo usa: no revertirlo. Falta que JP decida si se publica en la web.

## Cómo retomar

1. `python -m unittest test_radar`
2. Para una corrida real, copia la carpeta a otro lugar y corre `python radar.py` allí. La corrida escribe en `datos/`, que es del robot.
3. Para subir un cambio: `git pull --ff-only`, luego `git add` solo de tus archivos, commit y `git push`. El robot vuelve a publicar solo. `git pull --rebase` se niega mientras `plantilla.html` siga sin guardar.

## Cambio del 22-dic-2026: fechas y permisos

**Qué fallaba**

1. Bing a veces da por nueva una nota vieja. El lanzamiento del satélite EchoStar XXV es del 9-mar-2026 y figuraba como del 16-dic.
2. Bing rotula su hora como GMT, pero es la del Pacífico de EE. UU.: va 8 h atrasada (7 h en su horario de verano). Muchas notas se contaban en el día anterior.
3. Si el `robots.txt` de un medio respondía con un error 5xx o no respondía, el radar leía igual. La norma RFC 9309 pide no leer.

**Cuánto afectaba**

Se abrieron 1.379 notas de Bing: 701 de las guardadas y 678 al azar desde el 10-nov. En 1.072 se pudo saber la fecha real.

| Falla | Notas afectadas | Efecto en el impulso (0 a 100) |
|---|---|---|
| Fecha falsa por más de 2 días | 4 de 1.072 (0,4 %), todas entre las guardadas | cambian 6 de 49 tendencias, 1 punto como máximo |
| Nota contada en otro día, sobre todo por la hora | 114 de 499 (23 %) | con todas las fechas exactas cambiarían 24 de 49, 3 puntos como máximo |

En ninguno de los dos casos cambia una acción sugerida.

**Cómo funciona ahora**

- La hora de Bing se corrige: se suman 8 h, o 7 h en el horario de verano de EE. UU.
- Si la dirección de la nota lleva una fecha (`/2026/03/09/`) más de 2 días anterior a la de Bing, manda la dirección.
- Cada nota de Bing lleva el campo `fuente_fecha` en `datos/senales.json`:

  | `fuente_fecha` | Qué significa |
  |---|---|
  | `direccion` | la dirección trae una fecha: respalda la de Bing o la reemplaza |
  | `sin comprobar` | no se pudo saber: queda la fecha de Bing, con la hora corregida |

  Las notas de los feeds no llevan el campo: su fecha la pone el propio medio.
- Las notas de Bing ya guardadas se corrigen solas, una vez, en la primera corrida.
- `robots.txt`: con un 4xx se puede leer; con un 5xx o sin respuesta, tras dos intentos, no. El motivo real queda en el registro de la corrida y la página nombra la fuente en «Con problemas ahora».

**Por qué no se abre cada artículo, como en el Radar de Startups**

Entre las notas sin fecha en la dirección había 1 falsa de 829, por 5 días. Para encontrarla habría que abrir unos 120 artículos en cada corrida, y corregir las 4 falsas mueve el impulso 1 punto como máximo. Así como quedó, no hay visitas nuevas y la corrida no se alarga.

**Qué se comprobó**

- 16 pruebas nuevas, 56 en total, en Python 3.12 (el de GitHub), 3.13 y 3.14. Además se rompió el código a propósito de 39 maneras y las pruebas detectaron las 39.
- Corrida real completa en una copia aparte, con los datos del robot del 22-dic: 230 s (en GitHub tarda 232 s). La página se abrió en Chrome sin errores.
- Esa misma corrida, repetida con el código anterior para comparar:
  - Salieron 3 notas viejas que Bing daba por nuevas. Una es de noviembre de 2024: el código anterior la tomaba como del 19-dic-2026.
  - 5 de 49 tendencias cambian de impulso, 2 puntos como máximo. Las 10 primeras y todas las acciones siguen igual.
  - La fecha de las notas de los feeds no cambió.
- En las 61 direcciones que lee el radar, el permiso coincide con la norma.

**Límites**

- 4 de cada 5 notas de Bing quedan «sin comprobar» (742 de 916), porque su dirección no trae fecha. La página no muestra esa marca; solo está en los datos.
- 7 de cada 100 notas siguen contándose en otro día (antes, 23).
- Los conteos de días pasados no se rehacen. Salen solos de la cuenta: el volumen mira 14 días y la aceleración, 5 semanas.
- Tres notas de feeds estaban guardadas con la etiqueta de Bing: quedan 8 h adelantadas hasta que venzan, en 45 días como máximo.
- Si Bing arregla su reloj, sus notas quedarán hasta 8 h adelantadas (nunca en el futuro). Se corrige quitando `_de_pacifico_a_utc` de `fuentes.py`.

**Primera corrida en GitHub (23-dic, 00:18 en Lima)**

- Publicó bien, en 212 s. De las 891 notas de Bing guardadas, 169 traen la fecha en su dirección y 722 quedan «sin comprobar». Ninguna es más nueva que su propia dirección.
- McKinsey Insights dejó de leerse: su `robots.txt` tampoco responde a GitHub. Aportaba 2 de 1.388 notas guardadas. Si vuelve a responder, el radar la leerá otra vez sin tocar nada.
- Si otra fuente aparece en «Con problemas ahora» y el registro dice «robots.txt no respondió», el radar dejó de leerla a propósito.

## Reglas del proyecto

- `datos/` la escribe el robot: no se edita a mano.
- Las tendencias se ajustan en `tendencias.json` y las fuentes en `fuentes.json`.
- La clasificación es local, por reglas, sin IA ni costo. Solo se usa la biblioteca estándar de Python.
- Se respeta el `robots.txt` de cada medio y se espera 1 s entre búsquedas en Bing.
- Diseño de la página: `PRODUCT.md` y `DESIGN.md`.

## Pendientes

- JP: si el cambio de `plantilla.html` se publica también en la web.
- Feeds caídos en el robot al 22-dic: Andina (404, desde el 11-dic), Semana Económica (403, desde el 20-dic), The Robot Report (403) y Singularity Hub (desde ese día responde comprimido en gzip y el radar no lo descomprime).
- El Comercio tiene dos feeds y el radar puede pedirlos a la vez. Ya era así; para que haya una sola petición por dominio habría que leerlos uno tras otro.
