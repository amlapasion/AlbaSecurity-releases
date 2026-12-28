# Alba Security: versiones

Suite de seguridad gratuita que **complementa a Microsoft Defender** en Windows 10 y 11 de 64 bits. Está pensada para uso personal y familiar, sin cuentas, anuncios ni telemetría.

**[Descargar la última versión](https://github.com/amlapasion/AlbaSecurity-releases/releases/latest)**

## Antes de instalar

- Mantén activo Microsoft Defender. Alba no lo sustituye: da una segunda opinión justo después de que se guarde un archivo.
- El instalador no tiene un certificado comercial, así que Windows mostrará un aviso de SmartScreen. Descárgalo solo desde esta página y compara su SHA-256 con el de `SHA256SUMS.txt`:

```powershell
Get-FileHash .\AlbaSecurity-Setup-*.exe
```

- Pide permiso de administrador al pulsar Instalar. Se quita desde Aplicaciones de Windows.

## Actualizaciones

Alba busca aquí versiones nuevas y solo instala las firmadas con su propia clave. Si una falla, recupera la anterior. Se puede apagar en Configuración.

## Licencias

El instalador incluye ClamAV 1.5.5 (GPL-2.0), YARA-X (BSD-3-Clause), .NET (MIT) y otros componentes; sus textos están en la carpeta `licencias` del programa. Cada versión adjunta el código fuente de ClamAV y de `Alba.ScanHost`, que es GPL-2.0. El resto del código de Alba no es libre.

Las listas de amenazas se descargan en cada equipo desde sus autores, con sus propias condiciones. Phishing Army, que solo admite uso personal, viene apagada: puedes activarla en «Bases de datos».

Alba no garantiza detectar todas las amenazas. Haz copias de seguridad.
