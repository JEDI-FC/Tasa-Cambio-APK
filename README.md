# Cambio Perú - App Móvil (Android/Capacitor)

<p align="center">
  <img src="app/src/main/res/mipmap-xxxhdpi/ic_launcher.png" width="100" alt="Logo Cambio Perú">
</p>

## 📌 Descripción del Proyecto
**Cambio Perú** es una aplicación móvil robusta diseñada para la gestión eficiente de datos en campo. Utiliza **Capacitor** como puente tecnológico para ofrecer una experiencia nativa fluida, permitiendo a los usuarios registrar, clasificar y analizar información crítica en tiempo real.

---

## 🚀 Funcionalidades Detalladas

### 1. Registro de Datos en Tiempo Real
*   **Captura Instantánea:** Formulario optimizado para el ingreso rápido de información.
*   **Geolocalización:** (Si aplica) Registro automático de la ubicación del evento.
*   **Multimedia:** Soporte para adjuntar evidencia (fotos/archivos) a cada registro.

### 2. Clasificación y Gestión de Inventario
*   **Categorización Dinámica:** Clasifica los registros por tipo, urgencia o área.
*   **Control de Cantidades:** Gestión numérica precisa de elementos o estados.
*   **Estados de Flujo:** Seguimiento del ciclo de vida de cada registro (ej. Pendiente, En Proceso, Completado).

### 3. Almacenamiento y Sincronización
*   **Modo Offline:** Guarda datos localmente cuando no hay conexión.
*   **Sincronización Automática:** Envío de datos a la nube tan pronto como se detecta internet.
*   **Seguridad:** Encriptación de datos sensibles en el dispositivo.

### 4. Consultas y Reportes
*   **Historial Avanzado:** Filtros por fecha, categoría y estado para revisar registros pasados.
*   **Generación de Reportes:** Exportación de resúmenes en formatos como PDF o Excel.
*   **Dashboards:** Visualización rápida de métricas clave dentro de la app.

---

## 🛠️ Stack Tecnológico
*   **Frontend:** HTML5, CSS3, JavaScript (Frameworks compatibles: Ionic, React, Angular o Vue).
*   **Puente Nativo:** [Capacitor 5+](https://capacitorjs.com/)
*   **Android:** Java, Android SDK 33+, Gradle.
*   **Persistencia:** Capacitor Preferences / SQLite.

---

## 📋 Requisitos del Entorno
*   **Node.js:** v18.x o superior.
*   **NPM:** v9.x o superior.
*   **Android Studio:** Jellyfish o superior.
*   **JDK:** Java 17 (configurado en las variables de entorno).

---

## 📥 Guía de Instalación para Desarrolladores

### 1. Clonar el Repositorio
```bash
git clone https://github.com/JEDI-FC/Tasa-Cambio-APK.git
cd android
```

### 2. Configuración de Dependencias
Instala los módulos necesarios para Capacitor y los plugins de Android:
```bash
npm install
```

### 3. Sincronización de Plugins
Actualiza la configuración nativa de Android con los plugins instalados:
```bash
npx cap sync android
```

### 4. Configuración en Android Studio
1. Abre **Android Studio**.
2. Ve a `File > Open...` y selecciona la carpeta `/android` de este repositorio.
3. **Importante:** Si el IDE no reconoce `BridgeActivity`, verifica que `capacitor.settings.gradle` apunte correctamente a `node_modules` (sin el prefijo `../` si están en la misma raíz).

---

## 📱 Despliegue y Pruebas

### Ejecutar en un Emulador/Dispositivo
Puedes usar el botón **Run** en Android Studio o ejecutar desde la terminal:
```bash
npx cap run android
```

### Generar APK de Producción
1. En Android Studio: `Build > Generate Signed Bundle / APK...`
2. Sigue el asistente para firmar la aplicación con tu keystore.

---

## 🛠️ Troubleshooting (Solución de problemas)
*   **Error "Cannot resolve symbol 'BridgeActivity'":** Este error ocurre si la ruta a los módulos de Capacitor está mal configurada. Asegúrate de que `capacitor.settings.gradle` tenga la ruta:
    `new File('node_modules/@capacitor/android/capacitor')`
*   **Error de Gradle Sync:** Asegúrate de que la versión de Gradle sea compatible con tu versión de Android Studio.

