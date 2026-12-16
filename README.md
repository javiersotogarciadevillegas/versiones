# Versiones de las placas

Este repositorio es **público** a propósito y solo tiene `versiones.json`: la **última
versión** de cada placa (número, fecha y qué cambia). **Nada de código ni de contraseñas.**

Las páginas web de las placas leen este archivo desde el navegador y, al lado de su versión,
enseñan:

- ✅ — está al día.
- ⬆ vX — en GitHub hay una versión más nueva (pasando el ratón se ve la fecha y qué cambia).
- ⚪ — no se ha podido comprobar (el móvil o PC con el que la miras no tiene internet).

Lo usan las cámaras. **Desde el 16/12/2026 cada cámara tiene su propia clave**
(antes las cuatro que no son de caras preguntaban todas por `cam1`):

| Clave | Repositorio |
|---|---|
| `cam1` | cam1 (sin motores) |
| `cam1_motor` | cam1_motorsg90_mg996r |
| `cam1_ov3660` | cam1_motorsg90_mg996r_OV3660 |
| `esp32cam` | esp32cam (ESP32-CAM AI-Thinker) |
| `cam1_facial` | cam1_facial |
| `cam1_facial_motor` | cam1_facial_motoressg90_mg996r |

Las cámaras con un programa anterior siguen preguntando por `cam1` (o `cam1_facial`) hasta que
se les sube el nuevo.

## Al sacar una versión nueva de una placa

Cambia su línea en `versiones.json` (versión, fecha y cambios). La versión tiene que ser
**exactamente igual** a la que enseña la placa: si no coincide, la placa dirá que hay una
versión nueva.

GitHub guarda el archivo en caché unos 5 minutos: el aviso puede tardar eso en aparecer.
