<p align="right"><a href="README.md" lang="en">English</a> · <strong>Español</strong></p>

<p align="center"><img src="public/icons/icon-192.png" width="92" alt="Mancuerna de GYM-YJMG"></p>
<h1 align="center">GYM-YJMG</h1>
<p align="center">Rutinas, registro de series y seguimiento del entrenamiento en casa</p>
<p align="center"><strong>Versión web en producción y en desarrollo activo</strong></p>
<p align="center"><a href="https://gym-casa-app.vercel.app/dashboard">Abrir el panel</a> · <a href="#una-sesión-de-principio-a-fin">Recorrido</a> · <a href="#moongym-para-android">Android</a> · <a href="#ejecución-local">Ejecución local</a></p>

Empecé esta aplicación para organizar mis rutinas en casa y compartirlas con mi familia. Durante el entrenamiento quería consultar cuánto peso había usado la última vez, anotar las repeticiones y volver del descanso sin perder el punto en el que iba. Para ver tu panel de entrenamiento, inicia sesión.

<p align="center">
  <a href="docs/images/routines.png"><img src="docs/images/routines.png" width="31%" alt="Rutina Fuerza con los días asignados y cuatro ejercicios para el lunes"></a>
  <a href="docs/images/session.png"><img src="docs/images/session.png" width="31%" alt="Registro de sentadillas con dos series completadas y una pendiente"></a>
  <a href="docs/images/dashboard.png"><img src="docs/images/dashboard.png" width="31%" alt="Panel de sesiones, tiempo activo y carga semanal"></a>
</p>

<p align="center"><em>Vistas de la aplicación web en un teléfono. Las capturas usan datos ficticios.</em></p>

## Una sesión de principio a fin

En **Rutinas** se eligen los días y se ordenan los ejercicios. Cada uno puede tener series de calentamiento, un rango de repeticiones o una duración, descansos y notas. Para compartir el plan, la aplicación genera un [enlace o código QR](src/features/routines/components/ShareRoutineModal.tsx) con una copia de la rutina. También permite [descargarla en Markdown](src/services/routines.export.service.ts).

En **Entrenar**, la segunda captura muestra dos series de sentadillas con 10 kg. En la primera se registraron 12 repeticiones y en la segunda, 10. Si en la tercera se anotan 9 repeticiones con el mismo peso y una repetición en reserva (RIR 1), las tres series suman **310 kg de volumen**.

[![Tercera serie de 10 kg y 9 repeticiones. La web actualiza la copia local, envía la serie a Supabase y suma el volumen al cerrar la sesión.](docs/images/set-es.svg)](docs/images/set-es.svg)

En **Inicio** se pueden consultar las sesiones, el tiempo activo, los cambios de volumen y la constancia de los últimos 28 días. El [historial](src/features/dashboard/components/HistoryScreen.tsx) permite volver a una sesión concreta y los [registros personales](src/features/dashboard/components/RecordsScreen.tsx) ayudan a comparar el desempeño por ejercicio.

## Qué pasa si se recarga la página

En el teléfono, cambiar de aplicación durante un descanso puede hacer que el navegador vuelva a cargar la pestaña. La web guarda por separado los datos de la sesión y la hora a la que termina el descanso.

| Momento | Comportamiento de la web |
| --- | --- |
| Al editar una serie | Al salir del campo, el [autoguardado](src/features/session/hooks/useSetAutoSave.ts) actualiza el estado local. Si hay peso o repeticiones, envía los datos a Supabase. |
| Al completar o corregir la serie | El [servicio de sesiones](src/services/sessions.service.ts) identifica la fila por el ejercicio de la sesión y el número de serie. Así puede actualizar la misma fila. |
| Al volver a la pestaña | [Zustand](src/stores/sessionStore.ts) recupera la sesión del almacenamiento del navegador. El [temporizador](src/features/session/hooks/useTimerPersistence.ts) calcula cuánto falta a partir de la hora de finalización. |
| Al finalizar | El [cierre de sesión](src/features/session/hooks/useActiveSession.ts) reúne las series registradas, vuelve a enviarlas y calcula la duración y el volumen. |

La [aplicación](src/App.tsx) descarta las sesiones activas iniciadas hace más de seis horas. La recuperación depende de que el navegador conserve los datos locales. El guardado remoto requiere conexión.

## MoonGym para Android

La versión nativa **MoonGym está en desarrollo**. Tiene una interfaz en Kotlin y Jetpack Compose y utiliza Room para guardar datos en el teléfono. Aún no se ha publicado para descarga. El enlace de la portada abre la versión web.

Cuando se publique el repositorio de Android, las dos guías se enlazarán entre sí.

## Ejecución local

La web usa React 19, TypeScript, Vite, Zustand y Supabase. Para trabajar con el código necesitas Git, Node.js 22.12 o posterior y npm.

```sh
git clone https://github.com/YeisonMunoz69/Gym-casa-app.git
cd Gym-casa-app
npm ci
```

Crea `.env.local` en la raíz con la URL de tu proyecto de desarrollo y su clave pública de cliente.

```dotenv
VITE_SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=
```

La aplicación necesita autenticación por correo y contraseña y un **esquema de Supabase compatible**. Las [migraciones disponibles](supabase/migrations/) amplían una base existente y presuponen tablas como `routines`, `exercises_catalog`, `sessions` y `session_sets`. El [panel de actividad](supabase/rpc_dashboard.sql) también consulta la función `get_dashboard_stats`. Una base vacía requiere el esquema inicial y las políticas de acceso correspondientes.

```sh
npm run dev
```

Para comprobar TypeScript y generar la versión web de producción, ejecuta `npm run build`. Para revisar una sesión de prueba, registra dos series, recarga la pestaña y comprueba el peso y las repeticiones antes de completar la tercera.

## Autor

[Yeison Javier Muñoz Gómez](https://github.com/YeisonMunoz69)
