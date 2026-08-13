# Política de Seguridad - Vencia

Este documento describe la política de seguridad y los estándares de privacidad y protección de datos aplicados en **Vencia**.

---

## 🔒 Privacidad y Almacenamiento Local (Local-First)

Vencia está diseñado bajo el principio de **local-first** y **privacidad por diseño**:
- **Sin base de datos en la nube**: Todos los datos de clientes, proveedores, facturas y presupuestos se persisten localmente en una base de datos SQLite (`data/vencia.db`); los documentos originales se guardan en `uploads/`, en tu propio dispositivo.
- **Sin transmisión de datos OCR**: El procesamiento de imágenes y lectura de PDFs por OCR (Tesseract.js y pdf-parse) se realiza en su totalidad en el entorno local del servidor Express de tu máquina, con el modelo de idioma español incluido en el paquete (`tessdata/`). **Ningún documento ni dato extraído se envía a servidores externos.**
- **Sin recursos de terceros**: La interfaz no carga scripts, fuentes ni estilos desde internet (Chart.js y la tipografía Inter van incluidos en `public/vendor/` y `public/fonts/`), y una Content-Security-Policy restringe todo recurso al propio origen.
- **Solo accesible desde tu equipo**: El servidor escucha únicamente en `127.0.0.1` por defecto (configurable con la variable de entorno `HOST` para despliegues en contenedor).
- **Exportación controlada**: La exportación de datos a formato CSV/JSON es puramente local y bajo demanda del usuario, con protección frente a inyección de fórmulas en hojas de cálculo.
- **Verificación de origen**: el servidor rechaza cualquier petición que no venga de la propia página de la aplicación (comprobando `Sec-Fetch-Site` y `Origin` contra `Host`). Sin esto, cualquier pestaña abierta en el navegador podría enviarle peticiones a la aplicación mientras está en marcha, porque las peticiones de tipo formulario no pasan por la comprobación previa de CORS del navegador.

### La única conexión a internet: comprobar actualizaciones

Al arrancar, y cada seis horas mientras esté abierta, la aplicación consulta el repositorio público de descargas en GitHub para saber si hay una versión nueva. **En esa consulta no se envía ningún dato del usuario ni de sus facturas**: solo se pide un archivo público con el número de la última versión.

Sobre el modelo de confianza de ese canal, dicho sin adornos:
- La descarga se verifica por `sha512` contra el `latest.yml` publicado, y las versiones anteriores a la instalada están deshabilitadas, así que no se puede forzar una vuelta atrás a una versión vulnerable publicando un release antiguo.
- **No hay firma de código.** La confianza es TLS + GitHub: quien pudiera publicar en el repositorio de releases podría distribuir código a los usuarios. Por eso la cuenta que publica tiene verificación en dos pasos. Es el mismo modelo de confianza que descargar el instalador a mano desde la web, solo que automatizado.

---

## 🐛 Reportar una Vulnerabilidad

Si encuentras un problema de seguridad en Vencia, repórtalo de forma privada usando la función **"Report a vulnerability"** de GitHub, disponible en el repositorio público del proyecto:

👉 [github.com/alvaro25mm/vencia-releases/security/advisories/new](https://github.com/alvaro25mm/vencia-releases/security/advisories/new)

Esto abre un borrador de aviso de seguridad privado, visible solo para ti y para quien lo reporta, hasta que se publique de forma coordinada una vez resuelto. No uses un Issue público para esto — los Issues son para bugs generales y peticiones de funcionalidad, no para vulnerabilidades sin parchear.

---