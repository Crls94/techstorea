# techstorea — Proyecto académico TechStore

Aplicación web de catálogo tecnológico construida con React y Vite para practicar componentes, navegación, consumo de una API y formularios. Esta versión se conserva con finalidad académica y de portafolio; no es una tienda preparada para operar pagos o ventas reales.

## Alcance

- Inicio, presentación de la tienda, catálogo, ofertas y contacto.
- Navegación mediante React Router y página para rutas inexistentes.
- Consulta de productos y ofertas mediante Fetch.
- Validación del formulario de contacto y envío al recurso `/contactos`.
- Estados de carga, error y contenido vacío.

## Tecnologías y estructura

React 19, React Router 7, Vite 8, Tailwind CSS 4 y JSON Server.

| Ruta | Contenido |
|---|---|
| `src/pages/` | Páginas y formularios |
| `src/components/` | Componentes reutilizables |
| `src/services/` | Cliente HTTP y recursos de la API |
| `src/assets/`, `public/` | Recursos visuales |
| `db.json` | Datos del servidor simulado: 10 productos y colección de contactos |
| `package-lock.json` | Dependencias fijadas para instalación reproducible |

## Ejecución

El lockfile exige para Vite Node.js 20.19+ dentro de la rama 20, o 22.12+ en versiones posteriores compatibles.

```bash
git clone https://github.com/Crls94/techstorea.git
cd techstorea
npm ci
```

En una terminal:

```bash
npm run server
```

En otra:

```bash
npm run dev
```

JSON Server escucha en el puerto 3000. Abre la URL que indique Vite.

**Esta variante apunta actualmente a una API alojada en Render**, definida en `src/services/api.js`. Iniciar JSON Server local no cambia ese destino. Para probar exclusivamente en local, ajusta `API_URL` a `http://localhost:3000` antes de usar el formulario. No se verificó la disponibilidad del servicio remoto.

El envío de contactos modifica `db.json` cuando se usa JSON Server local. Emplea exclusivamente datos ficticios y revisa ese archivo antes de publicar cambios.

## Comprobaciones disponibles

```bash
npm run lint
npm run build
```

`npm run preview` permite revisar el frontend compilado; no inicia la API.
No se ejecutaron estas comprobaciones durante la organización documental. El repositorio no define un script `test`.

## Relación con la otra variante

`techstorea` y `techstore-react` son variantes del mismo ejercicio. La comparación de sus archivos en `main` identificó diferencias en Badge, EmptyState, Footer, Loader y la configuración de la API. Se conservan separadas para no perder esas diferencias.

## Límites y mejoras

JSON Server es un backend simulado, no una capa de seguridad. No se declara implementado un checkout, pagos, pedidos comerciales ni autenticación. La URL de API está fijada en código; su parametrización y el manejo del formulario requieren revisión antes de un despliegue real.

Ver [entrega y recomendaciones académicas](docs/ENTREGA_ACADEMICA.md).
