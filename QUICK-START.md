# 🚀 Guía de Instalación Rápida - RELY

## ⚡ Inicio Rápido (3 minutos)

### Paso 1: Descargar el Proyecto

Ya tienes el proyecto completo en: `rely-landing-web/`

### Paso 2: Instalar Dependencias

```bash
cd rely-landing-web
npm install
```

**Tiempo estimado**: ~1-2 minutos (depende de tu conexión)

### Paso 3: Iniciar Servidor

```bash
npm run dev
```

### Paso 4: Abrir en Navegador

Abre [http://localhost:3000](http://localhost:3000)

**¡Listo! Tu landing RELY está funcionando. 🎉**

---

## 📋 Estructura del Proyecto

```
rely-landing-web/
├── app/
│   ├── components/          # Todos los componentes React
│   │   ├── header.js       # Navegación fixed con blur
│   │   ├── hero.js         # Hero principal con phone mockup
│   │   ├── hero2.js        # Sección inversión con pug
│   │   ├── hero3.js        # Sección tarjeta
│   │   ├── trade.js        # Panel trading con charts
│   │   └── footer.js       # Footer con newsletter
│   ├── globals.css         # Estilos globales + animations
│   ├── layout.js           # Layout y metadata
│   └── page.js             # Página principal
├── public/
│   └── img/                # Imágenes
│       ├── logo.svg        # Logo RELY
│       ├── phone-mockup.png
│       ├── pug-mascot.png
│       └── cards.png
├── package.json            # Dependencias
├── tailwind.config.js      # Configuración Tailwind
└── README.md              # Documentación
```

---

## ✅ Lo que Ya Está Listo

### Componentes
- ✅ Header con navegación fixed y scroll effects
- ✅ Hero principal con animaciones
- ✅ Sección de inversión con pug mascot
- ✅ Sección de tarjeta con beneficios
- ✅ Panel de trading con Chart.js
- ✅ Footer completo con newsletter

### Estilos
- ✅ Tailwind CSS configurado
- ✅ Colores del brand (#b6ffee, #00d4aa)
- ✅ Animaciones (float, pulse, hover)
- ✅ Gradientes personalizados
- ✅ Responsive design

### Assets
- ✅ Logo SVG
- ✅ Phone mockup
- ✅ Pug mascot
- ✅ Tarjetas VISA

---

## 🎨 Personalización Rápida

### Cambiar Colores

Edita `tailwind.config.js`:

```javascript
colors: {
  'rely-green': '#TU_COLOR',
  'rely-green-dark': '#TU_COLOR',
}
```

### Cambiar Textos

Edita directamente en los componentes en `app/components/`

### Agregar Secciones

Edita `app/page.js`:

```javascript
import NuevaSeccion from "./components/nueva-seccion";

export default function Home() {
  return (
    <main>
      <Header />
      <Hero />
      <NuevaSeccion />  {/* ← Agregar aquí */}
      <Footer /> 
    </main>
  );
}
```

---

## 🔧 Comandos Útiles

```bash
# Desarrollo
npm run dev

# Build de producción
npm run build

# Preview de producción
npm start

# Linter
npm run lint
```

---

## 📱 Probar en Móvil

### Opción 1: IP Local

1. El servidor te mostrará algo como:
   ```
   Local:    http://localhost:3000
   Network:  http://192.168.1.X:3000
   ```

2. Abre la URL "Network" en tu móvil (mismo WiFi)

### Opción 2: Chrome DevTools

1. Presiona F12
2. Click en icono de móvil (toggle device toolbar)
3. Selecciona diferentes dispositivos

---

## 🌐 Deploy a Producción

### Vercel (Recomendado - 5 min)

1. Sube tu código a GitHub
2. Ve a [vercel.com](https://vercel.com)
3. Importa tu repositorio
4. ¡Deploy automático!

### Netlify

1. `npm run build`
2. Sube a Netlify
3. Configura como Next.js app

---

## 🐛 Troubleshooting

### Error: "Module not found"

```bash
rm -rf node_modules package-lock.json
npm install
```

### Error: "Port 3000 already in use"

```bash
# Cambiar puerto
npm run dev -- -p 3001
```

### Las imágenes no se ven

```bash
# Verificar que las imágenes estén en public/img/
ls public/img/
```

### Los estilos no se aplican

```bash
# Limpiar caché
rm -rf .next
npm run dev
```

---

## 📊 Performance

El proyecto está optimizado con:

- ✅ Next.js 13 App Router
- ✅ Image optimization automático
- ✅ Code splitting
- ✅ CSS optimizado con Tailwind
- ✅ Animaciones con GPU acceleration

---

## 🎯 Next Steps

Después de iniciar el proyecto:

1. **Personaliza contenido** - Edita textos en componentes
2. **Agrega tu logo** - Reemplaza `/public/img/logo.svg`
3. **Conecta newsletter** - Integra API en footer
4. **Agrega analytics** - Google Analytics, Mixpanel, etc.
5. **SEO** - Actualiza metadata en `layout.js`

---

## 💡 Tips

- **Hot Reload**: Los cambios se ven automáticamente
- **Componentes**: Todos son modulares y reutilizables
- **Responsive**: Diseño mobile-first
- **Performance**: Usa Lighthouse para verificar

---

## 📞 Soporte

Si algo no funciona:

1. Verifica que Node.js esté instalado (v16+)
2. Verifica que todas las dependencias estén instaladas
3. Limpia caché: `rm -rf .next`
4. Reinstala: `rm -rf node_modules && npm install`

---

## 🎉 ¡Listo!

Tu landing RELY está lista para usar. Personaliza y deploy cuando estés listo.

**Tiempo total de setup**: 3 minutos
**Stack**: Next.js 13 + React + Tailwind + Chart.js
**Diseño**: Moderno, responsive, y profesional

---

**¿Preguntas? Revisa el README.md del proyecto**
