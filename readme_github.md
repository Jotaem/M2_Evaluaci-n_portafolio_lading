# 🚀 Live Ops Engine - Landing Page

Landing page interactiva para el proyecto **Live Ops Engine v4**, un sistema de automatización inteligente (AI3) que multiplica la capacidad operativa por 5x con un 82% de automatización.

![Preview](https://img.shields.io/badge/Status-Complete-success)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap_5-7952B3?logo=bootstrap&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![jQuery](https://img.shields.io/badge/jQuery-0769AD?logo=jquery&logoColor=white)

---

## 📋 Descripción del Proyecto

Este proyecto es una landing page moderna y completamente responsiva desarrollada como parte del portafolio de desarrollo web. Presenta el sistema Live Ops Engine, destacando sus casos de éxito, arquitectura técnica y evolución operativa.

### 🎯 Objetivos del Proyecto
- Demostrar dominio de HTML5, CSS3 y JavaScript
- Implementar diseño responsivo con Bootstrap 5
- Crear experiencias interactivas con jQuery
- Aplicar principios de UX/UI modernos
- Documentar el proceso de desarrollo

---

## ✨ Características Principales

### 🎨 Diseño Visual
- **Background Animado**: Grid infinito con efecto de movimiento
- **Glassmorphism**: Efectos de vidrio esmerilado en cards y componentes
- **Gradientes Vibrantes**: Paleta de colores moderna (#ff4757, #ff6348)
- **Micro-animaciones**: Hover effects y transiciones suaves
- **Parallax Effect**: Efecto de profundidad en la sección hero

### ⚙️ Funcionalidades Interactivas
- ✅ Contadores animados con IntersectionObserver
- ✅ Barras de progreso dinámicas
- ✅ Timeline secuencial con animaciones
- ✅ Navegación smooth scroll
- ✅ Navbar dinámico que cambia al scroll
- ✅ Modal informativo con detalles técnicos
- ✅ Cards interactivas con efectos hover

### 📱 Responsive Design
- Mobile First Approach
- Breakpoints optimizados
- Adaptación de tipografía con `clamp()`
- Grid flexible con Bootstrap 5

---

## 🛠️ Tecnologías Utilizadas

| Tecnología | Versión | Uso |
|------------|---------|-----|
| HTML5 | - | Estructura semántica |
| CSS3 | - | Estilos y animaciones |
| Bootstrap | 5.3.0 | Grid y componentes |
| JavaScript | ES6+ | Lógica interactiva |
| jQuery | 3.6.0 | Manipulación DOM |
| Google Fonts | - | Tipografía Outfit |

---

## 📂 Estructura del Proyecto

```
live-ops-engine-landing/
│
├── index.html          # Archivo principal
├── README.md           # Este archivo
└── assets/             # (Opcional) Carpeta para recursos
    ├── images/         # Imágenes del proyecto
    └── docs/           # Documentación adicional
```

---

## 🚀 Instalación y Uso

### Opción 1: Visualización Local

1. **Clonar el repositorio**
```bash
git clone https://github.com/tu-usuario/live-ops-engine-landing.git
cd live-ops-engine-landing
```

2. **Abrir en el navegador**
```bash
# Simplemente abre index.html en tu navegador favorito
open index.html  # macOS
start index.html # Windows
xdg-open index.html # Linux
```

### Opción 2: Servidor Local (Recomendado)

Usar un servidor local para evitar problemas con CORS:

```bash
# Con Python 3
python -m http.server 8000

# Con Node.js (npx)
npx http-server

# Luego visita: http://localhost:8000
```

### Opción 3: GitHub Pages

Este proyecto está configurado para desplegarse en GitHub Pages.

**URL del sitio:** `https://tu-usuario.github.io/live-ops-engine-landing/`

---

## 📊 Secciones de la Landing

### 1. **Hero Section**
- Título impactante con gradientes
- Estadísticas clave animadas (5x, 82%, 11.3k, 99%)
- CTA principal con modal informativo

### 2. **Impacto Transformador**
- Gráficos de barras de progreso
- Comparativa 2024 vs 2025
- Visualización de evolución de capacidad

### 3. **Casos de Éxito**
- **Near Dropoff**: Reducción de stagnant orders
- **Accepted**: Optimización de fail rate
- **Fake Working Hours**: Limpieza de data

### 4. **Arquitectura Robusta**
- Stack tecnológico (Python, PyQt5)
- Principios de desarrollo (SOLID, MVC)
- Características de seguridad

### 5. **Evolución 2025**
- Timeline interactiva mes a mes
- Progreso desde Beta hasta Consolidación

---

## 🎓 Requerimientos Funcionales Cumplidos

- ✅ **HTML5**: Estructura semántica con etiquetas modernas
- ✅ **CSS3**: Estilos avanzados con animaciones y responsividad
- ✅ **Bootstrap**: Framework para grid y componentes responsivos
- ✅ **JavaScript**: Eventos personalizados y lógica interactiva
- ✅ **jQuery**: Manipulación del DOM y efectos dinámicos
- ✅ **GitHub**: Control de versiones y despliegue

---

## 💡 Características Técnicas Destacadas

### Animaciones CSS
```css
@keyframes fadeInUp {
    from { opacity: 0; transform: translateY(30px); }
    to { opacity: 1; transform: translateY(0); }
}
```

### IntersectionObserver API
```javascript
const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
        if (entry.isIntersecting) {
            animateCounter(entry.target);
        }
    });
});
```

### Smooth Scroll con jQuery
```javascript
$('a.nav-link').on('click', function(e) {
    $('html, body').animate({
        scrollTop: $(hash).offset().top - 70
    }, 800);
});
```

---

## 🎨 Paleta de Colores

| Color | Hex | Uso |
|-------|-----|-----|
| Primary Red | `#ff4757` | Acentos y CTAs |
| Secondary Red | `#ff6348` | Gradientes |
| Dark Background | `#0a0a0f` | Fondo principal |
| Dark Blue | `#1a1a2e` | Acentos de fondo |
| White | `#ffffff` | Textos principales |

---

## 📱 Responsive Breakpoints

- **Mobile**: < 768px
- **Tablet**: 768px - 1024px
- **Desktop**: > 1024px

---

## 🔧 Posibles Mejoras Futuras

- [ ] Añadir animaciones con GSAP
- [ ] Implementar dark/light mode toggle
- [ ] Integrar analytics
- [ ] Añadir más casos de uso interactivos
- [ ] Crear versión en inglés
- [ ] Optimizar performance con lazy loading

---

## 📝 Notas de Desarrollo

### Dependencias CDN
Todas las librerías se cargan desde CDN para facilitar el despliegue:
- Bootstrap 5.3.0
- jQuery 3.6.0
- Google Fonts (Outfit)

### Compatibilidad
- Chrome/Edge: ✅ Soporte completo
- Firefox: ✅ Soporte completo
- Safari: ✅ Soporte completo
- Mobile Browsers: ✅ Optimizado

---

## 👨‍💻 Autor

**Tu Nombre**
- GitHub: [@tu-usuario](https://github.com/tu-usuario)
- LinkedIn: [Tu Perfil](https://linkedin.com/in/tu-perfil)
- Portfolio: [tu-portfolio.com](https://tu-portfolio.com)

---

## 📄 Licencia

Este proyecto es parte de un portafolio educativo y está disponible bajo la licencia MIT.

---

## 🙏 Agradecimientos

- Proyecto basado en el sistema real Live Ops Engine v4
- Inspiración de diseño: Tendencias modernas de UI/UX 2025
- Comunidad de Bootstrap y jQuery
---

**⭐ Si te gustó este proyecto, no olvides darle una estrella en GitHub!**

---

*Última actualización: Diciembre 2025*