# Back-End — Talleres Comunitarios Padre Hurtado (`talleresPH`)

Ecosistema de microservicios desarrollado en **Java 21** y **Spring Boot** para la gestión integral de talleres municipales de salud de la Municipalidad de Padre Hurtado. Provee autenticación con JWT, catálogo geolocalizado, gestión de inscripciones, control de asistencia biométrica y administración de oferta comunitaria sobre una base de datos compartida en **PostgreSQL**.

---

## Tecnologías y Requisitos Previos

* **Lenguaje:** Java 21 (JDK 21 configurado en `JAVA_HOME`)
* **Framework:** Spring Boot (Spring Web, Spring Security, Spring Data JPA)
* **Gestor de compilación:** Maven Wrapper (`.\mvnw.cmd`)
* **Base de Datos:** PostgreSQL (`talleres_ph_db` en puerto `5432`)
* **Seguridad:** Tokens JWT firmados (`JWT_SECRET` compartido) y contraseñas encriptadas con `BCrypt`
* **Terminal recomendada en Windows:** PowerShell

---

## Arquitectura General de Microservicios

| Microservicio | Puerto | Función Principal |
| :--- | :---: | :--- |
| `catalogo-service` | `8081` | Consulta de talleres activos, recintos, horarios y coordenadas para el mapa móvil. |
| `inscripciones-service` | `8082` | Inscripción de vecinos, control de cupos disponibles e historial de participación. |
| `auth-service` | `8083` | Registro e inicio de sesión de vecinos y monitores mediante JWT. |
| `biometria-service` | `8084` | Registro y validación de asistencia de los participantes en cada sesión. |

*(Nota: Para desarrollo y pruebas en entorno local se incorpora adicionalmente el microservicio administrativo web detallado en la sección de uso local).*

---

## Configuración Inicial (Base de Datos y Entorno)

1. **Base de datos PostgreSQL:**
   Asegúrate de tener creado el esquema `talleres_ph_db` en PostgreSQL (`localhost:5432`) con las tablas base (`rol`, `usuario`, `taller`, `inscripcion`, `sesion_asistencia`, `detalle_asistencia` y `recinto`).
2. **Permisos de ejecución en PowerShell (Windows):**
   Si Windows bloquea la ejecución de scripts `.ps1` por políticas de seguridad, habilítalos una sola vez para tu usuario ejecutando en PowerShell:
   ```powershell
   Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
   ```

---

## Modo 1: Uso en Entorno Local (Desarrollo y Portal Web)
(Solo funciona el modo local en la branch Conexión_web)

En este modo todos los microservicios corren directamente en tu computador (`localhost`), permitiendo trabajar simultáneamente con la aplicación móvil (`talleresPH`) y el **Panel Administrativo Web** (`panel-talleres-padre-hurtado` en `http://localhost:3000`).

### Funcionamiento del Microservicio Web (`admin-web-service` — Puerto `8085`)

En entorno local se levanta un quinto microservicio exclusivo para la gestión administrativa web: **`admin-web-service`** en **`http://localhost:8085`**, conectado a la misma base de datos `talleres_ph_db` y con CORS habilitado para `http://localhost:3000`.

* **Autenticación JWT Silenciosa:** El portal web obtiene su token de acceso automáticamente en segundo plano contra `POST /api/admin/auth/login` utilizando el usuario administrador semilla (`correo: "admin@saludmph.cl"`, `password: "123"`), sin requerir pantalla de login visual.
* **Tablero Analítico Real (`GET /api/admin/dashboard/stats`):** Calcula mediante consultas SQL directas los KPIs de talleres activos, porcentaje de asistencia general, tasa de deserción, distribución etaria y resumen por programa de salud.
* **Sincronización de Profesores con la App Móvil (`/api/admin/profesores`):**
  * Todo profesor creado desde el portal web se guarda en la tabla `usuario` con rol **`MONITOR`**, lo que le permite iniciar sesión inmediatamente en la app móvil.
  * Si el formulario web envía el RUT genérico de relleno (`11111111-1`) o lo deja vacío, el servicio genera automáticamente un RUT provisional único (`XXXXXXXX-K`) para evitar conflictos de duplicidad.
  * Si no se especifica una contraseña, asigna por defecto la clave inicial **`123`** encriptada con BCrypt.
