# Manual de Instalación y Ejecución

Este repositorio contiene el paquete del proyecto (`jueves_pruebas.tar.gz`) junto con la guía para levantarlo en entorno local.

## Ejecución paso a paso desde Windows

### 1. Descomprimir el paquete

**Linux:**
```bash
tar -xzf jueves_pruebas.tar.gz
```

**Windows (PowerShell, Windows 10+ trae tar):**
```powershell
tar -xzf jueves_pruebas.tar.gz
```

### 2. Verificar el contenido e ingresar al directorio de trabajo

Una vez descargado y descomprimido el paquete, se muestra su contenido:

<img width="1129" height="435" alt="image" src="https://github.com/user-attachments/assets/d8bf7f13-2a3d-46d5-bd81-fd233678f831" />

Ingresa al directorio del proyecto utilizando el comando `cd`:
```bash
cd jueves_pruebas
```

*(Nota: Asegúrate de estar posicionado dentro de esta carpeta antes de continuar con los siguientes pasos).*

### 3. Levantar backend + base de datos
```bash
docker compose up -d
docker ps
```

<img width="1088" height="394" alt="image" src="https://github.com/user-attachments/assets/5672f5cd-6b28-4b85-8a48-df3bb511daa4" />

<img width="1103" height="492" alt="image" src="https://github.com/user-attachments/assets/0d5bc057-3c4e-4af6-a374-85ab237c9011" />

### 4. Levantar el frontend
```bash
cd app-usuarios
npm install
npx expo start -c --lan
```

<img width="1108" height="503" alt="image" src="https://github.com/user-attachments/assets/bd505235-4b2b-456c-ace4-c1fff101eb75" />

### 5. Ver el funcionamiento del sistema y detenerlo

Para verificar que los contenedores siguen corriendo:
```bash
docker ps
```
<img width="1098" height="455" alt="image" src="https://github.com/user-attachments/assets/7248a242-b690-4f94-a4ab-f953a9976fba" />

Para detener los contenedores (recuerda ejecutarlo posicionado en la raíz de `jueves_pruebas`):
```bash
docker compose down
```

### 6. Ver desde Linux

Descargado el contenido, verificacion, ver la ruta y listar el contenido:
```bash
pwd
ls -la
```
<img width="796" height="221" alt="image" src="https://github.com/user-attachments/assets/66f2b151-02f2-4e45-99b2-c39ef54d1171" />

### 7. Ejecutar los contenedores

Ejecutar el contendor y visualizar si esta ejecutandose:
```bash
docker compose up -d
docker ps
```
<img width="1645" height="526" alt="image" src="https://github.com/user-attachments/assets/500e05e7-2969-4814-b80d-ca0b159b8600" />

### 7. Ejecutar el front

Ejecutar el contendor y visualizar si esta ejecutandose:
```bash
cd /app-usuarios
npx expo start -c
```
- 
<img width="943" height="613" alt="image" src="https://github.com/user-attachments/assets/ae2fa1ef-08ec-42e9-97f0-8cbfdc11c84d" />

### 8. Ver el sistema ejecutandose

Ejecutar el contendor y visualizar si esta ejecutandose:
```bash
cd /app-usuarios
npx expo start -c
-w (abrira el navegador para visuizarse y escaneando el codigo QR )

```
- se recomienda tener instalo ExpoGo desde la PlayStore y escanee el codigo QR
-inicio de sesion

<img width="943" height="613" alt="image" src="https://github.com/user-attachments/assets/9e614f4e-5d39-42fb-b9a8-314432060225" />
-panel

<img width="871" height="969" alt="image" src="https://github.com/user-attachments/assets/1a4b2b51-507b-4396-9ab6-b1ef90042297" />

-bitacora
<img width="1133" height="970" alt="image" src="https://github.com/user-attachments/assets/4edcea12-6094-4df6-aafe-f42e933b8dc3" />

Desde el movil:

<img width="716" height="1600" alt="image" src="https://github.com/user-attachments/assets/0f0b914f-bd10-4b74-911d-977338a6ca1a" />
- panel
<img width="716" height="1600" alt="image" src="https://github.com/user-attachments/assets/cd5c2345-605c-43f5-a68c-4da1ad830543" />

...
