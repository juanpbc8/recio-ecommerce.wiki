# Bienvenid@ a la Wiki de RECIO - Ecommerce 👔

Bienvenido a la documentación centralizada del ecosistema técnico de **RECIO**, una plataforma de comercio electrónico de alta gama orientada al sector retail de moda masculina minimalista y elegante. 

Este espacio ha sido diseñado como la **fuente única de verdad** para los desarrolladores de la célula de software, garantizando que tanto las reglas de arquitectura, los contratos de datos y las metodologías de gobernanza ágil estén completamente transparentadas y alineadas con los más altos estándares de la industria.

---

## 🏗️ Filosofía de Arquitectura: El Monorepo

**RECIO** no se concibe como un conjunto de aplicaciones dispersas. El sistema completo está unificado bajo una arquitectura de **Monorepo** orquestada de forma eficiente por **Turborepo**. 

Esta decisión arquitectónica estratégica nos proporciona:
* **Aislamiento y Desacoplamiento Real:** Las aplicaciones cliente (`web-store`) y servidor (`api`) viven en entornos aislados pero comparten un único historial de control de versiones.
* **Contratos de Datos Inmutables:** Los esquemas y tipos autogenerados de la base de datos se centralizan en un paquete modular distribuible hacia las demás aplicaciones del monorepo, asegurando *End-to-End Type Safety* (Tipado estricto de extremo a extremo).
* **Optimización del Pipeline:** Compilaciones y ejecuciones ultrarrápidas mediante el sistema de almacenamiento en caché inteligente de Turborepo.

---

## 🛠️ Stack Tecnológico Integrado

El ecosistema de software está compuesto por tecnologías modernas de última generación, fuertemente tipadas bajo TypeScript:

* **Frontend (Storefront):** Next.js 16 (App Router) estilizado bajo utilidades y tokens de diseño rígidos con Tailwind CSS v4.
* **Backend (API REST):** NestJS 11 configurado bajo una arquitectura modular y escalable por inyección de dependencias *(Módulo planificado en desarrollo activo)*.
* **Capa de Persistencia:** Prisma ORM v6.19 mapeando un motor relacional PostgreSQL inmutable.
* **Orquestación de Entorno:** Turborepo administrando Workspaces independientes de Node.js.

---

## 📖 Menú de Navegación del Proyecto

Para explorar a profundidad la implementación técnica, los estándares de código y las metodologías de trabajo en equipo aplicadas en este avance, navega a través de las siguientes secciones de la Wiki:

### 🚀 [1. Guía de Inicio Rápido & Pipelines](Guía-de-Inicio-Rápido-&-Pipelines)
*Aprende a clonar el proyecto, levantar el entorno local, sincronizar la base de datos con Prisma y comprender el funcionamiento del pipeline de caché de `turbo.json`.*

### 📂 [2. Arquitectura del Sistema y Carpetas](Arquitectura-del-Sistema-y-Carpetas)
*Explora la distribución de los Workspaces de Turborepo (`web-store`, `api`, `@repo/database`) y la técnica avanzada de Route Groups empleada para limpiar el enrutamiento del pie de página.*

### 💾 [3. Modelo de Datos y Tipado Estricto](Modelo-de-Datos-y-Tipado-Estricto)
*Inspecciona la inmutabilidad de los contratos de datos definidos en el esquema relacional y cómo se distribuyen los tipos de TypeScript autogenerados por el monorepo.*

### 🌿 [4. Gobierno de Git, Flujo DevOps y PRs](Gobierno-de-Git,-Flujo-DevOps-y-PRs)
*Conoce las reglas de juego del equipo: el patrón de nomenclatura de ramas, el estándar de Conventional Commits, la automatización de GitHub Projects y el control de calidad mediante revisiones por pares en los Pull Requests.*

---

> 💡 **Nota de Contribución:** Si eres un desarrollador recién incorporado al equipo, dirígete de manera obligatoria a la sección de **Guía de Inicio Rápido** para aprovisionar tu entorno local en menos de 5 minutos de forma segura.