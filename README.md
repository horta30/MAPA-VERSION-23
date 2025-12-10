# 🚵 Mapa Interactivo MTB Arauco V22

[![Versión](https://img.shields.io/badge/versión-22-00e5a0)](https://github.com/horta30/MAPA-MTB-ARAUCO)
[![Estado](https://img.shields.io/badge/estado-producción-success)](https://horta30.github.io/MAPA-MTB-ARAUCO/)

Mapa interactivo de senderos de Mountain Bike en la región de Arauco, Chile. Visualiza rutas de Cross Country (XC) y Downhill (DH) con información detallada y descarga de archivos GPX optimizados para Strava.

## 🌟 Características V22

### ✨ Nuevas Optimizaciones

- **Títulos en MAYÚSCULAS**: Tipografía unificada para mejor legibilidad
- **Íconos de Dificultad**:
  - 🔵 **XC**: Cuadrado azul + "INTERMEDIO"
  - ⚫ **DH**: Doble diamante + "EXIGENTE" / "MUY EXIGENTE"
- **Estructura de 4 líneas**: Información clara y organizada
- **GPX optimizado**: Compatible con Strava, Komoot, Garmin Connect

### 🗺️ Funcionalidades del Mapa

- **14 senderos** (345.7 km totales)
- Zoom adaptativo según nivel de detalle
- Puntos de referencia marcados con pins
- Colores diferenciados por especialidad:
  - 🔵 Azul: Cross Country (XC)
  - ⚫ Negro: Downhill (DH)

### 📱 Panel de Control

- Lista completa de rutas con tarjetas interactivas
- Información en 4 líneas:
  1. **NOMBRE / ESPECIALIDAD** (XC o DH)
  2. **Distancia + Desnivel**
  3. **Ícono + Dificultad**
  4. **Club · Comuna**

### 📥 Descarga de Rutas

- Formato GPX optimizado para móviles
- Compatible con: Strava, Garmin Connect, Komoot, Wikiloc, AllTrails

## 🚀 Uso Rápido

### GitHub Pages

1. **Fork este repositorio**
2. Ve a **Settings → Pages**
3. Selecciona **branch main** y carpeta **/ (root)**
4. Tu mapa estará en: `https://TU-USUARIO.github.io/MAPA-MTB-ARAUCO/`

### Uso Local

```bash
git clone https://github.com/horta30/MAPA-MTB-ARAUCO.git
cd MAPA-MTB-ARAUCO
open index.html
```

## 📁 Estructura

```
MAPA-MTB-ARAUCO/
├── index.html           # Página principal
├── css/styles.css       # Estilos V22
├── js/app.js           # Lógica de aplicación
├── data/trails.js      # Base de datos
├── gpx/                # 14 archivos GPX
├── kmz/                # 14 archivos KMZ
└── rutas.geojson       # GeoJSON
```

## 🛠️ Tecnologías

- MapLibre GL JS v4
- OpenStreetMap
- JSZip
- Vanilla JavaScript
- CSS3

## 📊 Rutas

### Cross Country (9 rutas)
- CICLISMO ZONA 7 - Cauquenes (115 km)
- MAULEN RIDERS - Gorbea (30 km)
- LEFU BIKE - Lebu (28 km)
- Y más...

### Downhill (5 rutas)
- SKILL BIKE - Dichato (3.5 km)
- FUNDO MANCO - Coronel (2.2 km)
- Y más...

## 📱 Compatibilidad

✅ Chrome/Edge/Firefox/Safari 90+  
✅ iOS Safari, Chrome Android  
✅ Desktop, Tablet, Mobile

## 🔄 Versiones

**V22** (Actual) - Títulos MAYÚSCULAS + Íconos de dificultad  
**V21** - GPX optimizado para Strava  
**V20** - Panel optimizado + Leyenda mejorada

## 👤 Autor

**Pablo Horta** - Gravitas Marketing Solutions

---

🚵‍♂️ **¡Buen pedaleo!**
