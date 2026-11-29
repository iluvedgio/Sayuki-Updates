# Preguntas frecuentes 💜

## ¿Este repositorio contiene el código de Sayuki?

No. Aquí publicamos novedades, guías y reportes.
El repositorio no conecta ni inicia el bot.

## ¿Dónde veo las actualizaciones?

En [Releases](https://github.com/iluvedgio/Sayuki-Updates/releases).

También puedes usar `/urepositorio` o escribir
tu prefijo seguido de `repositorio`.

## ¿Cuál es el prefijo?

Puede ser distinto en cada servidor.

Pregúntale al equipo o revísalo en
**Administración del panel → Ajustes del servidor**.

Si el prefijo es `¿`, puedes escribir `¿help`.
Los comandos slash se utilizan escribiendo `/` en Discord.

## ¿Por qué no responde a comandos de texto?

Comprueba el prefijo y que Sayuki pueda ver
y escribir en ese canal.

Prueba `/uayuda`. Si los comandos slash funcionan
pero los de texto no, avisa al equipo para que revise
la configuración del bot.

## ¿Quién puede entrar al dashboard?

El propietario, los administradores y los miembros
autorizados mediante roles o IDs.

La lista aparece en Introducción.
Sus permisos se administran desde **Acceso al dashboard**.

Algunas configuraciones siguen reservadas a administradores.

## ¿Por qué no aparece mi servidor?

Sayuki debe estar dentro y tú debes tener acceso.

Si acabas de entrar o te dieron permisos nuevos,
cierra sesión en el dashboard y vuelve a entrar.

[Guía del dashboard](guias/dashboard.md)

## ¿Guardar publica un mensaje?

No necesariamente.

Guardar conserva los ajustes.
Los botones de enviar, prueba o aplicar son los que
publican o modifican contenido en Discord.

Revisa siempre el servidor y el canal seleccionados.

## ¿Cambiar el tema afecta a todo el servidor?

No. El tema es una preferencia de tu navegador.

Se recuerda al recargar y se comparte entre la portada
y el dashboard del mismo dominio.

## ¿Cómo registro mi cumpleaños?

Escribe tu fecha en el canal de registro configurado.

Por ejemplo: `25/11` o `25 de noviembre`.

Sayuki reacciona con ✅ si la guarda
o ❌ si reconoce una fecha inválida.

También puedes usar `/ucumple poner`.

## ¿Cómo cambio o elimino mi cumpleaños?

Escribe otra fecha para reemplazarlo.

Para eliminarlo, borra tu último mensaje de registro
o usa `/ucumple quitar`.

Borrar un mensaje antiguo no elimina una fecha
que hayas registrado después.

Los registros anteriores a esta función deben enviarse
otra vez para vincularlos a un mensaje.
Los borrados mientras Sayuki está desconectada no se detectan.

[Guía de cumpleaños](guias/cumpleanos.md)

## ¿Por qué no aparece la reacción de cumpleaños?

Comprueba que escribiste en el canal correcto.

Sayuki necesita Añadir reacciones y Leer historial de mensajes.
La fecha puede haberse guardado aunque la reacción falle:
compruébalo con `/ucumple ver`.

## ¿Qué zona horaria usan las felicitaciones?

La configurada para el servidor.
Puedes consultarla con `/ucumple ver`.

Puede ser diferente de la hora de tu teléfono.
El 29 de febrero solo se celebra en años bisiestos.

## ¿La prueba de cumpleaños registra mi fecha?

No. Solo publica un embed de prueba con tu perfil
y los ajustes actuales del formulario.

No registra fechas, no asigna roles ni guarda configuración.
Solo administradores pueden enviarla.

## ¿Por qué no funciona un autorol?

Comprueba que el rol esté debajo del de Sayuki,
sea editable y no tenga permisos administrativos o de moderación.

Revisa Administrar roles y los permisos del canal.
Después de guardar, pulsa **Aplicar al mensaje**.

En modo botones, el mensaje debe haberlo enviado Sayuki.

[Guía de autoroles](guias/autoroles.md)

## ¿Puedo usar emojis de otro servidor?

Sayuki debe tener acceso al emoji y permiso
para usar emojis externos en ese canal.

Si el nombre no lo identifica correctamente,
utiliza el formato completo con su ID.

## ¿Por qué el GIF de bienvenida no se mueve?

El modo tarjeta genera un PNG fijo.

Para conservar la animación, utiliza el modo embed
con un enlace directo al GIF.

[Guía de bienvenidas](guias/bienvenidas-y-embeds.md)

## ¿Por qué no puedo banear o dar timeout?

Revisa tus permisos, los roles autorizados
y la jerarquía de Sayuki y del usuario.

Discord impone restricciones que el bot no puede saltarse.

[Guía de moderación](guias/moderacion.md)

## ¿Qué significa b-1 al banear?

Solicita borrar el último día de mensajes.

El número representa días, hasta un máximo de 7.
`b-0` o no indicar la opción conserva los mensajes.

## ¿Por qué una canción tarda o no reproduce?

Puede depender de la disponibilidad de la fuente
y de la conexión.

Si se repite, indica qué canción buscaste,
cuánto tardó y si ocurrió con otras canciones.
No adjuntes cookies ni archivos de sesión.

## ¿Dónde reporto un error?

En [Issues → New issue](https://github.com/iluvedgio/Sayuki-Updates/issues/new/choose).

Explica los pasos, qué ocurrió y qué esperabas.
Añade capturas si ayudan, ocultando información privada.

Para dudas de configuración, entra al
[servidor de soporte](https://discord.gg/hT7K5wfvP).

[Volver al inicio](README.md) · [Ver las guías](guias/README.md)
