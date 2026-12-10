# Conectar Google Calendar con Nexus (una sola vez, ~5 minutos)

Nexus usa tu propio acceso de Google (gratis), así no depende de nadie y solo tú tienes la llave.

1. Entra en **https://console.cloud.google.com/** con tu cuenta de Google.
2. Arriba, **Seleccionar proyecto → Proyecto nuevo** → nombre `Nexus` → Crear.
3. Menú **APIs y servicios → Biblioteca** → busca **Google Calendar API** → **Habilitar**.
4. **APIs y servicios → Pantalla de consentimiento de OAuth** (o «Google Auth Platform»):
   - Tipo de usuario: **Externo** → nombre de la app `Nexus`, tu correo en los dos campos → Guardar.
   - En **Público / Usuarios de prueba** añade tu propio correo.
   - Recomendado: pulsa **Publicar app** (pasa a «En producción»). Si la dejas «En pruebas», Google caduca
     la sesión cada 7 días y tendrías que volver a pulsar «Conectar». Al entrar verás «Google no ha verificado
     esta app»: es tu propia app, pulsa *Configuración avanzada → Ir a Nexus*.
5. **APIs y servicios → Credenciales → Crear credenciales → ID de cliente de OAuth**:
   - Tipo de aplicación: **App de escritorio** → nombre `Nexus` → Crear.
   - Copia el **ID de cliente** y el **Secreto de cliente**.
6. En Nexus: **Ajustes → General → Google Calendar** → pega los dos → **Conectar**.
   Se abre el navegador: elige tu cuenta y acepta. Listo.

## Alternativa rápida (solo leer, sin crear eventos)
Google Calendar (web) → ⚙️ Configuración → tu calendario → **Dirección secreta en formato iCal** → cópiala y
pégala en *Ajustes → General → Google Calendar → «O solo leer con el enlace iCal»*.
Lo que apuntes desde Nexus irá entonces a la agenda propia de Nexus.

## Qué puedes decirle
- «¿Qué tengo mañana?», «¿qué tengo esta semana?», «¿cuál es mi próxima cita?»
- «Apunta dentista el jueves a las 5», «añade al calendario cena con Laura el sábado a las 9 de la noche»
- «Recuérdame llamar a mamá a las 6» (aviso en la píldora, en voz alta y en el iPhone)
- «Borra la cita del dentista»
