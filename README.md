<p align="center">
  <img src=".github/images/fast-foody-banner.webp" alt="Fast Foody — app fullstack para gestionar pedidos de comida rápida" width="100%" />
</p>

<h1 align="center">Fast Foody</h1>

<p align="center">
  <strong>App fullstack para gestionar el catálogo y los pedidos de un restaurante de comida rápida, de la creación a la entrega.</strong><br/>
  <em>API REST hexagonal + frontend React, con autenticación por roles y demo desplegada.</em>
</p>

<p align="center">
  <a href="https://icruzdaniel.github.io/fast-foody/"><img alt="Demo en vivo" src="https://img.shields.io/badge/demo-en%20vivo-brightgreen" /></a>
  <a href="https://github.com/iCruzDaniel/fast-foody/actions"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/iCruzDaniel/fast-foody/deploy-gh-pages.yml?label=build" /></a>
  <img alt="Tests: 114 passing" src="https://img.shields.io/badge/tests-114%20passing-brightgreen" />
  <img alt="TypeScript strict" src="https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white" />
  <img alt="Node 20+" src="https://img.shields.io/badge/Node.js-20%2B-339933?logo=nodedotjs&logoColor=white" />
</p>

**Demo:** [App web](https://icruzdaniel.github.io/fast-foody/) · **API:** [fast-foody.vercel.app/api/v1](https://fast-foody.vercel.app/api/v1) · **Stack:** Node.js · TypeScript · Express · React · PostgreSQL/Upstash

---

## El problema

Un restaurante de comida rápida necesita controlar su menú y el ciclo de vida de cada pedido sin mezclar reglas de negocio con la infraestructura. Este proyecto resuelve ese flujo con una API de dominio claro y una interfaz web por roles, y sirve como base práctica para cambiar persistencia o despliegue sin tocar la lógica central.

## Qué hace

- Publica un catálogo de productos con categoría, precio y disponibilidad.
- Crea pedidos y los lleva por estados estrictos: pendiente, confirmado, en preparación, listo, entregado o cancelado.
- Calcula totales con dinero en centavos y congela nombre/precio de cada ítem al momento del pedido.
- Separa experiencias por rol: cliente (menú, carrito, seguimiento) y staff/admin (consola, cocina, productos).
- Protege la sesión con JWT en cookie `httpOnly` y control de acceso por rol (RBAC).
- Permite cambiar el adaptador de persistencia (`memory`, `postgres`, `upstash`) sin modificar dominio ni casos de uso.

## Prueba visual

```mermaid
flowchart LR
  C[Cliente] --> M[Menú y carrito]
  M --> O[Pedido PENDING]
  O --> K[Cocina / Staff]
  K --> S[CONFIRMED → PREPARATION → READY]
  S --> D[DELIVERED]
  O -.-> X[CANCELLED]
```

> Prueba rápida: abre la [demo](https://icruzdaniel.github.io/fast-foody/), entra en Login y usa **Autologin Cliente** o **Autologin Staff Admin** (datos sembrados).

## Stack

| Capa | Tecnología | Por qué |
|------|------------|---------|
| Backend | Node.js 20+, TypeScript strict, Express | API REST tipada y simple de desplegar como función serverless. |
| Dominio | DDD + Arquitectura Hexagonal | Reglas de negocio aisladas de frameworks y de la base de datos. |
| Datos | Prisma/PostgreSQL, Upstash Redis, InMemory | Mismo contrato de repositorio; Upstash encaja en serverless, Postgres en dev real. |
| Frontend | React 19, Vite, Tailwind CSS v4 | UI rápida por roles que consume la API con `fetch` y cookies de sesión. |
| Calidad | Zod, Vitest (114 pruebas) | Validación en bordes y regresión de dominio/casos de uso. |
| Infra | Docker, Vercel, GitHub Pages, GitHub Actions | Ejecución local reproducible y despliegue automático en cada push a `main`. |

## Arquitectura

```mermaid
flowchart LR
  U[Cliente / Staff] --> FE[React app]
  FE --> API[Express API /api/v1]
  API --> APP[Use cases]
  APP --> DOM[Domain: Order · Product · Auth]
  APP --> PORTS[Ports]
  PORTS --> MEM[(InMemory)]
  PORTS --> PG[(PostgreSQL/Prisma)]
  PORTS --> REDIS[(Upstash Redis)]
```

La dependencia va hacia adentro (`domain ← application ← infrastructure`): el dominio no importa Express, Prisma ni Redis. La composición se resuelve en un único container.

## Cómo ejecutarlo

```bash
# 1. Instalar dependencias
npm install

# 2. Levantar la API sin base de datos (modo memoria)
PERSISTENCE_DRIVER=memory npm run dev

# 3. (Opcional) Levantar el frontend
cd frontend && npm install && npm run dev
```

> Demo: [icruzdaniel.github.io/fast-foody](https://icruzdaniel.github.io/fast-foody/). Credenciales sembradas: admin `admin / admin123` · cliente `+57 (555) 123-4567 / customer123`. Con Docker (API + PostgreSQL): `docker compose -f docker/docker-compose.yml up`.

## Decisiones técnicas

- **Reglas de negocio aisladas → hexagonal + DDD.** `Order`, `Money` y las transiciones de estado viven en dominio; cambiar de Express/DB no reescribe reglas. Costo: más archivos y mapeos.
- **Persistencia intercambiable → puertos con 3 adaptadores.** `memory` para tests/dev rápido, `postgres` para persistencia relacional, `upstash` para demo serverless. Costo: mantener paridad entre adaptadores.
- **Dinero seguro → `Money` en centavos enteros.** Evita errores de punto flotante y mezcla de monedas; el total se calcula, no se guarda como campo mutable.
- **Auth real sin exponer tokens → JWT en cookie `httpOnly` + RBAC.** El frontend usa `credentials: 'include`; CORS se restringe por origen. Costo: configurar origen/cookies correctamente entre dominios.
- **Deploy serverless estable → bundle con esbuild + Vercel Build Output API.** Resuelve aliases de TS y registra la función después del build, evitando el 404 por snapshot previo.

## Estado

- **Funciona hoy:** catálogo, ciclo completo de pedidos, auth por roles, 114 pruebas pasando, demo en GitHub Pages + Vercel.
- **Siguiente:** agregar tests de `auth`, integrar frontend 100% contra API en todos los flujos y añadir CI de tests en PR. Licencia: sin archivo `LICENSE` declarado.

## Contacto

[GitHub](https://github.com/iCruzDaniel) · [Repositorio](https://github.com/iCruzDaniel/fast-foody) · [Demo](https://icruzdaniel.github.io/fast-foody/)
