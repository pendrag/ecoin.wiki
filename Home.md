Welcome to the ecoin wiki!

Tipos de usuarios:

- Participantes
- Controladores
- Administradores

## Requisitos funcionalidades

### Participantes

1. El usuario se puede dar de alta (si no tiene cuenta en la UJA)
2. El usuario puede iniciar sesión con cuenta UJA o externa (ésta última si se ha dado previamente de alta). Datos: email, DNI, nombre y apellidos, género, fecha de nacimiento, colectivo (PDI, PAS, estudiante, egresado y otros)
3. El usuario puede borrar cuenta
4. El usuario puede apuntarse a un evento
5. El usuario debe completar la evaluación del evento para recibir fianza o bonificación en su caso
6. El usuario puede buscar eventos
7. El usuario puede ver los eventos a los que está suscrito

### Controlador

1. Como un usuario normal, pero que pueda acceder a la lista de participantes de un evento y marcar asistencia

### Administradores

1. El administrador es como un usuario más, pero debe haber mínimo uno
2. El administrador puede realizar operaciones CRUD sobre usuarios y eventos
3. El administrador, al añadir un evento, pasa el enlace al ICS del evento
4. El administrador puede ver informes generales, por usuario y por evento
5. El informe general da entre unas fechas dadas el número de eventos, el número de participantes y la valoración media
6. El informe por actividad da el listado de participantes, y el resumen de valoración
7. El informe por usuario da el listado de eventos y si ha asistido o no, etc.
8. El administrador debe validar las altas externas UJA

### Eventos

1. Título, fecha inicio, fecha fin, inicio inscripción, fin inscripción, lugar, modalidad pago (fianza, bonificación o pago), nº plazas
2. Puede sumarme a aquellos eventos que tengan la inscripción abierta y si están completo paso a reserva. 
3. Puedo darme de baja hasta 24h antes del fin de inscripción y mi plaza la ocupa el siguiente en reserva.
4. Si paso de reserva a plaza recibo una notificación por email/web
5. Tenemos dos listas de reserva: una de los que entran con fianza y otros sin fianza. Las plazas libres se cubren primero con la reserva con fianza y, si esta se agota, con la reserva sin fianza. Así, actividades con poca participación sirven para ganar puntos/créditos
6. En cada evento podemos definir un orden de prioridad por colectivo, de forma que cada lista (admitidos, y listas de reserva) estarían también ordenadas, primero según el orden de colectivo del evento (si lo hubiera) y luego por fecha/hora de inscripción.

