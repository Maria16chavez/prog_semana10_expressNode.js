# Ejercicios prácticos sobre Express de Node.js
Este repositorio contiene una colección de ejercicios prácticos y retos desarrollados en **Node.js con Express.js**, con el propósito de fortalecer mis habilidades en desarrollo backend. Cada ejercicio aborda un tema clave de Express: desde la creación de rutas y middlewares, hasta la autenticación,manejo de sesiones, logging avanzado y documentación con Swagger.
## 🧩 Ejercicios realizados

| Nº | Tema | Descripción breve |
|----|------|--------------------|
| **1** | Servidor básico con Express | Configuración inicial de un servidor local. |
| **2** | Rutas y métodos HTTP | Implementación de rutas con `GET`, `POST`, `PUT`, `DELETE`. |
| **3** | Parámetros de ruta | Capturar valores dinámicos en URLs. |
| **4** | Query Parameters | Trabajar con parámetros de consulta. |
| **5** | Métodos HTTP | Manejar diferentes tipos de peticiones. |
| **6** | Middleware personalizado | Comprender cómo interceptar y procesar solicitudes. |
| **7** | Uso de middlewares globales | Aplicar middlewares en toda la app (logging, validación). |
| **8** | Servir archivos estáticos | Uso de `express.static()` para servir HTML, CSS e imágenes. |
| **9** | CORS | Configurar acceso desde diferentes orígenes. |
| **10** | Manejo de errores centralizado | Implementar middleware de manejo de errores global. |
| **11** | Autenticación con JWT | Sistema básico de login con generación y validación de tokens JWT. |
| **12** | Búsqueda y filtrado | Implementar query params para filtrar datos dinámicamente. |
| **13** | Compresión y seguridad | Uso de `helmet` y `compression` para optimizar el servidor. |
| **14** | Sesiones y Cookies | Manejo de usuarios con `express-session` y `cookie-parser`. |
| **15** | Logging avanzado | Registro de eventos con `winston` y `morgan`. |
| **16** | Documentación con Swagger | Generación automática de documentación interactiva de la API. |

## 🧠 Retos desarrollados

### 🥇 **Reto 1 — Sistema de Autenticación Completo**
Implementación de un sistema de autenticación con:
- Registro de usuarios (`/api/register`)  
- Inicio de sesión (`/api/login`)  
- Validación con **JWT**  
- Rutas protegidas y middleware de autorización  
- Buenas prácticas con `helmet` y `morgan`
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/90305ca4-9042-4586-9fea-f12b728cc0e5" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/0c5f14df-3896-480a-a30d-46471e3c6e2a" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/75861e5f-78f1-4634-9fc9-8038fd217c69" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/9138bade-2820-4bd1-8635-876ad2598dd7" />


📌 **Archivo principal:** `reto1.js`

---

### 🥈 **Reto 2 — Carrito de Compras con Sesiones**
Simulación de un carrito de compras usando `express-session`.  
Permite agregar, listar, eliminar y vaciar productos del carrito manteniendo los datos por sesión activa.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/bcca958a-a577-4ebb-a047-e4ca4c1c351c" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/cd664ca0-6993-4162-ace9-4f67fd8dcc7a" />
<img width="800" height="452" alt="image" src="https://github.com/user-attachments/assets/8803a0e2-ee52-4904-adaa-50bbcffd9b9a" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f2e04650-bdfd-4213-88b7-b6016d0c5f59" />

📌 **Archivo principal:** `reto2.js`

## 🧩 Tecnologías y dependencias
- Node.js
- Express.js
- Thunder Client
- express-session
- cookie-parser
- jsonwebtoken
- bcryptjs
- helmet
- compression
- morgan
- winston
- swagger-ui-express
- swagger-jsdoc

## Elaborado por
María Paula Chávez Aguirre
En octubre de 2025
