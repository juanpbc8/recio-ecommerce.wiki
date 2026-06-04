# 📂 Arquitectura del Sistema y Carpetas

Esta página documenta la organización del sistema de archivos y el diseño arquitectónico avanzado implementado en el monorepo de **RECIO - Ecommerce**. La distribución de directorios sigue los principios de alta cohesión, bajo acoplamiento y modularidad extrema para permitir el desarrollo en paralelo de la tienda pública y el panel administrativo.

---

## 🏛️ 1. División Estratégica: Workspaces

Nuestra arquitectura gestionada por **Turborepo** divide el código en dos grandes ecosistemas organizados mediante *Workspaces* nativos de Node.js:

* **`apps/` (Aplicaciones Ejecutables):** Contiene los proyectos de software autónomos que se compilan y despliegan de forma independiente.
* **`packages/` (Paquetes y Módulos Compartidos):** Contiene librerías internas, utilidades y contratos de datos consumidos de forma transversal por las aplicaciones del monorepo.

### Distribución de Módulos Core:
1. **`apps/web-store` (Frontend Unificado):** Aplicación central construida con Next.js 16 (App Router) y Tailwind CSS v4. Alberga tanto el **Storefront** público como el **Panel de Administración** interno mediante grupos de rutas aislados.
2. **`apps/api` (Backend):** Servidor de aplicaciones estructurado en NestJS 11 encargado de procesar la lógica transaccional, autenticación y gestión de inventario *(Módulo en desarrollo activo)*.
3. **`packages/database` (`@repo/database`):** Núcleo centralizado de persistencia de datos relacionales gobernado por Prisma ORM 6.19.

---

## 🌳 2. Árbol de Directorios y Sistema de Rutas

A continuación, se detalla la topología física del repositorio que representa el estado consolidado de la infraestructura del cliente:

```text
apps/web-store/
├── app/                           # Sistema de enrutamiento (App Router)
│   ├── (storefront)/              # GRUPO: Flujo Público de la Tienda (URL raíz: /)
│   │   ├── (asistencia)/          # SUB-GRUPO: Soporte y ayuda al cliente
│   │   │   ├── contacto/
│   │   │   ├── envios-y-devoluciones/
│   │   │   └── preguntas-frecuentes/
│   │   ├── (legal)/               # SUB-GRUPO: Políticas normativas obligatorias
│   │   │   ├── cookies/
│   │   │   ├── politica-de-privacidad/
│   │   │   └── terminos-de-servicio/
│   │   ├── checkout/              # Módulo transaccional de compra (URL: /checkout)
│   │   ├── productos/             # Catálogo y grilla dinámica (URL: /productos)
│   │   ├── profile/               # Panel privado del cliente (URL: /profile)
│   │   ├── layout.tsx             # Layout público (Navbar y Footer de la Tienda)
│   │   └── page.tsx               # Home Page de la Tienda de Ropa Masculina
│   │
│   ├── (admin-panel)/             # GRUPO: Panel de Administración (URL raíz: /admin)
│   │   └── admin/                 # Subcarpeta de enrutamiento físico obligatorio
│   │       ├── layout.tsx         # Layout privado (Sidebar administrativo, sin Navbar público)
│   │       └── page.tsx           # Dashboard de Control Core (URL: /admin)
│   │
│   └── globals.css                # Centralización de Design Tokens y temas Tailwind v4
│
├── components/                    # Biblioteca atómica de componentes de UI
│   ├── admin/                     # Componentes exclusivos del panel (Gráficos, Tablas)
│   ├── storefront/                # Componentes exclusivos de la tienda (Cards, Filtros)
│   └── common/                    # Componentes compartidos (Botones rectos, Inputs)
│
├── hooks/                         # Abstracción de lógica y llamadas de red
└── mocks/                         # Almacenamiento de datos estáticos tipados para offline
```

---

## 🚀 3. Enrutamiento Avanzado de Next.js 16: Arquitectura de Route Groups

Para soportar de manera eficiente dos plataformas masivas (la Tienda y el Administrador) dentro de un único despliegue, se implementó una arquitectura basada en **Route Groups** de primer nivel, utilizando carpetas envueltas en paréntesis: `(storefront)/` y `(admin-panel)/`.

### Justificación Técnica de la Estructura:

#### A. Desacoplamiento Absoluto de Layouts (Navbar / Sidebar)
En desarrollos convencionales, las páginas administrativas heredan por accidente el Navbar de navegación comercial y el Footer legal de la tienda. Al fragmentar la raíz en dos grupos independientes:
* Las rutas dentro de `(storefront)/` se renderizan bajo su propio `layout.tsx` (que inyecta la cabecera elegante de la marca y los enlaces de soporte).
* Las rutas dentro de `(admin-panel)/admin/` utilizan un `layout.tsx` exclusivo, el cual renderiza un panel lateral (*Sidebar*) rígido de gestión de catálogo, órdenes de venta y analíticas de inventario, totalmente limpio de elementos públicos.

#### B. Resolución Limpia de URLs (SEO y Seguridad)
Next.js ignora por completo el nombre de las carpetas con paréntesis al compilar el árbol de enrutamiento físico, garantizando URLs semánticas perfectas:
* El archivo `app/(storefront)/page.tsx` resuelve directamente a la raíz: `recio.com/`
* El archivo `app/(admin-panel)/admin/page.tsx` resuelve de manera ininterrumpida a: `recio.com/admin`

#### C. Sub-agrupación Organizativa del Footer
Dentro del entorno comercial, se aplicó una segunda capa de Route Groups (`(asistencia)/` y `(legal)/`). Esto permite clasificar el "ruido visual" que generan las páginas secundarias de texto plano en subcarpetas lógicas del proyecto, pero forzando a que resuelvan de cara al usuario en rutas limpias de primer nivel (ej. `recio.com/envios-y-devoluciones`, `recio.com/politica-de-privacidad`).

---

## 💾 4. Desacoplamiento de Datos mediante Mocks y Hooks

El directorio de `apps/web-store/` implementa una separación rígida entre la capa visual y la obtención de datos:

* **Directorio `mocks/`:** Almacena objetos de datos simulados (listado de ternos, sacos, guías de tallas), tipados estrictamente bajo los contratos del ORM.
* **Directorio `hooks/`:** Concentra la lógica operativa (ej. `useProducts`, `useAdminSales`). 

### Beneficio para el Ciclo de Vida del Software:
Al aislar la visualización, la célula de desarrollo puede validar la UX comercial y el panel de administración de manera 100% autónoma y offline. Cuando el backend en NestJS esté completado en fases posteriores, **no se modificará una sola línea de las páginas (`page.tsx`) ni de los componentes**; únicamente se reescribirá el interior de los *Custom Hooks* para redirigir el flujo de datos desde los mocks locales hacia llamadas `fetch()` reales a la API REST, garantizando cero reprocesos en el código del cliente.