# Paso 02 — Hero Section con Gradientes y Microinteracciones

⏱️ **Tiempo estimado:** 20 minutos  
🎯 **Objetivo:** Construir la sección principal de bienvenida utilizando títulos con recorte de gradiente (`bg-clip-text text-transparent`), botones interactivos con sombras luminosas, glows ambientales y prueba social con avatares agrupados (`-space-x-2.5`).  
📋 **Archivos:** `index.html`

---

## 2.1 Código HTML del Hero (dentro de `<main>`)

```html
<main>
  <!-- 1. HERO SECTION -->
  <section id="hero" class="relative pt-20 pb-28 overflow-hidden">
    <!-- Glow de iluminación ambiental -->
    <div class="absolute top-1/4 left-1/2 -translate-x-1/2 -translate-y-1/2 w-[600px] h-[350px] bg-gradient-to-tr from-cyan-500/20 to-purple-600/20 blur-[120px] rounded-full pointer-events-none"></div>

    <div class="max-w-5xl mx-auto px-6 text-center relative z-10">
      
      <!-- Badge con punto pulsante -->
      <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-cyan-500/10 border border-cyan-500/30 text-cyan-300 text-xs font-bold uppercase tracking-widest mb-8">
        <span class="w-2 h-2 rounded-full bg-cyan-400 animate-pulse"></span>
        <span>Tailwind CSS 3.4 • Utility-First</span>
      </div>

      <!-- Título con gradiente de texto -->
      <h1 class="font-heading font-black text-4xl sm:text-6xl md:text-7xl text-white tracking-tight leading-[1.1] mb-6">
        Construye interfaces modernas <br class="hidden sm:inline" />
        <span class="bg-clip-text text-transparent bg-gradient-to-r from-cyan-400 via-teal-300 to-blue-500">
          a la velocidad de la luz
        </span>
      </h1>

      <!-- Descripción -->
      <p class="text-slate-400 text-base sm:text-lg max-w-2xl mx-auto mb-10 leading-relaxed">
        Diseña, prototipa y escala aplicaciones web completas combinando clases atómicas de Tailwind CSS. Sin archivos CSS externos, 100% responsivo y listo para producción.
      </p>

      <!-- Botones de Acción -->
      <div class="flex flex-col sm:flex-row items-center justify-center gap-4 mb-16">
        <a href="#precios" class="w-full sm:w-auto px-8 py-4 rounded-xl text-sm font-bold text-white bg-gradient-to-r from-cyan-500 to-blue-600 hover:from-cyan-400 hover:to-blue-500 shadow-xl shadow-cyan-500/25 hover:scale-105 transition-all flex items-center justify-center gap-2">
          <i class="ph-bold ph-rocket-launch text-lg"></i>
          <span>Comenzar Proyecto</span>
        </a>
        <a href="#servicios" class="w-full sm:w-auto px-8 py-4 rounded-xl text-sm font-bold text-slate-300 bg-slate-900/80 hover:bg-slate-800 border border-slate-700 hover:border-slate-600 transition-all flex items-center justify-center gap-2">
          <i class="ph-bold ph-play-circle text-lg"></i>
          <span>Ver Componentes</span>
        </a>
      </div>

      <!-- Prueba Social: Avatares agrupados -->
      <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-8 border-t border-slate-800/80">
        <div class="flex -space-x-2.5">
          <div class="w-9 h-9 rounded-full bg-slate-800 border-2 border-[#070a12] flex items-center justify-center text-xs font-bold text-white">👨‍💻</div>
          <div class="w-9 h-9 rounded-full bg-slate-800 border-2 border-[#070a12] flex items-center justify-center text-xs font-bold text-white">👩‍🎨</div>
          <div class="w-9 h-9 rounded-full bg-slate-800 border-2 border-[#070a12] flex items-center justify-center text-xs font-bold text-white">🚀</div>
          <div class="w-9 h-9 rounded-full bg-cyan-600 border-2 border-[#070a12] flex items-center justify-center text-[10px] font-black text-white">+10k</div>
        </div>
        <div class="text-xs text-slate-400 text-center sm:text-left">
          <div class="text-amber-400 tracking-wider">★★★★★</div>
          <span>Más de <strong>10,000 desarrolladores</strong> utilizan este flujo</span>
        </div>
      </div>

    </div>
  </section>
</main>
```

---

## 📖 Desglose de Clases Tailwind para Explicar en Clase

1. **`bg-clip-text text-transparent bg-gradient-to-r`:**
   * Crea el texto degradado en una sola línea de código sin requerir prefijos de navegador `-webkit-`.
2. **`animate-pulse`:**
   * Animación utilitaria que hace que el punto del badge parpadee suavemente de forma automática.
3. **`-space-x-2.5`:**
   * Utilidad de espacio negativo en el eje X para superponer elementos hijos (avatares) automáticamente.
4. **`flex-col sm:flex-row` en los botones:**
   * En móviles los botones ocupan el ancho completo (`w-full`), y a partir de `sm:` (640px) se alinean horizontalmente en fila.

---

➡️ **Siguiente:** [`03_metricas_y_servicios.md`](03_metricas_y_servicios.md)
