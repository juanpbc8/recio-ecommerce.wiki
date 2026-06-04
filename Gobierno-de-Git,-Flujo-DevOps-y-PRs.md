# 🌿 Gobierno de Git, Flujo DevOps y PRs

Esta página detalla el marco de gobernanza, las políticas de control de versiones y el flujo de integración y despliegue continuo (CI/CD) aplicado al monorepo **recio-ecommerce**. Estas reglas de juego garantizan un historial semántico auditable, previenen colisiones de código y automatizan el ciclo de vida del software con altos estándares de calidad.

---

## 🗺️ 1. Estrategia de Ramificación (Branching Strategy)

Ningún desarrollador de la célula de software tiene permitido realizar cambios de manera directa sobre las ramas perennes. El repositorio opera bajo un modelo adaptado de GitFlow con aislamiento total por características:

### A. Ramas Principales (Protegidas)
* **`main`:** Contiene el código en estado de producción 100% estable. Cualquier integración en esta rama dispara automáticamente el pipeline de despliegue continuo hacia los servidores de distribución.
* **`develop`:** Eje central de integración diaria. Es la rama base donde convergen todas las características completadas y evaluadas por el equipo.

### B. Ramas Efímeras (De Trabajo)
Para crear una nueva tarea, el desarrollador debe situarse en `develop`, sincronizar los últimos cambios e inicializar una rama respetando la siguiente estructura jerárquica rígida:

> **Estructura Obligatoria de Nomenclatura:**
> `tipo/alcance_afectado/breve_descripcion_del_cambio`

* **Tipos válidos:** `feat` (nueva característica), `fix` (corrección de error), `refactor` (optimización de código), `docs` (documentación).
* **Alcances válidos:** `web-store`, `api`, `database`.

#### Ejemplos de nomenclatura correcta:
* `feat/web-store/contacto-envios`
* `refactor/web-store/admin-layout`
* `feat/database/order-snapshot-models`
* `fix/api/auth-cookie-jwt`

---

## 📝 2. Estándar de Mensajes: Conventional Commits con Scopes

Al operar dentro de un monorepo gestionado por **Turborepo**, el uso de **alcances (scopes)** entre paréntesis es estrictamente obligatorio en cada confirmación de cambio. Esto permite mapear qué aplicación o paquete está siendo modificado, facilitando auditorías de historial y la generación automática de changelogs.

### Estructura del Mensaje
```text
tipo(alcance): descripción corta del cambio en minúsculas y verbo en infinitivo
```

### Reglas Rígidas:
1. El mensaje debe ser redactado íntegramente en minúsculas.
2. Debe utilizar verbos en tiempo imperativo o infinitivo (ej. `implementar`, `corregir`, `reestructurar`).
3. El alcance debe coincidir con el nombre del workspace o directorio afectado.

### Catálogo de Ejemplos por Componente:

#### Capa de Cliente (Storefront / Admin Panel)
* `feat(web-store): maquetar vistas de contacto y envios con tokens tailwind v4`
* `refactor(web-store): migrar panel de administracion a subgrupo admin panel`
* `fix(web-store): corregir hydration error en tabla de productos`

#### Capa de Negocio (Backend - NestJS)
* `feat(api): implementar controladores y servicios para el modulo de usuarios`
* `refactor(api): desacoplar dto de validacion para la creacion de ordenes`
* `fix(api): solucionar filtrado de roles en el guardian de autorizacion`

#### Capa de Persistencia (Prisma ORM)
* `feat(database): agregar enumeradores y snapshots de identidad al modelo order`
* `fix(database): corregir indice compuesto en la relacion unica de facturas`

---

## 🔍 3. Protocolo de Pull Requests y Revisión por Pares

La integración de código hacia `develop` está gobernada por el control de calidad en los **Pull Requests (PR)**. Queda terminantemente prohibido realizar un auto-merge.

