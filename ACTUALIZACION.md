# Actualización de Jeopardy
1. Haz copia de seguridad del estado de la partida y del repositorio. No actualices durante una partida.
2. En Supabase > SQL Editor > New query, ejecuta todo supabase.sql. Conserva tablas, usuario y preguntas existentes.
3. En GitHub reemplaza src/main.tsx y src/style.css y supabase.sql con los de este paquete. Vercel recompila automáticamente.
4. En Admin, configura categorías (2–6 activas, cinco preguntas cada una). Guarda antes de compartir. Introduce códigos nuevos si no están disponibles; se conservan en sessionStorage de esa pestaña para compartir, no se recuperan del servidor. Cambiar códigos invalida las sesiones de participantes. SMS abre el cliente local si está disponible; copiar enlace funciona como alternativa. El enlace contiene el código en el fragmento: compartir únicamente con su destinataria.
5. Prueba las seis conexiones, las restricciones, los puntos y la TV antes del evento.

Limitaciones: seis participantes fijas; no incluye catálogo de partidas ni historial persistente nuevo. No se ha ejecutado compilación ni prueba contra Supabase en este entorno.