* **Sincronización de Talleres (`/api/admin/talleres`):**
  * Permite crear talleres vinculando recinto municipal (`lat`/`lng`), programa de salud y monitor asignado.
  * Al alternar el estado de un taller entre **`Activo`** y **`Suspendido`** (`PATCH /api/admin/talleres/{id}/estado`), se actualiza la columna `activo` en PostgreSQL, ocultando o mostrando el taller en tiempo real en el catálogo y mapa de la app móvil.

### Comandos PowerShell para Modo Local

#### 1. Levantar todos los microservicios de una vez (omitiendo bloqueo de permisos)
Desde la carpeta raíz del proyecto (`TalleresComuniotarios_Back-end`), ejecuta:
```powershell
powershell -ExecutionPolicy Bypass -File .\arrancar_todo.ps1
```

#### 2. Recompilar y levantar solo el microservicio web (`8085`)
Si realizaste cambios en el código Java de `admin-web-service`, detén su ventana con `Ctrl + C` y ejecuta:
```powershell
cd admin-web-service
.\mvnw.cmd clean spring-boot:run
```

#### 3. Configurar el Front-end Móvil (`talleresPH`) para apuntar a Local
En `src/environments/environment.ts` y `src/environments/environment.prod.ts` del proyecto Ionic/Angular:
```typescript
export const environment = {
  production: false,
  catalogoUrl: 'http://localhost:8081',
  inscripcionesUrl: 'http://localhost:8082',
  authUrl: 'http://localhost:8083',
  biometriaUrl: 'http://localhost:8084'
};
```

#### 4. Conectar un teléfono Android físico por USB al Back-end Local
Si pruebas el APK en tu celular conectado por cable USB, redirige los puertos locales hacia el dispositivo ejecutando en PowerShell:
```powershell
adb reverse tcp:8081 tcp:8081; adb reverse tcp:8082 tcp:8082; adb reverse tcp:8083 tcp:8083; adb reverse tcp:8084 tcp:8084
```

---

## Modo 2: Uso Conectado al Servidor Remoto (`100.105.160.34`)

En este modo los servicios centrales se encuentran desplegados en el servidor remoto **`100.105.160.34`** y atienden directamente las peticiones de la aplicación móvil `talleresPH` a través de los puertos `8081` al `8084`.

### Configuración del Front-end Móvil (`talleresPH`) para Servidor

Para que la aplicación móvil se comunique con el servidor remoto sin depender de tu computador local, configura `src/environments/environment.ts` y `src/environments/environment.prod.ts` con la IP del servidor:

```typescript
export const environment = {
  production: true,
  catalogoUrl: '[http://100.105.160.34:8081](http://100.105.160.34:8081)',
  inscripcionesUrl: '[http://100.105.160.34:8082](http://100.105.160.34:8082)',
  authUrl: '[http://100.105.160.34:8083](http://100.105.160.34:8083)',
  biometriaUrl: '[http://100.105.160.34:8084](http://100.105.160.34:8084)'
};
```

### Levantar los 4 Microservicios Centrales Individualmente (PowerShell)

Si necesitas iniciar o reiniciar cada servicio de forma independiente en el entorno del servidor, abre una ventana de PowerShell por cada carpeta y ejecuta:

```powershell
# Terminal 1 — Catálogo (Puerto 8081)
cd catalogo-service
.\mvnw.cmd spring-boot:run

# Terminal 2 — Inscripciones (Puerto 8082)
cd inscripciones-service
.\mvnw.cmd spring-boot:run

# Terminal 3 — Autenticación (Puerto 8083)
cd auth-service
.\mvnw.cmd spring-boot:run

# Terminal 4 — Biometría (Puerto 8084)
cd biometria-service
.\mvnw.cmd spring-boot:run
```

---

## Comandos Útiles de Diagnóstico en PowerShell

### Liberar un puerto ocupado (`Port 808X was already in use`)
Si un microservicio quedó corriendo en segundo plano y bloquea el puerto al reiniciar:
```powershell
# 1. Buscar el PID del proceso que ocupa el puerto (ejemplo: 8085)
netstat -ano | findstr :8085

# 2. Detener el proceso reemplazando <PID> por el número obtenido a la derecha
taskkill /PID <PID> /F
```

### Verificar rápidamente qué servicios están escuchando
```powershell
netstat -ano | findstr "8081 8082 8083 8084 8085"
```
