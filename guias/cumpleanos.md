# Cumpleaños 🎂

Sayuki puede guardar las fechas de los miembros y felicitarlos
en el canal elegido por el equipo.

## Registrar tu cumpleaños

Escribe tu fecha en el canal de registro configurado para el servidor.

Ejemplos:

- `25/11`
- `25 de noviembre`
- `Mi cumpleaños es el 25 de noviembre`

El formato numérico es **día/mes**.

Sayuki reaccionará con:

- ✅ si guardó la fecha.
- ❌ si reconoce una fecha inválida, como `31/4`.

No enviará MD ni mensajes adicionales de confirmación.
Un mensaje que no parezca una fecha puede ignorarse sin reacción.

Solo se guarda día y mes, no el año ni la edad.
El mensaje que escribas sigue visible para quienes tengan acceso al canal.

## Cambiar o eliminar tu fecha

Para cambiarla, escribe otra fecha en el canal de registro.

Para eliminarla:

- Borra tu **último mensaje de registro**, o
- Usa `/ucumple quitar`.

Borrar un mensaje antiguo no elimina una fecha registrada después.

Si registraste tu fecha antes de que existiera esta función de borrado,
debes escribirla otra vez para vincularla a un mensaje.

Los mensajes borrados mientras Sayuki está desconectada no se detectan.

## Comandos disponibles

- `/ucumple poner`: registra tu día y mes.
- `/ucumple ver`: consulta tu fecha y la configuración del servidor.
- `/ucumple quitar`: elimina tu fecha.
- `/ucumple lista`: muestra los próximos cumpleaños registrados.

Registrar mediante comando sustituye el vínculo anterior
con un mensaje de texto.

## Configuración para administradores

Abre **Dashboard → Comunidad → Cumpleaños**.

1. Selecciona el **Canal de felicitaciones**.
2. Selecciona el **Canal para registrar fechas**.
3. Configura la zona horaria y la hora de felicitación.
4. Personaliza el mensaje, color e imagen o GIF.
5. Activa **Celebrar cumpleaños** y guarda.

Los canales de registro y felicitaciones pueden ser diferentes.

Dejar vacío el canal de registro desactiva el registro por texto.
El registro puede seguir funcionando aunque las felicitaciones estén apagadas.

### Variables del mensaje

- `{usuario}`: la persona que cumple años.
- `{servidor}`: el nombre del servidor.

### Rol temporal

Puedes elegir un rol para el día del cumpleaños.

Debe estar debajo del rol de Sayuki y no conceder permisos
administrativos o de moderación.

Sayuki retira los roles que ella haya añadido al terminar el día
en la zona configurada. Si alguien ya tenía ese rol, no lo retira
por esta función.

## Enviar una prueba

1. Selecciona el canal de felicitaciones.
2. Ajusta el texto, color e imagen.
3. Pulsa **Enviar prueba al canal**.

La prueba utiliza tu perfil y los valores actuales del formulario,
aunque todavía no los hayas guardado.

No registra cumpleaños, no asigna roles, no guarda la configuración
ni genera notificaciones por menciones.

Solo administradores pueden enviarla. Hay una espera de
15 segundos entre pruebas nuevas.

## Si algo no funciona

### No aparece la reacción

Revisa que estés en el canal correcto y que Sayuki tenga
**Añadir reacciones** y **Leer historial de mensajes**.

La fecha puede haberse guardado aunque falle la reacción.
Compruébalo con `/ucumple ver`.

### No aparece la felicitación

Comprueba la activación, tu fecha, la hora y la zona horaria del servidor.

El **29 de febrero** solo se celebra en años bisiestos.
Sayuki no recupera felicitaciones de días anteriores que pasara apagada.

[Volver a las guías](README.md)
