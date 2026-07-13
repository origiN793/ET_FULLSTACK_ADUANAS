# ET_FULLSTACK_ADUANAS
#Sistema de Aduanas

## Descripción del contexto 

El sistema modela el proceso de control de mercancías, vehículos y personas en un paso fronterizo/aduanero:
registro de usuarios y autenticación, inspecciones y multas asociadas a infracciones, gestión de vehículos y
sus documentos, control de alimentos importados,
envíos de mensajería internacional, generación de reportes y administración de pasos fronterizos. Todos los
microservicios están registrados en Eureka y expuestos a través de un API Gateway  que
centraliza el enrutamiento hacia cada servicio.

## Integrantes del equipo

- Claudio Miranda
- Arturo Ayala


## Microservicios implementados

| Microservicio | Responsabilidad |

| eurekaserver |  
| api-gateway | Punto de entrada único |
| ps-register | Registro de usuarios, consulta por correo |
| ps-login | Autenticación de usuarios (conectado a  ps-register) |
| multas | Gestión de multas de tránsito |
| inspecciones | Gestión de inspecciones y niveles de riesgo |
| automovil | Consulta de vehículos registrados |
| documentos | Documentos asociados a automóviles (concectado a automovil) |
| ps-alimentos | Gestión de alimentos importados |
| prodret | Retiros de productos alimenticios (conectado a  ps-alimentos) |
| ps-mensajeria | Envíos de mensajería internacional |
| reporte | Consulta de reportes generados por el sistema |
| aduanasfronterizas | Consulta de pasos fronterizos y aduanas |



## Rutas principales del Gateway

Todas las rutas pasan por `http://localhost:9999` y se resuelven por nombre de servicio en Eureka
(discovery locator) además de las rutas explícitas definidas en `api-gateway/.../config/GatewayConfig.java`:

- `/api/v1/multas/**`  multas
- `/api/v1/inspecciones/**` inspecciones
- `/api/v1/autos/**`  automovil
- `/api/v1/Documentos/**`  documentos
- `/api/v1/Prodret/**`  prodret
- `/api/v1/alimentos/**`  ps-alimentos
- `/api/v1/login/**`  ps-login
- `/api/v1/usuario/**`  ps-register
- `/api/v1/Mensajeria/**`  ps-mensajeria
- `/api/v1/reportes/**`  reporte
- `/api/v1/frontera/**` aduanasfronterizas

## Documentación Swagger / OpenAPI

Cada microservicio expone su documentación en `http://localhost:<puerto>/swagger-ui.html` (o `/swagger-ui/index.html`
según la versión de springdoc), tanto en ejecución local como accediendo vía Docker con el puerto mapeado
correspondiente.

## Ejecución local (desde el IDE)

1. Levantar `eurekaserver` primero.
2. Levantar `api-gateway`.
3. Levantar el resto de los microservicios (cada uno tiene su propia base de datos MySQL configurada en
   `application.properties`).
4. Verificar registro en Eureka: `http://localhost:8761`.
5. Probar endpoints a través del Gateway: `http://localhost:9999/api/v1/<recurso>`.

## Ejecución con Docker


docker compose up --build


Esto levanta Eureka, MySQL (una base por servicio) y los 13 microservicios con perfil `docker` activo
(`SPRING_PROFILES_ACTIVE=docker`), respetando el orden de arranque definido en `docker-compose.yml`.

## Pruebas unitarias

Cada microservicio incluye pruebas en `src/test/java` (Mockito para servicios, MockMvc para controllers,
StepVerifier para los flujos reactivos de `prodret`, `documentos` y `ps-login`). Ejecutar con:


./mvnw test


dentro de la carpeta de cada microservicio.

## Cobertura de pruebas (JaCoCo)

Cada microservicio tiene configurado el plugin `jacoco-maven-plugin` con un umbral mínimo de 80% de
cobertura de líneas. Para generar el reporte y validar el umbral:


./mvnw clean verify


El reporte HTML queda en `target/site/jacoco/index.html`. Si `verify` falla por cobertura insuficiente,
revisar qué clases quedaron bajo el 80% y agregar los tests que falten antes de la defensa.

## Operaciones CRUD

Todos los recursos exponen las 4 operaciones (GET, POST, PUT, DELETE) a través de `ResponseEntity`,
con validación de entrada (`@Valid`), manejo centralizado de errores (`@RestControllerAdvice`) y
respuestas 404 para recursos inexistentes en actualización/eliminación.

