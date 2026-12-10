# Cómo publicar actualizaciones de Nexus en GitHub

Nexus mira el **último Release** de tu repositorio de GitHub. Si su versión es mayor que la instalada,
te avisa y, con un clic, descarga el instalador, cierra Nexus, se actualiza y vuelve a abrirse.
Tus datos (historial, ajustes, claves) no se tocan.

## Una sola vez: crear el repositorio

1. Entra en github.com (crea una cuenta si no tienes) y pulsa **New repository**.
2. Nombre: `nexus`. Elige:
   - **Public**: no hace falta nada más.
   - **Private**: necesitas un token (ver abajo).
3. En Nexus: **Ajustes → General → Actualizaciones**, escribe `tuusuario/nexus`.

### Solo si el repositorio es privado: token
1. GitHub → foto de perfil → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. *Repository access*: **Only select repositories** → `nexus`.
3. *Permissions → Repository permissions → Contents*: **Read-only**.
4. Copia el token y pégalo en **Ajustes → General → Actualizaciones → Token**. Se guarda cifrado en tu PC.

## Cada versión nueva

1. Sube el número en `core/version.py` (por ejemplo `VERSION = "1.2.0"`).
   El instalador toma el número de ahí automáticamente.
2. Genera el instalador: `makensis installer\nexus.nsi` → crea `installer\NexusSetup.exe`.
   (O usa el `NexusSetup.exe` que te pase Claude.)
3. En GitHub, en tu repositorio: **Releases → Draft a new release**.
   - *Tag*: `v1.2.0` (el mismo número que en `version.py`, con una `v` delante).
   - *Título* y *descripción*: lo que ha cambiado (Nexus lo muestra en el aviso).
   - Arrastra **NexusSetup.exe** a *Attach binaries* (también vale `NexusSetup.zip`).
   - **Publish release**.
4. Listo. Nexus lo detecta al arrancar (y cada 6 horas), o al instante si pulsas **Buscar ahora**
   o le dices "busca actualizaciones". Para instalar: botón **Actualizar**, el aviso del chat,
   o "instala la actualización".

## Forma alternativa (la que usa Claude): archivos en el repositorio

Si no hay ningún Release, Nexus mira el archivo `version.json` de la raíz del repositorio:

```json
{"version": "1.2.0", "notes": "Qué ha cambiado", "file": "NexusSetup.exe"}
```

y descarga el `NexusSetup.exe` que está al lado. Para publicar una versión basta con subir esos dos archivos.

Opcional: puedes subir también el código al repositorio, pero no hace falta; Nexus solo usa el Release.
