# TraceAR — proyecto Android

TraceAR muestra la cámara trasera y superpone una imagen elegida de la galería para calcarla sobre papel.

## Compilar el APK desde un móvil (sin PC)
Este proyecto incluye GitHub Actions para compilar el APK en la nube:

1. En el navegador del móvil, inicia sesión en GitHub y crea un repositorio nuevo.
2. Sube el contenido de este ZIP al repositorio (puedes usar la web de GitHub en modo escritorio).
3. Abre la pestaña **Actions** del repositorio.
4. Si GitHub solicita habilitar Actions, acepta.
5. Ejecuta **Build TraceAR APK** con **Run workflow**; también se ejecuta al subir cambios a `main`.
6. Cuando termine, abre la ejecución y descarga el artefacto **TraceAR-debug-apk**.
7. Descomprime el artefacto y encontrarás `app-debug.apk`. Android puede pedir permiso para instalar aplicaciones de esa fuente.

## Compilar con Android Studio
1. Abre la carpeta que contiene `settings.gradle.kts`.
2. Deja que Gradle sincronice y descargue dependencias.
3. Selecciona **Build > Build Bundle(s) / APK(s) > Build APK(s)**.

## Funciones
- Vista previa de cámara trasera.
- Selección de imagen mediante el selector del sistema.
- Opacidad de 0 a 100 %.
- Arrastrar la imagen con un dedo.
- Ampliar/reducir con gesto de pellizco.
- Rotación con deslizador.
- Bloquear/desbloquear y recentrar la imagen.

Requisitos de compilación: JDK 17, Android SDK 35 y Gradle 8.9.
