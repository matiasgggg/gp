# Gran Premio de Rosario

Juego de carreras multijugador para el navegador: hasta 10 pilotos a la vez, sesiones de 5 minutos que se repiten solas y ranking compartido.

## Archivos

- `index.html`: el juego completo.
- `firebase-config.js`: la configuración de tu proyecto de Firebase. Es el único archivo que tenés que editar.
- `database.rules.json`: las reglas de seguridad de la base. Se pegan en la consola de Firebase; no hace falta que estén en el repositorio.

## Cómo funcionan las sesiones

Las sesiones salen del reloj del servidor de Firebase: cada 5 minutos y 20 segundos empieza una nueva para todos (5:00 de carrera y 0:20 de podio). Nadie tiene que iniciarlas y no hace falta ningún servidor encendido. Si entrás durante el podio, esperás en la grilla y arrancás con la sesión siguiente.

## Puesta en marcha

1. Crear un proyecto en Firebase, activar Authentication con el método Anónimo y crear una Realtime Database en modo bloqueado.
2. Pegar el contenido de `database.rules.json` en la pestaña Reglas de la base y publicar.
3. Registrar una app web en el proyecto y copiar los valores de `firebaseConfig` en `firebase-config.js` (incluido `databaseURL`).
4. Subir `index.html` y `firebase-config.js` a la raíz del repositorio y activar GitHub Pages.
5. En Authentication, agregar `tu-usuario.github.io` a los dominios autorizados.

Si falta la configuración o la conexión falla, el juego avisa en la pantalla de inicio y funciona en modo de un solo jugador.

## Mantenimiento

- Los tiempos se guardan en `t/2/sessions/<sesión>/<jugador>` y los récords personales en `t/2/records/<jugador>`. Se pueden borrar desde la consola de Firebase (pestaña Datos).
- El consumo se ve en Realtime Database, pestaña Uso.
