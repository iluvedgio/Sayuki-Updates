# Moderación y registros 🛡️

Sayuki incluye sanciones, advertencias, apelaciones
y registros para el equipo del servidor.

## Roles autorizados

Desde el dashboard puedes configurar por separado
los roles autorizados para banear y aplicar timeout.

Si no seleccionas roles, esas funciones quedan
reservadas a administradores.

Tener acceso al dashboard no concede automáticamente
permisos para aplicar sanciones.

## Jerarquía de Discord

Las acciones respetan los permisos y la posición de los roles.

Los moderadores autorizados no pueden aplicar ban o timeout
a otros miembros protegidos por ese sistema,
incluidos administradores y otros moderadores autorizados.

Los administradores pueden actuar dentro de los límites
que impone Discord.

Discord no permite aplicar timeout a miembros
con permiso de Administrador.

## Comandos de texto

Estos ejemplos suponen que el prefijo del servidor es `¿`.
Si utilizas otro, reemplázalo.

### Ban

`¿ban @usuario Motivo`

Banea al usuario sin solicitar borrado de mensajes.

`¿ban @usuario Spam b-1`

Banea y solicita borrar el último día de mensajes.

La opción de borrado admite:

- `b-0`: conservar los mensajes.
- `b-1`: borrar el último día.
- `b-2`: borrar los últimos dos días.
- Hasta `b-7`: borrar los últimos siete días.

No indicar esta opción conserva los mensajes.

### Quitar un ban

`¿unban ID_DEL_USUARIO`

Reemplaza `ID_DEL_USUARIO` por la ID real.

Quitar el ban permite que la persona vuelva mediante
una invitación; no la reincorpora automáticamente.

### Timeout

`¿timeout @usuario 30m Motivo`

Aplica un timeout de 30 minutos.

`¿untimeout @usuario`

Retira el timeout.

### Advertencia

`¿warn @usuario Motivo`

Registra una advertencia.

Las sanciones se ejecutan directamente.
Revisa el usuario, el motivo y las opciones antes de enviarlas.

También puedes utilizar comandos slash.
Consulta `/uayuda` para ver sus nombres y opciones.

## Advertencias y sanciones automáticas

En **Advertencias** puedes configurar cuántos warns
activan un timeout o un ban.

Los límites están desactivados inicialmente.

Los administradores pueden recibir advertencias,
pero esas advertencias no activan sanciones automáticas contra ellos.

Solo administradores pueden modificar los límites.

## Apelaciones

En **Bans y apelaciones** puedes configurar:

- El canal donde se reciben las apelaciones.
- El mensaje que se intenta enviar por MD al usuario baneado.
- Los roles autorizados para banear.

El aviso de ban se envía como embed
y puede mostrar el banner del servidor si existe.

Si el usuario tiene los MD cerrados,
el aviso puede no llegar.

El equipo puede consultar las apelaciones pendientes
y revisar cada caso.

## Kick y bloqueo de canales

Sayuki también incluye comandos para expulsar miembros
y bloquear o desbloquear la escritura en canales.

Consulta `/uayuda` para revisar sus opciones
y los permisos necesarios.

## Registro de moderación

Muestra acciones realizadas mediante Sayuki,
como advertencias y sanciones.

Configura su canal desde **Registro de moderación**.

## Logs del servidor

Registran eventos de Discord según las categorías activadas:
mensajes, miembros, roles, canales, voz y otros cambios.

Puedes seleccionar categorías, excluir canales
e ignorar eventos de bots.

La información sobre responsables depende
de lo que Discord proporcione y de los permisos de auditoría.
No todos los eventos permiten identificar a un responsable.

Si utilizas ambos registros en el mismo canal,
algunas acciones pueden aparecer en los dos.

## Límites de los registros

Los logs no reconstruyen eventos ocurridos
mientras Sayuki estaba desconectada.

El contenido anterior de un mensaje editado o eliminado
puede no estar disponible si no estaba en caché.

## Si una acción falla

Comprueba:

1. Tus permisos y roles autorizados.
2. Los permisos de Sayuki.
3. La jerarquía de los roles.
4. El canal seleccionado.

Si continúa fallando, abre un reporte e incluye
los pasos y el mensaje de error, sin datos privados.

[Volver a las guías](README.md)
