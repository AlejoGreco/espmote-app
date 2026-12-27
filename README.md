# espmote-app

Aplicación web para el monitoreo remoto de nodos sensores en automatización agrícola. Muestra en tiempo real las mediciones de cada nodo y permite consultar su historial en gráficos.

**Demo:** https://alejogreco.github.io/espmote-app/

## Funcionalidades

- Registro, inicio de sesión con email o Google y recuperación de contraseña.
- Alta y baja de nodos por usuario.
- Tarjetas con los valores actuales de cada nodo, actualizados en tiempo real.
- Gráficos de las mediciones recientes (últimas 100) y del historial por semana, mes o trimestre.
- Rutas protegidas para usuarios autenticados.

### Tipos de nodo con gráficos

| Tipo | Mediciones |
|------|------------|
| 1 | Humedad |
| 2 | Temperatura |
| 3 | Temperatura y humedad |
| 4 | Temperatura, humedad y CO2 |

## Tecnologías

- **Interfaz:** React 18, Material UI, Sass, Framer Motion
- **Estado:** Redux Toolkit
- **Rutas:** React Router 6
- **Formularios:** Formik y Yup
- **Gráficos:** ApexCharts
- **Backend:** Firebase Authentication y Realtime Database

## Instalación

Requiere Node.js, npm y un proyecto de Firebase con Realtime Database y los proveedores de autenticación Email/contraseña y Google habilitados.

```bash
git clone https://github.com/AlejoGreco/espmote-app.git
cd espmote-app
npm ci
```

Crear un archivo `.env` en la raíz del proyecto:

```env
REACT_APP_FIREBASE_API_KEY=tu_api_key
REACT_APP_FIREBASE_DB_URL=https://tu-proyecto.firebaseio.com
```

El resto de la configuración de Firebase está en `src/firebase.js`. Para usar un proyecto propio, reemplazar también esos valores.

Iniciar la aplicación en `http://localhost:3000`:

```bash
npm start
```

## Scripts

| Comando | Descripción |
|---------|-------------|
| `npm start` | Inicia el entorno de desarrollo |
| `npm run build` | Genera la versión de producción en `build/` |
| `npm run deploy` | Compila y publica `build/` en la rama `gh-pages` |

Para publicar en GitHub Pages hay que indicar la ruta base:

```bash
PUBLIC_URL=/espmote-app npm run deploy
```

## Estructura de datos

La aplicación usa estas rutas de Realtime Database:

| Ruta | Contenido |
|------|-----------|
| `users/{userId}/nodes/{nodeId}` | Nodos dados de alta por el usuario (`nodeId`, `name`) |
| `nodos/{nodeId}` | Tipo y últimos valores del nodo |
| `nodos_hist/{nodeId}/{timestamp}` | Historial de mediciones, con el timestamp en milisegundos |

Las mediciones usan el nombre de la variable seguido de un índice, por ejemplo `temp0`, `hum0` o `co20`.

## Estructura del proyecto

```text
src/
├── components/   Componentes de interfaz, formularios y gráficos
├── constants/    Nombres, unidades y filtros
├── hooks/        Autenticación y suscripciones a datos
├── pages/        Vistas de la aplicación
├── store/        Slices y thunks de Redux
├── themes/       Tema de Material UI
└── utils/        Funciones para gráficos, consultas y modales
```

## Estado del proyecto

Las secciones de alarmas, membresía y perfil todavía están en construcción.
