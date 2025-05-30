
# Documentación Técnica del Proyecto: Plataforma Clínica

## 1. Arquitectura General

El proyecto está compuesto por tres partes principales:

- **Backend (NestJS + MongoDB)**: API REST que maneja autenticación, gestión de usuarios, citas médicas, historiales clínicos, recetas y analíticas.
- **Frontend Angular (Angular 17)**: Interfaz principal para usuarios médicos y administrativos.
- **Frontend Svelte (SvelteKit)**: Interfaz alternativa simplificada.

Las tres partes están organizadas en carpetas separadas:

```
/backend-nestjs/
/frontend-angular/
/frontend-svelte/
```

---

## 2. Backend NestJS – Estructura y Funcionamiento

### Archivos Principales

- `main.ts`: Punto de entrada de la app.
- `app.module.ts`: Módulo raíz que importa todos los submódulos.

### Módulos principales (`src/`)

- `auth/`: Login y verificación JWT.
- `users/`: Registro, edición y consulta de usuarios.
- `appointments/`: Gestión de citas médicas.
- `medical-history/`: Manejo del historial médico.
- `prescriptions/`: Emisión y consulta de recetas.
- `analytics/`: Generación de métricas y reportes.
- `database/`: Configuración de conexión con MongoDB.

### Estructura de cada módulo

- `*.controller.ts`: Define los endpoints HTTP.
- `*.service.ts`: Lógica de negocio (consultas, validaciones).
- `*.schema.ts`: Modelos MongoDB (via Mongoose).

### Ejemplo de flujo

1. El frontend llama a `/appointments`.
2. `appointments.controller.ts` recibe la solicitud.
3. Llama al servicio correspondiente.
4. El servicio accede a MongoDB usando Mongoose.
5. Se retorna una respuesta al cliente.

---

## 3. Frontend Angular – Estructura y Comunicación

### Archivos Clave

- `main.ts`: Inicializa Angular.
- `index.html`: HTML base.
- `styles.css`: Estilos globales.
- `app.component.ts`: Componente raíz.
- `app.routes.ts`: Rutas visuales.
- `app.config.ts`: URLs y configuración de servicios.

### Comunicación

Los servicios HTTP de Angular se conectan a los endpoints del backend como:

```
https://api.clinica.com/auth/login
```

Y consumen/responden en formato JSON.

---

## 4. Frontend Svelte – Estructura Básica

### Contenido Principal

- `+page.svelte`: Página principal renderizada.

### Comunicación

Puede hacer `fetch` a la API directamente usando JavaScript:

```javascript
fetch('/api/appointments')
```

Es una versión liviana pensada para pacientes o móviles.

---

## 5. Comunicación entre Partes

### Flujo General

1. El usuario accede al frontend Angular o Svelte.
2. El frontend realiza peticiones HTTP a la API NestJS.
3. NestJS procesa la solicitud y accede a MongoDB.
4. Se retorna una respuesta en formato JSON.
5. El frontend actualiza la vista.

### Ejemplo de Endpoint

**POST** `/auth/login`

**Body:**
```json
{
  "email": "doctor@correo.com",
  "password": "123456"
}
```

**Respuesta:**
```json
{
  "token": "jwt.token.generado",
  "user": {
    "nombre": "Dr. Juan",
    "rol": "medico",
    "id": "abc123"
  }
}
```

Este token se guarda en el frontend para futuras peticiones protegidas.

---

## 6. Conclusión

Este sistema permite una comunicación clara entre backend y frontend usando HTTP y JSON.

- **NestJS** gestiona la lógica y conexión a **MongoDB**.
- **Angular** y **Svelte** ofrecen interfaces adaptadas según el tipo de usuario.
- El código está modularizado y preparado para escalar o migrar fácilmente a producción.
