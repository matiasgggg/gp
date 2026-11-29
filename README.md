# Gran Premio de Rosario

Juego de carreras multijugador para el navegador: hasta 10 pilotos a la vez, sesiones de 10 minutos que se repiten solas, ranking compartido y récord histórico permanente. Cada piloto recibe un color de auto distinto automáticamente.

## Archivos

- `index.html`: el juego completo.
- `firebase-config.js`: la configuración de tu proyecto de Firebase. Es el único archivo que tenés que editar.
- `database.rules.json`: las reglas de seguridad de la base. Se pegan en la consola de Firebase; no hace falta que estén en el repositorio.

## Cómo funcionan las sesiones

Las sesiones salen del reloj del servidor de Firebase: cada 10 minutos y 20 segundos empieza una nueva para todos (10:00 de carrera y 0:20 de podio). Nadie tiene que iniciarlas y no hace falta ningún servidor encendido. Si entrás durante el podio, esperás en la grilla y arrancás con la sesión siguiente.

## Puesta en marcha

1. Crear un proyecto en Firebase, activar Authentication con el método Anónimo y crear una Realtime Database en modo bloqueado.
2. Pegar el contenido de `database.rules.json` en la pestaña Reglas de la base y publicar.
3. Registrar una app web en el proyecto y copiar los valores de `firebaseConfig` en `firebase-config.js` (incluido `databaseURL`).
4. Subir `index.html` y `firebase-config.js` a la raíz del repositorio y activar GitHub Pages.
5. En Authentication, agregar `tu-usuario.github.io` a los dominios autorizados.

Si falta la configuración o la conexión falla, el juego avisa en la pantalla de inicio y funciona en modo de un solo jugador.

## Mantenimiento

- Los tiempos se guardan en `t/7/sessions/<sesión>/<jugador>` y los récords personales en `t/7/records/<jugador>`; el mejor de todos es el récord histórico que se ve arriba del ranking y no se borra entre sesiones. Se pueden borrar desde la consola de Firebase (pestaña Datos).
- El peralte de las curvas 1, 2 y la última se activa con `BANKING_ON` dentro de `index.html` (buscá esa palabra). En `true` la pista es peraltada y usa los tiempos de la versión 7; en `false` vuelve a ser plana y usa los de la versión 6.
- El número después de `t/` es la versión del trazado: cuando cambia la pista, los tiempos viejos quedan guardados pero el juego ya no los muestra.
- El consumo se ve en Realtime Database, pestaña Uso.
