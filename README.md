# JuiceCalc Pro - Formulador de Jugo de Uva

## 📱 Descripción

Aplicación para calcular el volumen de agua necesario en la formulación de jugo de uva, basándose en el balance de grados Brix.

## 🧮 Fórmula Utilizada

La aplicación utiliza el principio de **conservación de sólidos solubles** (balance de masa para azúcares):

```
Σ(Vi × Brixi) = Vtotal × Brix_objetivo
```

### Fórmula Despejada para Volumen de Agua:

```
V_agua = [Σ(Vi × Brixi) - V_actual × Brix_objetivo] / Brix_objetivo
```

O equivalentemente:

```
V_agua = Σ[Vi × (Brixi - Brix_objetivo)] / Brix_objetivo
```

Donde:
- **Vi** = Volumen de cada ingrediente (jugo de uva, concentrado)
- **Brixi** = Grados Brix de cada ingrediente
- **Brix_objetivo** = Grados Brix deseados en el producto final
- **V_agua** = Volumen de agua a agregar (el agua tiene 0° Brix)

## ✨ Características

- ✅ **Funciona 100% offline** (PWA con Service Worker)
- ✅ Cálculo instantáneo del volumen de agua necesario
- ✅ Muestra la fórmula matemática utilizada con valores sustituidos
- ✅ Historial de cálculos guardado localmente
- ✅ Exportación del historial a CSV
- ✅ Interfaz moderna y responsive
- ✅ Sin necesidad de conexión a internet una vez instalada

## 📲 Opciones de Instalación

### Opción 1: PWA (Recomendado - Más Fácil)

1. Abre `index.html` en tu navegador móvil (Chrome/Edge/Samsung Internet)
2. En el menú del navegador, selecciona "Agregar a pantalla de inicio" o "Instalar aplicación"
3. ¡Listo! La app se instalará como una aplicación nativa

### Opción 2: Generar APK con PWA Builder

1. Sube los archivos a un servidor web (puedes usar GitHub Pages gratis)
2. Ve a [PWABuilder.com](https://www.pwabuilder.com/)
3. Ingresa la URL de tu aplicación
4. Genera el APK para Android

### Opción 3: Generar APK con Bubblewrap (Google)

```bash
# Instalar Bubblewrap
npm install -g @anthropic-ai/anthropic/anthropic

# Inicializar proyecto
bubblewrap init --manifest https://tu-url.com/manifest.json

# Generar APK
bubblewrap build
```

### Opción 4: Convertir a APK con Cordova

```bash
# Instalar Cordova
npm install -g cordova

# Crear proyecto
cordova create juicecalc com.juicecalc.app JuiceCalc

# Copiar archivos
cp index.html juicecalc/www/
cp sw.js juicecalc/www/
cp manifest.json juicecalc/www/
cp icon-*.png juicecalc/www/

# Agregar plataforma Android
cd juicecalc
cordova platform add android

# Compilar
cordova build android --release
```

## 📁 Estructura de Archivos

```
juice-formulator/
├── index.html      # Aplicación principal
├── sw.js           # Service Worker (offline)
├── manifest.json   # Manifest PWA
├── icon-192.png    # Ícono 192x192
├── icon-512.png    # Ícono 512x512
├── icon.svg        # Ícono vectorial
└── README.md       # Este archivo
```

## 🔧 Variables de Entrada

| Variable | Descripción | Unidad |
|----------|-------------|--------|
| Volumen de Jugo de Uva | Cantidad de jugo base | Litros |
| Brix del Jugo de Uva | Concentración de azúcar del jugo | °Bx |
| Volumen de Concentrado | Cantidad de concentrado | Litros |
| Brix del Concentrado | Concentración de azúcar del concentrado | °Bx |
| Brix Objetivo | Concentración deseada en producto final | °Bx |

## 📤 Variables de Salida

| Variable | Descripción | Unidad |
|----------|-------------|--------|
| **Output 1** | Volumen de agua a agregar + Fórmula utilizada | Litros |
| **Output 2** | Volumen total del producto final | Litros |

## 💾 Almacenamiento y Exportación

- **Historial local**: Se guarda automáticamente en el navegador (localStorage)
- **Exportación CSV**: Permite descargar el historial completo como archivo CSV
- **Límite**: Últimos 50 registros

## 🌐 Uso Offline

La aplicación funciona completamente sin conexión a internet gracias al Service Worker que cachea todos los recursos necesarios. Una vez que la aplicación se carga por primera vez, puede usarse indefinidamente sin conexión.

## 📄 Licencia

Uso libre para fines educativos y comerciales.

---

Desarrollado con ❤️ para la industria de jugos
