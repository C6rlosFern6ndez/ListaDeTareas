# Lista de Tareas

Este proyecto es una aplicación móvil desarrollada con React Native y Expo, diseñada para gestionar una lista de tareas. Permite a los usuarios añadir, organizar y seguir sus tareas pendientes de manera eficiente.

## Tecnologías Utilizadas

*   **React Native**: Framework para construir aplicaciones móviles nativas usando React.
*   **Expo**: Plataforma para el desarrollo universal de aplicaciones React.
*   **React Native Paper**: Librería de componentes UI personalizables y de alta calidad que siguen las directrices de Material Design.
*   **React Native Paper Dates**: Componentes de selección de fechas y rangos de fechas para React Native Paper.
*   **Async Storage**: Almacenamiento persistente de datos clave-valor para aplicaciones React Native.
*   **Expo Status Bar**: Componente para controlar la barra de estado de la aplicación.
*   **React DOM** y **React Native Web**: Para la compatibilidad con la ejecución en navegadores web.

## Instalación

Para configurar y ejecutar este proyecto localmente, sigue estos pasos:

1.  **Clona el repositorio:**
    ```bash
    git clone https://github.com/C6rlosFern6ndez/ListaDeTareas.git
    cd ListaDeTareas
    ```

2.  **Instala las dependencias:**
    ```bash
    npm install
    ```

## Uso

Para iniciar la aplicación en diferentes plataformas:

*   **Iniciar el servidor de desarrollo:**
    ```bash
    npm start
    ```
    Esto abrirá una nueva pestaña en tu navegador con Expo Dev Tools.

*   **Ejecutar en Android:**
    ```bash
    npm run android
    ```
    Asegúrate de tener un emulador de Android configurado o un dispositivo Android conectado.

*   **Ejecutar en iOS:**
    ```bash
    npm run ios
    ```
    Requiere macOS y Xcode para ejecutar en un simulador de iOS o un dispositivo iOS.

*   **Ejecutar en Web:**
    ```bash
    npm run web
    ```
    Esto abrirá la aplicación en tu navegador web predeterminado.

## Estructura del Proyecto

```
.
├── App.js                  # Componente principal de la aplicación
├── app.json                # Configuración de Expo
├── babel.config.js         # Configuración de Babel
├── package.json            # Metadatos del proyecto y dependencias
├── src/
│   └── css/
│       └── style.css       # Archivos CSS (posiblemente para la versión web)
├── assets/                 # Recursos de la aplicación (iconos, splash screen)
└── Anotaciones/            # Notas y configuraciones adicionales
