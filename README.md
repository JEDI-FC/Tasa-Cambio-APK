# Cambio Perú - App Android (Capacitor)

Este es el repositorio del proyecto Android para la aplicación **Cambio Perú**, desarrollada utilizando **Capacitor**. Esta aplicación permite la gestión de registros en tiempo real, su clasificación y la generación de reportes.

## 🚀 Funcionalidades Principales

Basado en la estructura del proyecto, la aplicación está diseñada para:
*   **Registro en tiempo real:** Captura de datos y eventos de forma inmediata.
*   **Clasificación detallada:** Categorización de registros con estados, cantidades y etiquetas personalizadas.
*   **Almacenamiento Local y Remoto:** Los datos se guardan de forma segura para su consulta posterior.
*   **Historial de Consultas:** Permite revisar y filtrar registros guardados previamente.
*   **Generación de Reportes:** Herramientas para extraer información relevante y exportar resultados.

## 🛠️ Tecnologías Utilizadas

*   **Capacitor:** Puente para funcionalidades nativas de Android.
*   **Android SDK:** Compilación para dispositivos móviles Android.
*   **Java:** Código base para la actividad principal (`MainActivity`).
*   **Node.js / NPM:** Gestión de dependencias y plugins.

## 📋 Requisitos Previos

Antes de clonar el proyecto, asegúrate de tener instalado:
*   [Node.js](https://nodejs.org/) (v16 o superior recomendado).
*   [Android Studio](https://developer.android.com/studio) con el SDK de Android configurado.
*   Java Development Kit (JDK) 17 o superior.

## 📥 Instrucciones de Clonación y Configuración

Sigue estos pasos para configurar el proyecto localmente:

### 1. Clonar el repositorio
Abre una terminal y ejecuta el siguiente comando:
```bash
git clone https://github.com/TU_USUARIO/TU_REPOSITORIO.git
cd android
```

### 2. Instalar dependencias
Dado que el proyecto utiliza plugins de Capacitor, es necesario instalar los módulos de Node:
```bash
npm install
```

### 3. Sincronizar con Gradle
1. Abre **Android Studio**.
2. Selecciona "Open" y elige la carpeta `android` de este proyecto.
3. El IDE detectará automáticamente los archivos de Gradle. Espera a que termine la sincronización.

### 4. Notas sobre la estructura (IMPORTANTE)
Este proyecto tiene una estructura donde `node_modules` se encuentra dentro de la carpeta raíz de Android. Si ejecutas `npx cap sync` y los símbolos dejan de reconocerse, verifica el archivo `capacitor.settings.gradle` para asegurar que las rutas apunten correctamente a la carpeta `node_modules` local.

## 📱 Ejecución

Para ejecutar la aplicación en un emulador o dispositivo físico:
*   Usa el botón **Run** (flecha verde) en Android Studio.
*   O mediante la CLI de Capacitor:
    ```bash
    npx cap run android
    ```

---
Desarrollado para **Cambio Perú**.