### Flujo Operativo del PR:
1. El desarrollador publica su rama efímera en la nube: `git push origin feat/web-store/nombre-tarea`.
2. Se abre el PR en la interfaz de GitHub estableciendo como rama base `develop`.
3. El título del PR hereda el estándar de *Conventional Commits* (ej. `feat(web-store): Maquetar sección de FAQs`).
4. **Revisión por pares (Peer Review):** Un compañero del equipo inspecciona el código. Si detecta deudas técnicas o fallas tipográficas, añade comentarios sobre la línea afectada para abrir un debate constructivo.
5. Una vez resueltas las observaciones y tras obtener el estado de aprobación (`Approved`), se ejecuta la fusión final.

*Nota de Gobernanza:* El equipo aplica rigurosidad ante malas prácticas. Si un PR no cumple con las reglas de enrutamiento o nomenclatura física (como sucedió históricamente en el PR #7), el PR es **cerrado/rechazado de forma constructiva**. El código debe corregirse localmente y re-enviarse bajo un nuevo flujo limpio (ej. PR #8), manteniendo el repositorio impecable.

---

## 🚀 4. Flujo DevOps Automatizado (CI/CD)

Nuestra arquitectura cuenta con una tubería automatizada de Integración y Despliegue Continuo construida sobre **GitHub Actions**. Este pipeline garantiza que cada integración en la rama de producción se publique de manera automática en menos de dos minutos y con intervención humana cero.

```text
 [Push a main] ➡️ [GitHub Actions Runner] ➡️ [npm install] ➡️ [turbo run build] ➡️ [GitHub Pages Deploy]
```

### El Pipeline Paso a Paso:
1. **Disparador (Trigger):** El pipeline se despierta de manera automática exclusivamente cuando se detecta un push o un merge aprobado hacia la rama `main`.
2. **Entorno Aislado:** GitHub Actions levanta un contenedor Linux optimizado e inyecta la versión correspondiente de Node.js LTS.
3. **Instalación de Workspaces:** Se ejecuta `npm install`, empaquetando las dependencias compartidas a través del sistema de archivos del monorepo.
4. **Compilación en Tubería (Turborepo):** Se dispara `npm run build`. Turborepo valida las interdependencias de las tareas especificadas en `turbo.json`, asegurando que los tipos inmutables de `@repo/database` se inyecten antes de compilar el cliente.
5. **Exportación Estática:** Al operar el frontend alimentado por datos simulados (*mocks*), Next.js ejecuta el comando `output: 'export'`, compilando la aplicación completa en artefactos HTML/CSS/JS nativos de alta velocidad distribuidos en la carpeta `out/`.
6. **Despliegue Continuo (CD):** GitHub Actions toma la carpeta compilada e inyecta los archivos directamente en el servidor de alojamiento de **GitHub Pages**, actualizando la URL pública de la tienda de ropa de forma inmediata.

---

## 📊 5. Gobernanza del Proyecto: Issues y Tablero de Control

Para evitar desfases entre el código y la planificación ágil, la administración del proyecto está centralizada nativamente en el repositorio mediante tres herramientas core:

* **GitHub Milestones (Hitos):** Bloques cronológicos que agrupan las tareas obligatorias por entregas. El hito `Avance Parcial 2` controla el porcentaje de completitud de la fase de maquetado estático.
* **GitHub Issues:** Cada requerimiento funcional o de infraestructura técnica nace como una incidencia fuertemente documentada, asociándole etiquetas por entorno (`[API]`, `[WEB-STORE]`) y vinculándola a su respectivo Milestone.
* **GitHub Projects (Tablero Kanban Nativo):** El tablero interactivo opera con columnas automatizadas (`To Do`, `In Progress`, `Code Review`, `Done`). Al enlazar los *Issues* con los *Pull Requests*, el flujo de valor se desplaza de forma autónoma. Cuando el líder aprueba un PR, el Issue asociado se cierra y su tarjeta Kanban viaja automáticamente a la columna `Done`, eliminando tareas huérfanas y garantizando que el 100% del software desarrollado esté plenamente justificado en la planeación de la marca.