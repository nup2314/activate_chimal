# Activate + Chimal

Aplicación web en **Flask** para moverte a tu ritmo: reto diario por edad y objetivo, deportes,
pasos, estadísticas, clasificación, avatar y un módulo de personal para publicar novedades.
Reescritura completa a partir del manual del proyecto y de la *Lista general de funciones*.

## Ejecutar en tu computadora (VS Code)

```bash
python -m venv venv
venv\Scripts\activate          # Windows      ·  source venv/bin/activate  (Mac/Linux)
pip install -r requirements.txt
copy .env.example .env         # (cp en Mac/Linux) y cambia SECRET_KEY
python run.py                  # http://127.0.0.1:5000
```

Sin `DATABASE_URL` usa SQLite (`instance/activate_chimal.db`). Las tablas se crean solas.

### Comandos útiles
```bash
flask --app run crear-personal maria     # crea una cuenta del personal (pide contraseña)
flask --app run cargar-demo              # 3 novedades de ejemplo
flask --app run desactivar-personal maria
pytest -q                                # pruebas
```
El módulo de personal está en `/personal/acceso`.

## Estructura

```
run.py  Procfile  requirements.txt  .env.example
app/
  __init__.py      create_app(), errores, filtros, comandos flask
  config.py        SECRET_KEY, DATABASE_URL, reglas (meta 6,000 pasos, código 15 min…)
  models.py        Usuario, Actividad, Paso, ProgresoReto, RetoDia, CodigoRecuperacion,
                   Avatar, Novedad, Personal, Mensaje
  catalogo.py      deportes, objetivos, ejercicios, 7 grupos de edad, prevención, tutorial
  servicios.py     reto diario, pasos, rachas, estadísticas, historial, clasificación
  avatar_svg.py    dibujo del avatar por capas (SVG)
  auth/ perfil/ actividad/ seguimiento/ comunidad/ avatar/ info/ personal/ main/   (Blueprints)
  templates/  static/
tests/
```

## Las 21 funciones y dónde están

| # | Función | Ruta | Código |
|---|---|---|---|
| 1 | Registro | `/cuenta/registro` | `auth/routes.py` |
| 2 | Inicio y cierre de sesión | `/cuenta/entrar`, `/cuenta/salir` | `auth/routes.py` |
| 3 | Recuperación (código 6 dígitos, 15 min, correo SMTP) | `/cuenta/recuperar` | `auth/routes.py`, `utils.enviar_correo` |
| 4 | Perfil: ver, editar, eliminar cuenta | `/perfil/` | `perfil/routes.py` |
| 5 | Deportes (6) | `/deportes` | `actividad/routes.py`, `catalogo.DEPORTES` |
| 6 | Objetivos + ejercicios por 7 grupos de edad | `/objetivos` | `catalogo.py` |
| 7 | Reto diario (repeticiones acumulables) | `/reto` | `servicios.reto_del_dia` |
| 8 | Registrar actividades | `/actividades/nueva` | `actividad/routes.py` |
| 9 | Pasos (meta 6,000) | `/pasos` | `servicios.guardar_pasos` |
| 10 | Mi progreso (estadísticas y rachas) | `/estadisticas` | `servicios.resumen` |
| 11 | Historial | `/historial` | `servicios.historial` |
| 12 | Novedades deportivas | `/novedades` | `comunidad/routes.py` |
| 13 | Clasificación | `/clasificacion` | `servicios.clasificacion` |
| 14 | Avatar: un astro del sistema solar (planeta, anillos, lunas, atmósfera...) en la BD | `/avatar/` | `avatar/routes.py`, `avatar_svg.py` |
| 15 | Prevención de adicciones | `/prevencion` | `info/routes.py` |
| 16 | Contacto | `/contacto` | `info/routes.py` |
| 17 | Tutorial | `/tutorial` | `info/routes.py` |
| 18 | Navegación (barra inferior + menú) | todas | `templates/base.html` |
| 19 | Acceso exclusivo del personal | `/personal/acceso` | `personal/routes.py` |
| 20 | Administrar novedades (crear, editar, publicar, archivar, eliminar) | `/personal/novedades` | `personal/routes.py` |
| 21 | Administración general de contenido (panel + mensajes) | `/personal/` | `personal/routes.py` |

### Mejoras futuras (ya incluidas)
1. **Contador automático de pasos** con el acelerómetro: beta en `/pasos` (estimación; solo funciona con la página abierta).
2. **Envío real de códigos**: SMTP con `MAIL_*`. Sin correo configurado, en modo debug el código aparece en pantalla.
3. **Límite de intentos de inicio de sesión**: 5 fallos = bloqueo de 15 minutos.
4. **Avatar completo en la BD**: tabla `avatares` y dibujo SVG generado en el servidor.

## Puntos de diseño
- **Racha**: un día cuenta si registras actividad, llegas a 6,000 pasos o completas el reto.
- **Puntos de clasificación**: 1 por minuto, 1 por cada 100 pasos, 30 por reto completado.
- **Reto**: meta de cada ejercicio = base del objetivo × factor del grupo de edad × factor de frecuencia de ejercicio.
- **Seguridad**: CSRF en todos los formularios, contraseñas con hash, cookies `HttpOnly/SameSite`, redirecciones solo internas, salida solo por POST.
ue la receta sea válida.
