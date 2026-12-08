# Sillón API

SaaS multi-inquilino para barberías y salones de belleza. Permite administrar el salón, sus servicios, estilistas y clientes; agendar citas y reservas en línea; cobrar planes y créditos con Stripe; y usar IA para recordatorios y atención por chat.

## Stack

- Java 17 y Spring Boot 4.1
- Spring Security con JWT, BCrypt y roles `DUENO`, `ESTILISTA` y `ADMIN`
- Spring Data JPA sobre MySQL en local y PostgreSQL en producción
- Stripe Checkout y webhooks firmados
- Proveedor de IA compatible con OpenAI y respaldo Anthropic
- springdoc/OpenAPI para Swagger UI
- JUnit 5 y Mockito

## Requisitos

- JDK 17 o superior
- MySQL 8 para desarrollo local
- Maven Wrapper incluido (`mvnw` / `mvnw.cmd`)

## Configuración

Copia las variables de ejemplo y completa los valores locales:

```bash
cp secrets.example.properties secrets.properties
```

`secrets.properties` está en `.gitignore` y nunca debe subirse al repositorio.

| Variable | Uso |
|---|---|
| `PORT` | Puerto HTTP; por defecto `8080` |
| `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD` | Conexión JDBC |
| `JWT_SECRETO` | Secreto para firmar los JWT |
| `URL_PUBLICA` | URL pública del backend para las vueltas de Stripe |
| `STRIPE_CLAVE_SECRETA`, `STRIPE_SECRETO_WEBHOOK` | Llave y secreto del webhook de Stripe |
| `STRIPE_PRECIO_PRO`, `STRIPE_PRECIO_CREDITOS` | Precios de suscripción y paquete de créditos |
| `STRIPE_URL_API` | API de Stripe; por defecto `https://api.stripe.com` |
| `GEMINI_LLAVE` | Llave del proveedor principal de IA |
| `SILLON_IA_OPENAI_URL` | Endpoint compatible con OpenAI |
| `SILLON_IA_CLAUDE_LLAVE`, `SILLON_IA_CLAUDE_URL` | Respaldo Anthropic opcional |

## Ejecución local

1. Crea la base de datos `sillon_db` o deja que la URL de conexión la cree.
2. Inicia la aplicación:

```bash
./mvnw spring-boot:run
```

3. Abre Swagger UI en `http://localhost:8080/swagger-ui.html`.
4. El documento OpenAPI está en `http://localhost:8080/v3/api-docs`.

## Docker

La imagen usa dos etapas: Maven con JDK 17 compila sin tests y una imagen JRE 17 ejecuta el jar.

```bash
docker build -t sillon-api .
docker run --rm -p 8080:8080 --env-file .env sillon-api
```

Configura las variables de entorno del contenedor con los mismos nombres de la tabla anterior.

## Postman

La evidencia ejecutable está en:

- `postman/sillon.postman_collection.json`
- `postman/local.postman_environment.json`
- `postman/produccion.postman_environment.json`

La colección tiene siete carpetas y sigue el orden del proyecto. Para ejecutarla en local:

1. Importa la colección y el entorno `Sillón Local`.
2. Configura la variable de colección `secretoWebhook` con el mismo valor de `STRIPE_SECRETO_WEBHOOK`.
3. Ejecuta las carpetas 1 a 6 con el Collection Runner.
4. La carpeta 7 es manual: se usa después de pagar con la tarjeta de prueba `4242 4242 4242 4242`.

Cada petición guarda el token, los identificadores y las fechas que necesitan las siguientes; no hay que copiar valores a mano.

## Tests

```bash
./mvnw test
```

La suite cubre seguridad, aislamiento por salón, agenda y reglas de horario, catálogo, IA, recordatorio, chatbot, pagos y webhook.

## Documentación de la API

- Swagger UI: `/swagger-ui.html`
- OpenAPI JSON: `/v3/api-docs`
- El botón Authorize acepta un JWT con el prefijo `Bearer`.

## Producción

El backend está desplegado en Render con PostgreSQL en Supabase:

- URL pública: `https://sillon-api-zv9v.onrender.com`
- Swagger UI: `https://sillon-api-zv9v.onrender.com/swagger-ui.html`
- OpenAPI JSON: `https://sillon-api-zv9v.onrender.com/v3/api-docs`
- Webhook de Stripe: `https://sillon-api-zv9v.onrender.com/api/pagos/webhook`

La instancia gratuita se suspende por inactividad; la primera petición puede tardar hasta un minuto en responder.

## Estructura

```text
src/main/java/com/devsenior/sillon/
  auth/          Registro, login y JWT
  salon/         Salón, configuración y administración
  servicio/      Catálogo de servicios
  usuario/       Estilistas y usuarios
  cliente/       Clientes
  cita/          Agenda, disponibilidad y estados
  publico/       Catálogo público y reservas
  pago/          Stripe, webhooks y eventos
  ia/            Motor de IA, proveedores y créditos
  chat/          Chatbot y solicitudes de contacto
  compartido/    Errores, reloj y configuración transversal
src/main/resources/prompts/   Prompts de recordatorio y chatbot
postman/                      Colección y entornos de evidencia
```

## Autor

Santiago Aguilera Ardila
