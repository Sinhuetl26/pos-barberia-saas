# SYSTECH STUDIO — Prototipo de punto de venta y agenda para barberías

Prototipo funcional de una plataforma para operar una barbería en México: punto de venta (POS), agenda con portal público de reservaciones, control de caja, comisiones, inventario y suscripciones.

> **Estado: prototipo, sin despliegue comercial ni usuarios reales.** No hay una instancia pública en producción ni pilotos con negocios. Las integraciones con Stripe y WhatsApp están implementadas en el código, pero no se han operado en producción.

---

## Qué incluye

- **Punto de venta (POS):** pagos divididos (efectivo, tarjeta, transferencia SPEI), propinas por barbero, cálculo de cambio e impresión térmica en 58 mm y 80 mm con apertura de gaveta.
- **Agenda y portal público `/b/:slug`:** selección de varios servicios, tiempos de buffer entre turnos, lista de espera y cancelación con token criptográfico de 64 caracteres.
- **Recordatorios con WhatsApp Cloud API:** confirmación de cita, recordatorios a las 24 h y 2 h, horario de silencio nocturno y opt-out (`BAJA`).
- **Suscripciones con Stripe Billing:** plan mensual y anual, periodo de prueba de 14 días, webhooks idempotentes y cupón de lanzamiento (`FUNDADOR`).
- **Control de caja:** cortes por turno, arqueo ciego, registro de gastos menores y retiros, y exportación de reportes a CSV/Excel.
- **Comisiones y nómina:** porcentajes por barbero para servicios y productos, liquidación periódica con recibo imprimible.
- **Multi-tenant:** inyección forzosa de `tenantId` en la capa de datos, tokens JWT (HS256) y validación de esquemas con Zod.
- **Documentos legales:** plantillas de Aviso de Privacidad y Términos y Condiciones (pendientes de revisión por un abogado).

---

## Arquitectura del monorepo

```text
pos-barberia-saas/
├── apps/
│   ├── api/                      # Backend REST (Node.js + Express + TypeScript)
│   │   ├── src/
│   │   │   ├── controllers/      # Controladores HTTP
│   │   │   ├── middleware/       # requireAuth (JWT), requireRole, zodValidator, rateLimit
│   │   │   ├── routes/           # Rutas por dominio (auth, pos, citas, crm...)
│   │   │   ├── services/         # Lógica de negocio (ventas, caja, stripe, whatsapp...)
│   │   │   └── index.ts          # Express con Helmet, CORS y healthcheck
│   │   └── package.json
│   │
│   └── web/                      # SPA React 18 + Vite + TailwindCSS
│       ├── src/
│       │   ├── components/       # Navbar, POS, modales
│       │   ├── views/            # Landing, Agenda, POS, CRM, Barberos, Legal, Portal `/b/:slug`
│       │   ├── utils/            # Formateadores MXN y fechas es-MX
│       │   └── api.ts            # Cliente API con autenticación Bearer
│       └── package.json
│
├── packages/
│   └── database/                 # Prisma ORM (Decimales exactos, migraciones)
│       └── prisma/
│           └── schema.prisma
│
├── scripts/                      # Pruebas locales y utilerías operativas
│   ├── test_phase0_security.js
│   ├── test_phase1_financial_and_concurrency.js
│   ├── test_phase2_integrations.js
│   ├── test_phase3_product_suite.js
│   ├── run_all_tests.js          # Ejecutor de las 4 suites
│   ├── backup_restore.ps1        # Respaldo y restauración en Windows
│   └── backup_restore.sh         # Respaldo y restauración en Linux/macOS
│
├── Dockerfile                    # Build multi-stage Node 20 Alpine
├── docker-compose.yml            # PostgreSQL 16 + Redis 7 + API
├── .env.example                  # Plantilla de variables de entorno
└── package.json                  # Scripts de compilación, prueba y desarrollo
```

---

## Inicio rápido en desarrollo local

### Requisitos

- Node.js v18 o v20 LTS
- npm v9 o superior

### 1. Clonar e instalar dependencias

```bash
npm install
```

### 2. Configurar variables de entorno

```bash
cp .env.example .env
```

*(Por defecto, el entorno local usa una base de datos SQLite en `packages/database/prisma/dev.db`).*

### 3. Generar el cliente de base de datos

```bash
npm run db:generate
```

### 4. Iniciar los servidores de desarrollo

En una terminal:

```bash
npm run dev:api     # Backend en http://localhost:3001
```

En otra terminal:

```bash
npm run dev:web     # Frontend en http://localhost:5173
```

---

## Pruebas

El repositorio incluye cuatro scripts de prueba locales (seguridad, finanzas y concurrencia, integraciones y flujo de producto):

```bash
npm test
# o: node scripts/run_all_tests.js
```

También se pueden ejecutar por separado:

```bash
npm run test:phase0   # Seguridad, JWT, bcrypt y aislamiento multi-tenant
npm run test:phase1   # Comisiones, arqueo ciego y concurrencia
npm run test:phase2   # Stripe, WhatsApp Cloud API y tickets térmicos
npm run test:phase3   # Multi-servicio, tokens, CRM y nómina
```

**Estado de las pruebas:** son scripts locales ejecutados con `node`; todavía no están conectados a CI ni usan un runner estándar (Vitest o `node:test`). El conteo de casos (79 en total) lo reporta el propio ejecutor y hay que verificarlo localmente.

---

## Docker

Para levantar PostgreSQL 16, Redis 7 y la API:

```bash
docker compose up -d --build
```

El backend responde en `http://localhost:3001/api/health`. Para detenerlo:

```bash
docker compose down
```

---

## Construcción para producción

```bash
npm run build
```

- El frontend se genera en `apps/web/dist/`.
- El backend se genera en `apps/api/dist/` y se ejecuta con `node apps/api/dist/index.js`.

---

## Respaldos de base de datos

En Windows (PowerShell):

```powershell
powershell -ExecutionPolicy Bypass -File scripts/backup_restore.ps1 -Action backup
```

En Linux/macOS:

```bash
chmod +x scripts/backup_restore.sh
./scripts/backup_restore.sh
```

---

## Notas legales

- El Aviso de Privacidad (`/privacidad`) y los Términos y Condiciones (`/terminos`) son plantillas y **no sustituyen la revisión de un abogado**.
- Antes de publicar, verifica que el correo de contacto (`privacidad@systech.mx`) sea real y que los textos reflejen las condiciones reales del servicio.
- El portal público `/b/:slug` pide una casilla explícita de consentimiento antes de confirmar una reservación.

---

## Próximos pasos

- Desplegar una demo con datos semilla y capturas (o un piloto real en una barbería).
- Migrar las pruebas a un runner estándar y conectarlas a GitHub Actions.
- Revisar textos legales con un profesional.

---

## Licencia

MIT © 2026 Sinhue Buenrostro. Ver [LICENSE](LICENSE).
