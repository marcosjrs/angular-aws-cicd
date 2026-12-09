# AngularAwsCicd - Proyecto de Prueba de Conocimientos en Despliegue AWS

Este es un proyecto de aprendizaje para explorar y poner en práctica la arquitectura de AWS en el despliegue de aplicaciones Angular modernas, aplicando mejores prácticas de la industria y automatización CI/CD.

## 📋 Propósito del Proyecto

Este proyecto pone en práctica un setup real de producción para desplegar una Aplicación de Una Sola Página (SPA) usando Angular, con énfasis en:
- **Infraestructura en la nube AWS** y mejores prácticas
- **Seguridad y control de acceso** (IAM)
- **Entrega de contenido global** (CloudFront + S3)
- **Integración y Despliegue Continuos** (GitHub Actions)

## 🏗️ Arquitectura AWS

La aplicación implementa un pipeline de despliegue moderno, seguro y automatizado:

### **1. Gobernanza y Seguridad (IAM)**
- Separación de responsabilidades: El usuario administrador personal (con `AdministratorAccess`) se mantiene separado del usuario programático de despliegue (`github-actions-deploy`)
- Implementación del **principio de privilegio mínimo**: El usuario de despliegue tiene permisos restringidos únicamente al bucket S3 y a la distribución de CloudFront
- Enfoque de seguridad primero en la gestión de recursos AWS

### **2. Almacenamiento Privado y Distribución Global (S3 + CloudFront)**
- **Bucket S3 privado**: Completamente restringido del acceso público
- **Origin Access Control (OAC)**: Comunicación segura entre CloudFront y S3
- **Aplicación de HTTPS**: Redirección automática y protocolos seguros
- **Manejo de rutas SPA**: Respuestas de error personalizadas (403, 404 → /index.html con estado 200) para soportar el enrutamiento del lado cliente de Angular

### **3. Despliegue Continuo Automatizado (GitHub Actions)**
- Compilación y despliegue automático en cada `push` a `main`
- Compilación de Angular en grado de producción
- Sincronización de artefactos a S3 con bandera `--delete` para despliegues limpios
- Invalidación de caché de CloudFront para actualizaciones de contenido instantáneas
- Despliegues sin tiempo de inactividad

---

## Servidor de desarrollo


Para iniciar un servidor de desarrollo local, ejecuta:

```bash
ng serve
```

Una vez que el servidor esté en ejecución, abre tu navegador y navega a `http://localhost:4200/`. La aplicación se recargará automáticamente cada vez que modifiques cualquiera de los archivos fuente.

## Generación de código

Angular CLI incluye herramientas potentes de generación de código. Para generar un nuevo componente, ejecuta:

```bash
ng generate component nombre-componente
```

Para obtener una lista completa de esquemáticos disponibles (como `components`, `directives` o `pipes`), ejecuta:

```bash
ng generate --help
```

## Compilación

Para compilar el proyecto, ejecuta:

```bash
ng build
```

Esto compilará tu proyecto y almacenará los artefactos de compilación en el directorio `dist/`. Por defecto, la compilación de producción optimiza tu aplicación para rendimiento y velocidad.

## Ejecución de pruebas unitarias

Para ejecutar pruebas unitarias con el corredor de pruebas [Vitest](https://vitest.dev/), utiliza el siguiente comando:

```bash
ng test
```

## Ejecución de pruebas de integración

Para pruebas de integración (e2e), ejecuta:

```bash
ng e2e
```

Angular CLI no incluye un framework de pruebas de integración por defecto. Puedes elegir el que mejor se adapte a tus necesidades.

## Recursos Adicionales

Para más información sobre el uso de Angular CLI, incluyendo referencias detalladas de comandos, visita la página de [Angular CLI Overview and Command Reference](https://angular.dev/tools/cli).
