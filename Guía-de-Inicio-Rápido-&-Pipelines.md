# 🚀 Guía de Inicio Rápido & Pipelines (Turborepo)

Esta página contiene el protocolo obligatorio de aprovisionamiento para poner en marcha el entorno de desarrollo local del monorepo **recio-ecommerce**. Gracias a la orquestación de **Turborepo**, el ciclo de vida de los comandos y la generación de tipos está completamente automatizada a través de tuberías (*pipelines*) optimizadas con almacenamiento en caché.

---

## 📋 1. Prerrequisitos del Entorno

Antes de clonar el repositorio, asegúrate de tener instaladas las siguientes herramientas en tu sistema local:
* **Node.js:** Versión LTS activa (v22+ o v24+ recomendada).
* **Git:** Configurado globalmente con tu identidad estudiantil.
* **PostgreSQL:** Instancia nativa local ejecutándose en tu sistema operativo (asegúrate de conocer tu usuario, contraseña y puerto por defecto `5432`).

---

## 🔑 2. Clonación y Configuración de Variables

Sigue esta secuencia de comandos para descargar el monorepo e instalar el árbol jerárquico de dependencias compartidas (*Workspaces*):

```bash
# 1. Clonar el repositorio oficial
git clone https://github.com/juanpbc8/recio-ecommerce.git

# 2. Ingresar al directorio raíz
cd recio-ecommerce

# 3. Instalar las dependencias de todas las aplicaciones y paquetes
npm install
```

### Configuración del Entorno de Datos (`.env`)
La capa de persistencia administrada por **Prisma 6.19** requiere un contrato de conexión inmutable. Debes mapear tu base de datos PostgreSQL nativa local duplicando el archivo de ejemplo ubicado en el workspace de datos:

1. Navega a `packages/database/`.
2. Crea un archivo llamado `.env` basándote en `.env.example`.
3. Reemplaza los credenciales con los parámetros de tu PostgreSQL local:

```env
DATABASE_URL="postgresql://usuario:password@localhost:5432/recio_db?sslmode=disable"
```
*(Nota: Cambiar `sslmode=require` a `sslmode=disable` para ejecuciones locales nativas donde no se implementen certificados SSL intermedios).*

---

## 💾 3. Inicialización de la Base de Datos (Prisma)

No necesitas ingresar a pgAdmin para estructurar las tablas de la tienda de ropa masculina. El monorepo cuenta con scripts delegados en la raíz que se comunican con Turborepo para sincronizar tu esquema relacional:

```bash
# 1. Empujar el esquema conceptual inmutable hacia tu motor PostgreSQL local
npm run db:push

# 2. Generar los tipos inmutables de TypeScript para el Frontend/Backend
npm run db:gen
```

Si tus compañeros han integrado nuevas migraciones al repositorio a través de Git, puedes aplicar los cambios de forma controlada mediante:
```bash
npm run db:migrate
```

### 📊 Inspección Visual de Datos (Prisma Studio)
Si deseas auditar visualmente los registros de productos, carritos o perfiles de clientes como si fuera una hoja de cálculo, ejecuta:
```bash
npm run db:studio
```
*Esto levantará un panel administrativo local en el puerto `5555` de tu navegador.*

---

## 🛠️ 4. Ciclo de Vida del Desarrollo Diario

Una vez inicializados los tipos y la persistencia, el comando principal para encender todo el ecosistema de **RECIO** en modo de desarrollo es:

```bash
npm run dev
```

Si deseas validar que el proyecto compila perfectamente sin errores tipográficos antes de abrir un Pull Request hacia la rama `develop`, ejecuta el comando de construcción global:
```bash
npm run build
```

---

## 🧠 5. Ingeniería del Pipeline: Explicación de `turbo.json`

Nuestra arquitectura utiliza una configuración rígida en `turbo.json` para definir la interdependencia técnica de las tareas. Esto garantiza un entorno robusto y evita reprocesos de compilación:

### Estructura de Tareas (`tasks`) Analizada:

#### A. Generación de Contratos (`db:gen`)
```json
"db:gen": {
  "inputs": ["prisma/schema.prisma"],
  "outputs": ["generated/**"],
  "cache": true
}
```
* **Explicación:** Esta tarea monitorea únicamente el archivo `schema.prisma`. Si el esquema no ha cambiado, Turborepo **no vuelve a compilar los tipos**, sino que los extrae instantáneamente de la caché global (`cache: true`), acelerando el flujo de trabajo del equipo.

#### B. Compilación de Aplicaciones (`build`)
```json
"build": {
  "dependsOn": ["^build", "^db:gen"],
  "outputs": [".next/**", "dist/**"]
}
```
* **Explicación:** La directiva `dependsOn` con el prefijo `^` le indica a Turborepo que el Frontend (`web-store`) y el Backend (`api`) **no pueden compilarse** si primero no se ha completado la tarea `db:gen` en los paquetes de los que dependen. Esto blinda al monorepo contra errores de tipos huérfanos durante la exportación estática de Next.js.

#### C. Resiliencia y Desarrollo Fuera de Línea (`dev`)
```json
"dev": {
  "dependsOn": ["^db:gen"],
  "cache": false,
  "persistent": true
}
```
* **Explicación:** Al establecer que `dev` depende de `^db:gen`, el entorno se vuelve sumamente resiliente. Una vez que los tipos de TypeScript han sido generados en la carpeta `generated/**`, el equipo puede trabajar en el maquetado estático del Storefront consumiendo datos simulados (*mocks*) de forma totalmente **segura y offline**. Si un desarrollador apaga su motor PostgreSQL local, la aplicación de Next.js **no fallará al compilar**, permitiendo avanzar de forma fluida y sin fricciones.