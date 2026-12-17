# Baby Derby Web 1.0

Juego de carreras de gateo para 8–24 participantes por sala, desde cualquier navegador. No requiere Python, ni que los invitados estén en la misma red. La práctica individual funciona sin servidor.

## Publicar sin instalar programas (GitHub + Render)
1. Descomprime el ZIP y entra a https://github.com/new. Crea un repositorio (puede ser privado). No incluyas claves ni datos personales.
2. Desde el repositorio, selecciona Add file > Upload files y sube los cinco archivos de aplicación: `index.html`, `engine.js`, `server.js`, `package.json`, `render.yaml`. Confirma el cambio (Commit changes).
3. En https://dashboard.render.com/ crea un Web Service y conecta el repositorio de GitHub. Runtime: Node. Build command: `npm install`. Start command: `npm start`. Selecciona Free si está disponible o el plan de tu elección. Health check: `/health`. Alternativamente usa el Blueprint del archivo render.yaml.
4. Al terminar el despliegue, abre el enlace HTTPS `onrender.com` que te asigne Render. Crea una sala, personaliza el evento, elige 8–24 carriles y 45–90 segundos. Copia el enlace o muestra el QR de acceso. El botón Compartir pantalla de pista proporciona un enlace de solo visualización para abrir en otro dispositivo o televisor. El anfitrión conserva el control de la carrera en su propio dispositivo.
5. Prueba con varios celulares antes del evento. Los planes gratuitos pueden suspender el servidor tras 15 minutos sin tráfico; al reactivarse se pierde la sala en memoria. Abre la aplicación antes del evento, y crea la sala cuando estés listo. Un reinicio o redeploy también elimina salas y resultados. No uses el enlace de anfitrión para compartir credenciales.

## Mecánica
Desliza desde la pelota hacia arriba. Un deslizamiento corto/medio determina la distancia, y la inclinación determina el destino. Agujero grande +4, mediano +6, pequeño +9. Un error da 0. El primer bebé en llegar a 100 gana; al vencer el tiempo gana la mejor puntuación (puede haber empate). El botón Nueva ronda conserva a los participantes y sus resultados acumulados; Vaciar sala los elimina. Puedes añadir cinco bots en la sala de espera para probar. Activa el sonido desde el botón correspondiente.

## Alcance técnico
Servidor Node.js 20+ con qrcode para generar QR localmente; no requiere base de datos. Salas temporales, claves aleatorias de anfitrión y jugador, comprobación de fase, intervalo de lanzamiento y puntaje en servidor. Actualización de estado cada 500 ms. No es un sistema antifraude competitivo profesional. La persistencia no está implementada. Se probó el API local con 24 inscripciones y 24 lanzamientos concurrentes, control de anfitrión y reinicio. La instalación del paquete de QR no pudo verificarse sin conexión al registro npm; el enlace y el código de sala son alternativas. No se ha desplegado ni probado en teléfonos físicos.
