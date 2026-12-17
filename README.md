# ⛽ Gasolineras Euskadi

Mapa interactivo de las estaciones de servicio de Euskadi con información actualizada de precios de carburantes.

[![GitHub](https://img.shields.io/badge/GitHub-jsersan%2FgasolinerasEuskadi-181717?logo=github)](https://github.com/jsersan/gasolinerasEuskadi)
[![Licencia](https://img.shields.io/badge/Licencia-GPL--3.0-blue.svg)](LICENSE)
[![HTML5](https://img.shields.io/badge/HTML-5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/es/docs/Web/HTML)
[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/es/docs/Web/JavaScript)
[![Google Maps](https://img.shields.io/badge/Google%20Maps-API-4285F4?logo=googlemaps&logoColor=white)](https://developers.google.com/maps)

![Captura del mapa de gasolineras de Euskadi](gasolineras.png)

## 📋 Descripción

**Gasolineras Euskadi** es una aplicación web sencilla que muestra sobre un mapa de Google todas las estaciones de servicio de Álava, Guipúzcoa y Vizcaya, incluyendo sus precios de gasóleo y gasolina.

El proyecto está pensado para consultar de forma rápida qué gasolinera resulta más económica en cada momento y zona. No requiere backend, base de datos ni proceso de compilación: es una aplicación estática formada por HTML, CSS y JavaScript que consume un fichero JSON con los datos de las estaciones.

La aplicación filtra automáticamente las provincias vascas y coloca un marcador por cada gasolinera. Al hacer clic sobre un marcador se muestra una ventana con el nombre, la dirección, el municipio, la provincia y los precios disponibles.

## ✨ Características

- 🗺️ Mapa interactivo centrado en Euskadi.
- ⛽ Marcadores individuales para cada estación de servicio.
- 💰 Consulta de precios de Gasóleo A, Gasóleo B, Gasolina 95 y Gasolina 98.
- 📍 Filtrado automático de las provincias de Álava, Guipúzcoa y Vizcaya.
- 🪟 Ventana emergente con información detallada de cada gasolinera.
- 📱 Diseño a pantalla completa, adaptable a distintos tamaños de ventana.
- 🚀 Sin dependencias, sin instalación de paquetes y sin build.
- 📦 Datos servidos desde un fichero JSON local.

## 🛠️ Tecnologías utilizadas

| Tecnología | Uso |
|---|---|
| HTML5 | Estructura de la página y contenedor del mapa |
| CSS3 | Estilos basicos y diseño a pantalla completa |
| JavaScript (ES6+) | Carga de datos, creación del mapa y gestión de marcadores |
| Google Maps JavaScript API | Renderizado del mapa, marcadores y ventanas de información |
| JSON | Almacenamiento local de datos de estaciones de servicio |
| XMLHttpRequest | Lectura del fichero `api.gasolineras.json` |

## 📁 Estructura del proyecto

```text
gasolinerasEuskadi/
├── api.gasolineras.json   # Datos de estaciones de servicio y precios
├── app.js                 # Lógica del mapa, marcadores y ventanas de información
├── gasolineras.png        # Captura de pantalla del proyecto
├── index.html             # Página principal y carga de Google Maps
├── LICENSE                # Licencia GPL-3.0
└── README.md              # Documentación del proyecto
```

## 🚀 Puesta en marcha

### Requisitos previos

- Un navegador web moderno (Chrome, Firefox, Edge o Safari).
- Una clave de API de Google Maps JavaScript API.
- Python 3, Node.js o cualquier servidor HTTP local para servir los archivos.

> No es necesario instalar dependencias ni ejecutar `npm install`.

### 1. Clonar el repositorio

```bash
git clone https://github.com/jsersan/gasolinerasEuskadi.git
cd gasolinerasEuskadi
```

### 2. Configurar la clave de Google Maps

Abre el fichero `index.html` y sustituye el valor `apiKEY` por tu clave real:

```html
<script
  type="text/javascript"
  src="https://maps.googleapis.com/maps/api/js?key=TU_API_KEY">
</script>
```

Es recomendable restringir la clave en Google Cloud Console por:

- Dominios o direcciones IP desde las que se va a utilizar.
- API de Maps JavaScript.
- Cuotas y alertas de facturación.

No publiques una clave sin restricciones en un repositorio público.

### 3. Arrancar un servidor local

Debido a que la aplicación carga el JSON mediante `XMLHttpRequest`, conviene servir los archivos por HTTP en lugar de abrir `index.html` directamente con el protocolo `file://`.

Con Python:

```bash
python3 -m http.server 8000
```

Con Node.js:

```bash
npx serve .
```

Después abre:

```text
http://localhost:8000
```

## 🔧 Cómo funciona

1. `index.html` carga la API de Google Maps y el script `app.js`.
2. `app.js` inicializa el mapa centrado en Euskadi.
3. Se solicita el fichero `api.gasolineras.json` mediante `XMLHttpRequest`.
4. Al recibir los datos, se recorren las estaciones de la lista `ListaEESSPrecio`.
5. Solo se conservan las estaciones cuya provincia es `ÁLAVA`, `GUIPÚZCOA` o `VIZCAYA`.
6. Las coordenadas, que llegan con coma decimal, se convierten al formato numérico con punto decimal.
7. Se crea un marcador por estación y se asocia una ventana de información con sus datos.
8. Al pulsar un marcador, se muestra la información de la gasolinera seleccionada.

## 📊 Origen y formato de los datos

Los datos proceden de la API pública de precios de carburantes del Ministerio para la Transición Ecológica y el Reto Demográfico de España, que publica los precios comunicados por las estaciones de servicio.

- API oficial: <https://sedeaplicaciones.minetur.gob.es/ServiciosRESTCarburantes/PreciosCarburantes/EstacionesTerrestres/>
- Formato: JSON.
- Fichero local incluido: `api.gasolineras.json`.

El fichero contiene una propiedad `ListaEESSPrecio` con un array de estaciones. Los campos utilizados por la aplicación son:

| Campo | Descripción |
|---|---|
| `Rótulo` | Nombre comercial de la estación de servicio |
| `Dirección` | Dirección postal |
| `Municipio` | Municipio donde se encuentra |
| `Provincia` | Provincia de la estación |
| `Latitud` | Latitud en formato decimal |
| `Longitud (WGS84)` | Longitud en formato decimal |
| `Precio Gasoleo A` | Precio del Gasóleo A |
| `Precio Gasoleo B` | Precio del Gasóleo B |
| `Precio Gasolina 95 Protección` | Precio de la Gasolina 95 |
| `Precio Gasolina 98` | Precio de la Gasolina 98 |

> Los precios se muestran tal y como aparecen en el fichero de datos. La aplicación no realiza conversiones ni cálculos adicionales.

## 🗺️ Configuración del mapa

El mapa se inicializa en `app.js` con las siguientes coordenadas y nivel de zoom:

```javascript
const LatLong = {
    lat: 42.85,
    lng: -2.6667
};

this.mapa = new google.maps.Map(document.getElementById("mapa"), {
    center: LatLong,
    zoom: 14
});
```

Puedes modificar `lat`, `lng` y `zoom` para adaptar la vista inicial a otra comunidad o zona.

## 🎨 Personalización

### Cambiar el icono de los marcadores

En `app.js`:

```javascript
var iconBase = "http://maps.google.com/mapfiles/ms/micons/";
var icons = {
    gasolinera: {
        name: "gasolinera",
        icon: iconBase + "gas.png"
    }
};
```

Puedes sustituir la URL por un icono propio o por un marcador SVG.

### Añadir otra provincia

Localiza el filtro de provincias en `app.js`:

```javascript
if ((provincia === 'ÁLAVA') ||
    (provincia === 'GUIPÚZCOA') ||
    (provincia === 'VIZCAYA')) {
```

Añade las provincias deseadas respetando exactamente el nombre que devuelve la API.

### Cambiar el fichero de datos

Modifica la variable `fichero` al principio de `app.js`:

```javascript
let fichero = "api.gasolineras.json";
```

## 🌐 Despliegue

Al tratarse de una web estática, puede publicarse en cualquier servicio de alojamiento de archivos estáticos:

- GitHub Pages.
- Netlify.
- Vercel.
- Cloudflare Pages.
- Un servidor web propio con Nginx o Apache.

Pasos generales para GitHub Pages:

1. Sube los cambios a la rama principal.
2. Entra en **Settings → Pages** del repositorio.
3. Selecciona la rama y la carpeta raíz.
4. Guarda la configuración y espera a que se publique el sitio.
5. Restringe la clave de Google Maps al dominio de GitHub Pages.

## ⚠️ Limitaciones y notas técnicas

- La aplicación depende completamente de Google Maps JavaScript API.
- La clave incluida en el código debe sustituirse antes de usar el proyecto.
- El fichero JSON es una instantánea estática: los precios no se actualizan solos.
- Para mantener los precios al día es necesario volver a descargar el JSON desde la API oficial.
- El filtro de provincias usa los nombres exactos `ÁLAVA`, `GUIPÚZCOA` y `VIZCAYA`.
- Las coordenadas deben convertirse de coma a punto decimal antes de pasarlas a Google Maps.
- El proyecto no incluye pruebas automatizadas ni proceso de compilación.

## 🧭 Posibles mejoras

- [ ] Actualización automática de precios mediante un script o GitHub Actions.
- [ ] Búsqueda por municipio, marca o precio máximo.
- [ ] Filtros por tipo de carburante.
- [ ] Ordenación de gasolineras por precio.
- [ ] Geolocalización del usuario y cálculo de la ruta.
- [ ] Clústeres de marcadores para mejorar el rendimiento.
- [ ] Diseño responsive con panel lateral de resultados.
- [ ] Modo oscuro.
- [ ] Sustituir `XMLHttpRequest` por `fetch`.
- [ ] Externalizar la clave de API y la configuración.
- [ ] Añadir pruebas y validación del JSON.

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Para proponer una mejora:

1. Haz un fork del repositorio.
2. Crea una rama con un nombre descriptivo:

```bash
git checkout -b feature/nueva-funcionalidad
```

3. Realiza los cambios y prueba la aplicación en local.
4. Haz commit de tus cambios:

```bash
git commit -m "Añade nueva funcionalidad"
```

5. Sube la rama:

```bash
git push origin feature/nueva-funcionalidad
```

6. Abre una pull request describiendo el cambio.

También puedes abrir una issue para reportar errores, sugerir mejoras o comentar cualquier aspecto del proyecto.

## 📄 Licencia

Este proyecto se distribuye bajo la licencia **GNU General Public License v3.0**. Consulta el fichero [LICENSE](LICENSE) para obtener el texto completo.

## 👤 Autor

**jsersan**

- GitHub: [@jsersan](https://github.com/jsersan)
- Repositorio: [jsersan/gasolinerasEuskadi](https://github.com/jsersan/gasolinerasEuskadi)

## ⚖️ Aviso legal

Este proyecto es una herramienta independiente y no está afiliado al Gobierno Vasco ni al Ministerio para la Transición Ecológica y el Reto Demográfico. Los datos de precios pertenecen a sus organismos emisores y deben verificarse siempre en la fuente oficial o en la propia estación de servicio antes de tomar cualquier decisión de repostaje.

---

Hecho con ❤️ para facilitar la búsqueda de gasolineras económicas en Euskadi.
