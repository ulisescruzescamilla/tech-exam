# Tech Exam — Guía de Despliegue

Proyecto full-stack compuesto por dos aplicaciones independientes:

| Carpeta | Tecnología | Puerto |
|---|---|---|
| `tech-exam-back/` | NestJS + Supabase (Postgres/Prisma) + JWT | `3000` |
| `tech-exam-front/` | React 19 + TypeScript + Vite | `5173` |

> **Nota:** El backend debe estar corriendo antes de iniciar el frontend.

---

## 1. Backend (`tech-exam-back`)

### Requisitos previos

- Node.js **20+**
- Supabase CLI instalado globalmente:
  ```bash
  npm install -g supabase
  ```
- Un proyecto en [Supabase](https://supabase.com) (o una instancia local).

### Instalación de dependencias

```bash
cd tech-exam-back
npm install
```

### Variables de entorno

Copia el archivo de ejemplo y rellena tus credenciales de Supabase:

```bash
cp .env.example .env
```

| Variable | Descripción |
|---|---|
| `SUPABASE_URL` | URL de tu proyecto en Supabase |
| `SUPABASE_SERVICE_ROLE_KEY` | Clave de servicio (API Settings en el dashboard) |
| `JWT_SECRET` | Cadena secreta para firmar los tokens JWT |
| `JWT_EXPIRES_IN` | Tiempo de expiración del token, p. ej. `7d` |
| `PORT` | Puerto del servidor (por defecto `3000`) |

### Migraciones de base de datos

Las migraciones se encuentran en `supabase/migrations/`. Aplícalas con:

```bash
supabase db push
```

> Alternativa: pega cada archivo `.sql` de `supabase/migrations/` en el editor SQL del dashboard de Supabase, en orden cronológico (por timestamp).

### Ejecutar la aplicación

```bash
# Desarrollo con recarga automática
npm run start:dev

# Producción
npm run build
npm run start:prod
```

La API queda disponible en `http://localhost:3000`.

### Colección de pruebas (Bruno)

Los endpoints están documentados en la carpeta `bruno/`. Ábrela con la app de escritorio [Bruno](https://www.usebruno.com/):

```bash
cp bruno/environments/local.bru.example bruno/environments/local.bru
```

Selecciona el entorno **local** en Bruno antes de ejecutar las peticiones.

---

## 2. Frontend (`tech-exam-front`)

### Requisitos previos

- Node.js **18+**
- El backend corriendo en `http://localhost:3000` (ver sección anterior).

### Instalación de dependencias

```bash
cd tech-exam-front
npm install
```

### Variables de entorno

```bash
cp .env.example .env.local
```

Edita `.env.local` y configura la URL del backend:

```env
VITE_API_URL=http://localhost:3000/api
```

> En desarrollo, el servidor de Vite actúa como proxy hacia el backend para evitar problemas de CORS; el navegador solo habla con `localhost:5173`.

### Ejecutar la aplicación

```bash
# Desarrollo con HMR (Hot Module Replacement)
npm run dev
```

La app queda disponible en `http://localhost:5173`.

### Build de producción

```bash
npm run build       # genera la carpeta dist/
npm run preview     # sirve el build localmente para verificarlo
```

---

## Resumen de comandos de despliegue

```bash
# --- Backend ---
cd tech-exam-back
npm install
cp .env.example .env          # rellenar variables
supabase db push               # aplicar migraciones
npm run build && npm run start:prod

# --- Frontend (en otra terminal) ---
cd tech-exam-front
npm install
cp .env.example .env.local    # configurar VITE_API_URL
npm run build
npm run preview
```

# Decisiones técnicas

- Permitir que claude analize el proyecto placeholder y a partir de ahí buscar agentes adecuados para definir reglas, buenas prácticas.

- Agregar mis pripias reglas conforme avanzaba el proyecto en CLAUDE.md de manera que indicaba como implementar ciertos componentes y patrones de diseños.

# Que dejaría pendiente

- Implementar entorno en docker para facilitar el despliegue en entornos de desarrollo.

- Aumentar el coverage de las pruebas automatizadas.