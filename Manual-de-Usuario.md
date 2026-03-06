
---

# 📘 Manual de Usuario



---

## 1. Introducción
Esta herramienta es un ecosistema de automatización diseñado para simplificar la **validación y extracción de datos fiscales (RIF)**. Combina la potencia de **n8n** para flujos de trabajo, una **API personalizada** en Python (FastAPI) para procesos complejos y **Mistral AI** para la resolución de captchas.

---

## 2. Estructura del Sistema
Para que el ecosistema funcione, los siguientes archivos y carpetas deben permanecer siempre juntos en la ruta `C:\n8n_hub`:

*   **`docker-compose.yml`**: El mapa que conecta la base de datos, Redis, n8n y la API.
*   **`.env`**: Archivo crítico que contiene las contraseñas y llaves maestras. **(No compartir)**.
*   **`gestionar_n8n.bat`**: Tu panel de control interactivo.
*   **`n8n_data/` y `postgres_data/`**: Carpetas donde se guardan físicamente tus flujos y la base de datos.
*   **`backups/`**: Carpeta donde se almacenan tus respaldos de seguridad.

---

## 3. Configuración de Seguridad (Primer paso)
Antes de encender el sistema por primera vez, es obligatorio configurar tus llaves de acceso:

1.  Abre el archivo **`.env`** con el Bloc de Notas.
2.  **Seguridad de n8n**: Busca `N8N_ENCRYPTION_KEY` y coloca una frase larga (ej: `mi_proyecto_seguro_2026`).
3.  **Seguridad de la API**: Busca `FASTAPI_API_KEY` y crea una clave (ej: `clave_acceso_api_123`). Esta llave la usarás dentro de n8n para conectar con la API.
4.  **Base de Datos**: Busca `SERVER_PASSWORD` y define la contraseña de la base de datos.
5.  Guarda y cierra el archivo.

> ⚠️ **Nota Importante:** No cambies la `N8N_ENCRYPTION_KEY` después de crear flujos o perderás el acceso a tus credenciales guardadas.

---

## 4. Puesta en Marcha
1.  Asegúrate de tener **Docker Desktop** abierto.
2.  Haz doble clic en el archivo **`gestionar_n8n.bat`**.
3.  Selecciona la **Opción 1: Iniciar Todo el Sistema**.
4.  Espera a que la consola muestre el mensaje `[OK] SERVICIOS ACTIVOS`.

---

## 5. Acceso al Ecosistema
El sistema corre localmente y puedes acceder a través de tu navegador (Chrome o Edge):

*   **Panel de Automatización (n8n):** [http://localhost:5678](http://localhost:5678)
    *   *Aquí creas y ejecutas los flujos de trabajo.*
*   **Documentación de la API (Swagger):** [http://localhost:8000/docs](http://localhost:8000/docs)
    *   *Aquí puedes probar manualmente los endpoints de validación y extracción.*

---

## 6. Modos de Trabajo

### A. Modo Individual (Uso Local)
Ideal para procesar datos pesados o realizar pruebas privadas. Usas toda la potencia de tu procesador.
*   **Acceso:** Siempre a través de `localhost`.

### B. Modo Colaborativo (Servidor Central)
Para flujos oficiales del equipo y consultas rápidas.
*   **Acceso:** `http://[IP_DEL_SERVIDOR]:5678`
*   **Ventaja:** No consume recursos de tu PC y el historial es compartido.

---

## 7. Guía Rápida de Uso (Procesar RIFs)
1.  **Ingesta:** Sube tu archivo Excel o envía un JSON al flujo de n8n.
2.  **Validación:** El sistema verificará matemáticamente si el RIF es posible.
3.  **Extracción:** Si el RIF es válido, el sistema consultará automáticamente al SENIAT.
4.  **OCR:** Si aparece un captcha, **Mistral AI** lo resolverá en segundos sin intervención humana.
5.  **Resultado:** Al finalizar, puedes consultar el estado del lote por su ID o descargar el archivo final procesado.

---

## 8. Mantenimiento y Buenas Prácticas

### Cierre Seguro
Antes de apagar tu computadora o servidor, usa siempre la **Opción 2: Detener Sistema** del menú `.bat`. Esto evita que la base de datos se corrompa.

### Copias de Seguridad (Backups)
Es obligatorio realizar un respaldo **una vez por semana**:
1.  Usa la **Opción 5: CREAR BACKUP TOTAL** del menú `.bat`.
2.  Esto creará una carpeta con la fecha y hora actual dentro de `backups/`.
3.  **Consejo:** Copia esa carpeta a la nube o a un disco externo.

### Historial de Datos
Por rendimiento y seguridad, el sistema está configurado para:
*   **n8n:** Borrar automáticamente el historial de ejecuciones mayor a 10 días.
*   **API:** Eliminar los datos de los lotes procesados a las **24 horas** de su creación. 
*   *Si necesitas guardar resultados a largo plazo, asegúrate de exportarlos a un Excel antes de que expire el tiempo.*

### Memoria y Rendimiento
El servidor tiene un tope configurado de **4GB de RAM**. Si notas lentitud:
1.  Usa la **Opción 3** del `.bat` para ver los logs.
2.  Verifica si hay demasiados flujos corriendo al mismo tiempo.

---
