# Arquitectura del Proyecto: Microservicios Distribuidos

El proyecto está dividido en múltiples servicios independientes que se comunican entre sí.

## Características de la arquitectura

Esta es una arquitectura moderna basada en microservicios con desacoplamiento:

- **Separación de responsabilidades:** Cada servicio tiene una función específica (simulación, autenticación, OCR, base de datos).
- **Comunicación por servicios:** Los servicios se comunican mediante APIs HTTP/REST.
- **Containerización con Docker:** Cada componente corre en su propio contenedor, facilitando el despliegue y la escalabilidad.
- **Escalabilidad horizontal:** Cada servicio puede escalarse independientemente.
- **Persistencia de datos:** PostgreSQL actúa como base de datos centralizada.

# Arquitectura de los Microservicios

## API Gateway (`src/`)

Implementa el patrón de **API Gateway** dentro de una arquitectura de microservicios.

## Auth API (`auth-api/src/`)

### Arquitectura en capas

- **`controllers/`**
  - Maneja peticiones HTTP y validación.
  - Funcionalidades: login, register, logout.

- **`models/`**
  - `UserRepository` accede directamente a la base de datos.

- **`middlewares/`**
  - Gestión de JSON Web Tokens.
  - Manejo de errores.

- **`routes/`**
  - Define las rutas de la API.

### Flujo de capas

Rutas → Controllers → Models/Repository → Base de Datos

## API Simulación (`api-simulacion/src/`)

### Arquitectura (casi) monolítica simple

* Todo el código se encuentra en un único archivo (`server.ts`).
* Toda la lógica: rutas, controllers, servicios se encuentra en (`server.ts`).
* Separa la configuración de BD del servidor: Usa el pool de database.ts
* No existe separación por capas.

## Frontend Banco (`frontend-banco/src`)

### Arquitectura Componentes Inteligentes + Servicios + Contextos

* Services (auth.service.ts): Llamadas HTTP separadas
* Context (AuthContext): Estado global
* Pages (Simulador.tsx): Lógica + UI mezclada
* Components: Lógica de formularios interna

## OCR API (`ocr-api/`)

### Arquitectura Monolítica simple

* Un archivo principal index.js
* Importa la función quickstart de ./OCR/ocr.js
* Separación mínima: Solo hay 2 archivos, uno es el servidor, otro es una función

## OCR Service

### Arquitectura Monolítica simple

Un archivo principal index.js con:
* Configuración de Google Cloud
* Función procesarImagen() (integración con Google Document AI)
* Rutas Express
* Manejo de multer

## Signer

### Arquitectura en Capas + Separación de Servicios

* Separación clara
* Routes → Controllers → Services → Database

## Scoring Frontend

### Arquitectura Monolítica simple

Un único archivo HTML