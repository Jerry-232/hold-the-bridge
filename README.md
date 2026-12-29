# Hold the Bridge

Prototipo jugable v1: híbrido de construcción de puentes y defensa con torres.
Construye un puente sobre el cañón para que crucen los camiones aliados de
suministros y defiéndelo con torres de las oleadas enemigas (buggies y drones).
Pensado para móvil en horizontal, con interfaz en español e inglés (botón ES/EN).
Zoom de la escena de 1× a 3,5× con pinza de dos dedos o con la barra
deslizadora vertical del lateral derecho (+ arriba, − abajo, ⌂ para la vista
completa). Con zoom, arrastrar con un dedo sobre la escena desplaza la vista;
un toque corto sigue construyendo.
El botón fijo **Borrar** de la barra inferior retira vigas o torres tocándolas,
con reembolso completo en fase de construcción. Si pierdes una oleada,
«Modificar y reintentar» restaura el puente y las torres tal como estaban al
empezar esa oleada, reparados y con el mismo dinero; «Empezar de cero» limpia
todo y devuelve el presupuesto inicial.

Todo el juego está en un único archivo `index.html`, sin dependencias externas
ni assets: HTML, CSS y JavaScript en línea. El progreso (niveles desbloqueados,
estrellas, récords e idioma) se guarda en `localStorage` del navegador.

## Probarlo en local

Abre `index.html` directamente en el navegador, o sírvelo con cualquier
servidor estático:

```sh
cd hold-the-bridge
python3 -m http.server 8000
# abre http://localhost:8000 en el navegador (en horizontal si es el móvil)
```

## Publicarlo en GitHub Pages

1. Crea un repositorio público en GitHub llamado `hold-the-bridge`.
2. Sube `index.html` (y este `README.md`) a la rama `main`, en la raíz.
3. En el repositorio ve a **Settings → Pages** y en *Build and deployment*
   elige **Deploy from a branch**, rama `main`, carpeta `/ (root)`.
4. Al cabo de un minuto el juego estará en
   `https://<tu-usuario>.github.io/hold-the-bridge/`.

No necesita compilación ni servidor: es un sitio estático, así que también
funciona tal cual en cualquier otro alojamiento estático.
