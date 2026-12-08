# Manual de Instalación y Ejecución

Este repositorio contiene el paquete del proyecto (`jueves_pruebas.tar.gz`) junto con la guía para levantarlo en entorno local.

## Ejecución paso a paso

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

...
