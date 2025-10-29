# Guía de configuración de un entorno Node.js con TypeScript

### 1️⃣ Inicializa el proyecto

Crea una carpeta para tu proyecto y ejecuta:

```bash
npm init -y
```

Esto generará el archivo `package.json` con la configuración base del proyecto.

---

### 2️⃣ Instala las dependencias necesarias

Ejecuta el siguiente comando para instalar los paquetes principales:

```bash
npm install fastify dotenv pg uuid zod
```

Y las dependencias de desarrollo (tipos y herramientas de compilación):

```bash
npm install -D typescript ts-node-dev @types/node @types/pg
```

---

### 3️⃣ Configura TypeScript

Crea la configuración base de TypeScript:

```bash
npx tsc --init --outDir dist/ --rootDir src
```

Esto generará un archivo `tsconfig.json`.

Tu código fuente irá dentro de la carpeta `src/` y el código compilado en `dist/`.

---

### 4️⃣ Ajusta tu script de desarrollo

En tu `package.json`, agrega un script para levantar el servidor con recarga automática:

```json
"scripts": {
    "build": "tsc",
    "start": "node ./dist/index.js",
    "dev": "tsnd --respawn --clear src/index.ts"
},
```

---

### 5️⃣ Ejecuta el servidor

Inicia el proyecto en modo desarrollo:

```bash
npm run dev
```