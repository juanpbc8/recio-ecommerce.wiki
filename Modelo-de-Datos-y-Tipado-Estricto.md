# 💾 Modelo de Datos y Tipado Estricto

Esta página describe la arquitectura de persistencia de **RECIO - Ecommerce**, detallando el modelado de datos relacional diseñado en **Prisma ORM 6.19** para PostgreSQL. El esquema no solo define la estructura física de las tablas de la base de datos, sino que actúa como la **única fuente de verdad** para garantizar un tipado estricto extremo a extremo (*End-to-End Type Safety*) en todo el monorepo.

---

## 🏗️ 1. Generación Desacoplada de Tipos

A nivel de configuración, el esquema altera el comportamiento por defecto de Prisma para adaptarlo a la infraestructura modular de Turborepo:

```prisma
generator client {
  provider = "prisma-client-js"
  output   = "../generated/prisma"
}
```

### Justificación Técnica de Nivel Senior:
Por defecto, Prisma instala sus tipos dentro de la carpeta global `node_modules/.prisma/client`. En un entorno de monorepo, esto puede ocasionar colisiones de dependencias o problemas de resolución de módulos entre proyectos cruzados. Al forzar el `output` hacia `../generated/prisma`, el paquete `@repo/database` encapsula e independiza por completo sus artefactos compilados. Esto permite que Next.js (`apps/web-store`) importe interfaces inmutables directamente desde el Workspace de base de datos sin fricciones en el compilador.

---

## 🚀 2. Patrones Avanzados de Modelado Analizados

El esquema relacional de RECIO implementa reglas de negocio maduras esenciales para una plataforma de comercio electrónico moderna, segura y de alto rendimiento:

### A. El Patrón Snapshot en Órdenes (Inmutabilidad Histórica)
Un error crítico de principiante es hacer que la orden (`Order`) dependa dinámicamente de las relaciones con el usuario (`User`) o que el precio dependa del producto (`Product`). Si un usuario actualiza su número de DNI o la tienda cambia el precio de un terno de S/ 450 a S/ 500, las órdenes del pasado se corromperían legal y contablemente.

Para mitigar esto, nuestro modelo implementa **Snapshots de Datos**:
* **`Order`**: Captura los datos exactos del cliente al momento exacto de la compra (`customerFirstName`, `customerDocType`, `customerDocNum`, `customerPhone`).
* **`OrderItem`**: Almacena el campo `priceAtPurchase`. Si el valor comercial del producto varía mañana, la contabilidad histórica de la transacción permanece intacta.
* **`OrderAddress`**: Guarda de forma aislada la dirección física exacta de entrega y el contacto del receptor para el operador logístico (*courier*), desacoplándose de las direcciones del perfil del cliente.

### B. Soporte para Compras como Invitado (*Guest Checkout*)
En la industria del Retail, forzar al usuario a registrarse antes de pagar destruye la tasa de conversión. El modelo de RECIO soporta nativamente el flujo transaccional para invitados:

```prisma
model Order {
  id     Int   @id @default(autoincrement())
  userId Int?  @map("user_id") // Opcional (Int?)
  user   User? @relation(fields: [userId], references: [id])
}
```
Al definir `userId` como un campo opcional (`Int?`), la plataforma permite procesar compras rápidas sin requerir una cuenta previa. Si el cliente decide registrarse posteriormente utilizando el mismo correo, el sistema del backend podrá unificar el historial de manera limpia.

### C. Estructura de Catálogo para Moda Masculina (Variantes e Imágenes)
Al tratarse de una tienda de ropa de lujo, una sola prenda (ej. *Saco Slim Fit*) posee múltiples variaciones de stock dependiendo de su talla y color. El esquema resuelve esto mediante un desacoplamiento en tres niveles:
1. **`Product`**: Define los metadatos globales del artículo (nombre, descripción base, slug único para SEO y banderas comerciales como `isNew` u `isOnSale`).
2. **`ProductVariant`**: Controla de forma granular el identificador único de inventario (`sku`), el nivel de `stock` físico, el `color` y la `size` (talla). Las órdenes de compra (`OrderItem`) se enlazan directamente a esta variante y no al producto general.
3. **`ProductImage`**: Soporta galerías dinámicas. El campo `variantColor` permite que, cuando el usuario filtre o seleccione un color específico en el Storefront, Next.js filtre las imágenes correspondientes para renderizar únicamente las fotografías de la prenda en el tono seleccionado (ej. Azul Marino o Gris Oxford).

### D. Relación Recursiva (Jerarquía de Categorías)
Para soportar navegación facetada (ej. *Ropa > Sastrería > Sacos*), el modelo `Category` implementa una auto-referencia o relación recursiva:

```prisma
model Category {
  id       Int        @id @default(autoincrement())
  parentId Int?       @map("parent_id")
  parent   Category?  @relation("CategoryToCategory", fields: [parentId], references: [id])
  subCategories Category[] @relation("CategoryToCategory")
}
```
Esto permite un crecimiento infinito del árbol de navegación del catálogo de ropa sin necesidad de alterar la estructura física de la base de datos.

### E. Localización Normativa: Facturación Electrónica
Para cumplir con las normativas tributarias (Perú / SUNAT), el modelo `Invoice` se acopla de manera única (`1-to-1`) con `Order`, soportando:
* Tipos parametrizados mediante Enums (`BOLETA` o `FACTURA`).
* Validación rígida de unicidad mediante un índice compuesto: `@@unique([serie, number])`, bloqueando la existencia de comprobantes duplicados en el servidor.
* Soporte para almacenamiento descentralizado del archivo fiscal (`pdfUrl`) y firma digital (`hashCode`).

---

## 🎨 3. Consumo de Tipos en el Frontend (`web-store`)

Gracias a las tuberías de Turborepo y a la exportación forzada, los desarrolladores de la capa cliente consumen interfaces nativas directamente para estructurar los datos simulados (*mocks*). Esto blinda al equipo contra datos inconsistentes:

```typescript
// apps/web-store/mocks/products.ts
// Consumo directo del contrato de datos inmutables de la Base de Datos en el Cliente
import { Product, ProductStatus } from '@repo/database/generated/prisma';

export const MOCK_PRODUCTO_DESTACADO: Product = {
  id: 101,
  name: "Camisa Oxford Minimalist White",
  description: "Corte entallado, algodón egipcio de alta gama.",
  slug: "camisa-oxford-minimalist-white",
  status: ProductStatus.ACTIVE,
  isNew: true,
  isOnSale: false,
  price: new Decimal(289.00),
  originalPrice: null,
  categoryId: 4,
  createdAt: new Date(),
  updatedAt: new Date()
};
```

### Rendimiento y Optimización de Consultas (Indexación)
Para asegurar velocidades de carga inferiores a un segundo en el Storefront (vital para el posicionamiento SEO), el esquema define índices de base de datos (`@@index`) en las columnas de mayor consulta por filtros:
* `@@index([isNew])` y `@@index([isOnSale])` en `Product` para alimentar instantáneamente las secciones de novedades y promociones de la Home Page.
* `@@index([color])` en `ProductVariant` y `@@index([variantColor])` en `ProductImage` para optimizar los tiempos de respuesta del catálogo cuando el cliente aplique filtros de color.
```