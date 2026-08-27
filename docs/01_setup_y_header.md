# Paso 01 — Setup de Tailwind CSS y Header Flotante

⏱️ **Tiempo estimado:** 15 minutos  
🎯 **Objetivo:** Configurar Tailwind CSS mediante CDN con fuentes de Google y Phosphor Icons, y maquetar una barra de navegación fija con efecto Glassmorphism (`backdrop-blur-xl`), logo con gradiente y botón CTA usando únicamente clases de utilidad.  
📋 **Archivos:** `index.html`

---

## 1.1 Estructura inicial en `index.html`

```html
<!DOCTYPE html>
<html lang="es" class="scroll-smooth">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>DevPulse Studio — Landing Page con Tailwind CSS</title>
  <!-- 1. CDN de Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- 2. Fuentes Google: Outfit & Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Outfit:wght@700;800;900&display=swap" rel="stylesheet">
  <!-- 3. Iconos Phosphor -->
  <script src="https://unpkg.com/@phosphor-icons/web"></script>
  
  <!-- Configuración personalizada de Tailwind -->
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            heading: ['Outfit', 'sans-serif'],
            sans: ['Inter', 'sans-serif'],
          }
        }
      }
    }
  </script>
</head>
<body class="bg-[#070a12] text-slate-200 font-sans selection:bg-cyan-500 selection:text-white overflow-x-hidden">

  <!-- ==================== HEADER (STICKY + GLASSMORPHISM) ==================== -->
  <header class="sticky top-0 z-50 bg-[#070a12]/80 backdrop-blur-xl border-b border-slate-800/80 transition-all">
    <div class="max-w-7xl mx-auto px-6 h-20 flex items-center justify-between">
      
      <!-- 1. LOGO -->
      <a href="#" class="flex items-center gap-3 group">
        <div class="w-10 h-10 rounded-xl bg-gradient-to-tr from-cyan-500 to-blue-600 flex items-center justify-center text-white text-xl shadow-lg shadow-cyan-500/25 group-hover:scale-105 transition-transform">
          <i class="ph-bold ph-lightning"></i>
        </div>
        <span class="font-heading font-extrabold text-xl tracking-tight text-white">
          Dev<span class="text-cyan-400">Pulse</span>
        </span>
      </a>

      <!-- 2. MENÚ CENTRAL (OCULTO EN MÓVIL) -->
      <nav class="hidden md:flex items-center gap-1 bg-slate-900/60 p-1.5 rounded-full border border-slate-800">
        <a href="#hero" class="px-4 py-1.5 rounded-full text-xs font-semibold text-white bg-slate-800 transition-all">Inicio</a>
        <a href="#servicios" class="px-4 py-1.5 rounded-full text-xs font-medium text-slate-400 hover:text-white transition-all">Servicios</a>
        <a href="#metricas" class="px-4 py-1.5 rounded-full text-xs font-medium text-slate-400 hover:text-white transition-all">Métricas</a>
        <a href="#precios" class="px-4 py-1.5 rounded-full text-xs font-medium text-slate-400 hover:text-white transition-all">Precios</a>
      </nav>

      <!-- 3. BOTÓN CTA -->
      <div class="flex items-center gap-3">
        <a href="#precios" class="px-5 py-2.5 rounded-xl text-xs font-bold text-white bg-gradient-to-r from-cyan-500 to-blue-600 hover:from-cyan-400 hover:to-blue-500 shadow-lg shadow-cyan-500/20 hover:scale-105 active:scale-95 transition-all flex items-center gap-2">
          <span>Probar Gratis</span>
          <i class="ph-bold ph-arrow-right"></i>
        </a>
      </div>

    </div>
  </header>

</body>
</html>
```

---

## 📖 Desglose de Clases Tailwind para Explicar en Clase

1. **`sticky top-0 z-50`:** Mantiene el header flotando arriba durante el scroll con prioridad visual sobre cualquier otro elemento.
2. **`bg-[#070a12]/80 backdrop-blur-xl`:** Aplica un fondo oscuro con **80% de opacidad** (`/80`) y desenfoque ultra suave (`backdrop-blur-xl`) para lograr el efecto Glassmorphism en una sola línea.
3. **`hidden md:flex` en `<nav>`:**
   * `hidden`: Por defecto en pantallas móviles, el menú de enlaces se oculta.
   * `md:flex`: A partir de pantallas medianas (tablets y escritorio, `>= 768px`), pasa a `display: flex`.
4. **`bg-gradient-to-r from-cyan-500 to-blue-600`:** Crea un degradado lineal horizontal moderno sin escribir funciones CSS complejas.
5. **`hover:scale-105 active:scale-95 transition-all`:** Microinteracciones de escala al pasar el cursor y al hacer clic.

---

➡️ **Siguiente:** [`02_hero_section.md`](02_hero_section.md)
