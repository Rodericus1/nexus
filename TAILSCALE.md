# Usar Nexus desde el iPhone fuera de casa (Tailscale)

Tailscale es gratis y crea una red privada solo entre **tus** dispositivos. Con él, el iPhone llega a Nexus desde
cualquier sitio (datos móviles, otra wifi) sin abrir puertos en el router. Además activa el botón del micrófono
y los avisos de la app del iPhone (necesitan HTTPS).

## En el PC
1. Instálalo: al instalar Nexus marca **«Tailscale»**, o en Nexus ve a **Ajustes → iPhone → Instalar Tailscale**
   (descarga el instalador oficial de tailscale.com).
2. Inicia sesión desde el icono de Tailscale junto al reloj (por ejemplo con tu cuenta de Google).

## En la web de Tailscale (una vez)
3. Entra en **login.tailscale.com → DNS** y activa **MagicDNS** y **HTTPS Certificates**.

## En el iPhone
4. Instala **Tailscale** desde la App Store, entra con la **misma cuenta** y acepta añadir la VPN.

## En Nexus
5. **Ajustes → iPhone**:
   - **Activar HTTPS**.
   - Activa **«El código QR usa Tailscale»**.
   - **Comprobar** y, si algo sale con ✗, **Arreglar**.
6. Con Tailscale encendido en el iPhone, escanea el código QR y en Safari: **Compartir → Añadir a pantalla de
   inicio** (si tenías un icono de Nexus antiguo, bórralo antes).

## Fuera de casa
Enciende Tailscale en el iPhone y abre Nexus. El PC tiene que estar **encendido y con Nexus abierto**: en Windows,
Configuración → Sistema → Energía → «Suspender»: **Nunca** (cuando esté enchufado). La pantalla sí puede apagarse.
