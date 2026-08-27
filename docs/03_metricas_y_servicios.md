# Paso 03 — Métricas y Grilla de Características Pro

⏱️ **Tiempo estimado:** 20 minutos  
🎯 **Objetivo:** Maquetar la barra de métricas con `grid grid-cols-2 md:grid-cols-4` y la grilla de 6 tarjetas de servicios utilizando `grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6` con microinteracciones de `group-hover`.  
📋 **Archivos:** `index.html`

---

## 3.1 Código HTML de Métricas y Servicios

```html
<!-- 2. MÉTRICAS (GRID RESPONSIVO) -->
<section id="metricas" class="py-12 bg-slate-900/40 border-y border-slate-800/80">
  <div class="max-w-7xl mx-auto px-6">
    <div class="grid grid-cols-2 md:grid-cols-4 gap-8 text-center">
      <div class="p-4">
        <span class="font-heading font-black text-3xl sm:text-4xl text-white block mb-1">99.9%</span>
        <span class="text-xs text-slate-400 uppercase tracking-wider font-semibold">Uptime en la nube</span>
      </div>
      <div class="p-4">
        <span class="font-heading font-black text-3xl sm:text-4xl text-cyan-400 block mb-1">&lt; 15kb</span>
        <span class="text-xs text-slate-400 uppercase tracking-wider font-semibold">Build CSS optimizado</span>
      </div>
      <div class="p-4">
        <span class="font-heading font-black text-3xl sm:text-4xl text-white block mb-1">10x</span>
        <span class="text-xs text-slate-400 uppercase tracking-wider font-semibold">Velocidad de entrega</span>
      </div>
      <div class="p-4">
        <span class="font-heading font-black text-3xl sm:text-4xl text-teal-400 block mb-1">100%</span>
        <span class="text-xs text-slate-400 uppercase tracking-wider font-semibold">Diseño Responsive</span>
      </div>
    </div>
  </div>
</section>

<!-- 3. SERVICIOS (GRID 3 COLUMNAS CON CARDS INTERACTIVAS) -->
<section id="servicios" class="py-24">
  <div class="max-w-7xl mx-auto px-6">
    
    <div class="text-center max-w-2xl mx-auto mb-16">
      <span class="text-xs font-bold uppercase tracking-widest text-cyan-400 block mb-2">Características Clave</span>
      <h2 class="font-heading font-black text-3xl sm:text-4xl text-white mb-4">Todo el poder de Tailwind en tus manos</h2>
      <p class="text-slate-400 text-sm">Aprende a combinar utilidades de layout, colores y estados para crear experiencias frontend de nivel profesional.</p>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
      
      <!-- Card 1 -->
      <div class="bg-slate-900/60 border border-slate-800 rounded-2xl p-7 hover:border-cyan-500/40 hover:-translate-y-1.5 transition-all duration-300 flex flex-col justify-between group">
        <div>
          <div class="w-12 h-12 rounded-xl bg-cyan-500/10 border border-cyan-500/20 text-cyan-400 flex items-center justify-center text-2xl mb-6 group-hover:scale-110 group-hover:bg-cyan-500 group-hover:text-white transition-all">
            <i class="ph-bold ph-layout"></i>
          </div>
          <h3 class="font-heading font-bold text-xl text-white mb-2">Flexbox & Grid Nativo</h3>
          <p class="text-slate-400 text-xs leading-relaxed mb-6">
            Construye estructuras complejas usando <code class="text-cyan-300">flex</code>, <code class="text-cyan-300">grid-cols-*</code> y <code class="text-cyan-300">gap-*</code> directamente en el elemento.
          </p>
        </div>
        <span class="text-xs font-bold text-cyan-400 flex items-center gap-1 group-hover:gap-2 transition-all">
          Ver utilidades <i class="ph-bold ph-arrow-right"></i>
        </span>
      </div>

      <!-- Card 2 -->
      <div class="bg-slate-900/60 border border-slate-800 rounded-2xl p-7 hover:border-teal-500/40 hover:-translate-y-1.5 transition-all duration-300 flex flex-col justify-between group">
        <div>
          <div class="w-12 h-12 rounded-xl bg-teal-500/10 border border-teal-500/20 text-teal-400 flex items-center justify-center text-2xl mb-6 group-hover:scale-110 group-hover:bg-teal-500 group-hover:text-white transition-all">
            <i class="ph-bold ph-device-mobile"></i>
          </div>
          <h3 class="font-heading font-bold text-xl text-white mb-2">Mobile-First Inmediato</h3>
          <p class="text-slate-400 text-xs leading-relaxed mb-6">
            Controla cada breakpoint con prefijos limpios: <code class="text-teal-300">sm:</code>, <code class="text-teal-300">md:</code>, <code class="text-teal-300">lg:</code> y <code class="text-teal-300">xl:</code> sin media queries complejas.
          </p>
        </div>
        <span class="text-xs font-bold text-teal-400 flex items-center gap-1 group-hover:gap-2 transition-all">
          Ver breakpoints <i class="ph-bold ph-arrow-right"></i>
        </span>
      </div>

      <!-- Card 3 -->
      <div class="bg-slate-900/60 border border-slate-800 rounded-2xl p-7 hover:border-purple-500/40 hover:-translate-y-1.5 transition-all duration-300 flex flex-col justify-between group">
        <div>
          <div class="w-12 h-12 rounded-xl bg-purple-500/10 border border-purple-500/20 text-purple-400 flex items-center justify-center text-2xl mb-6 group-hover:scale-110 group-hover:bg-purple-500 group-hover:text-white transition-all">
            <i class="ph-bold ph-sparkle"></i>
          </div>
          <h3 class="font-heading font-bold text-xl text-white mb-2">Estados & Animaciones</h3>
          <p class="text-slate-400 text-xs leading-relaxed mb-6">
            Añade dinamismo interactivo con <code class="text-purple-300">hover:</code>, <code class="text-purple-300">focus:</code>, <code class="text-purple-300">scale-*</code> y transiciones fluidas.
          </p>
        </div>
        <span class="text-xs font-bold text-purple-400 flex items-center gap-1 group-hover:gap-2 transition-all">
          Ver animaciones <i class="ph-bold ph-arrow-right"></i>
        </span>
      </div>

      <!-- Card 4 -->
      <div class="bg-slate-900/60 border border-slate-800 rounded-2xl p-7 hover:border-blue-500/40 hover:-translate-y-1.5 transition-all duration-300 flex flex-col justify-between group">
        <div>
          <div class="w-12 h-12 rounded-xl bg-blue-500/10 border border-blue-500/20 text-blue-400 flex items-center justify-center text-2xl mb-6 group-hover:scale-110 group-hover:bg-blue-500 group-hover:text-white transition-all">
            <i class="ph-bold ph-drop"></i>
          </div>
          <h3 class="font-heading font-bold text-xl text-white mb-2">Paleta de Colores HSL</h3>
          <p class="text-slate-400 text-xs leading-relaxed mb-6">
            Acceso a más de 500 tonalidades armonizadas de serie con soporte de opacidad integrada como <code class="text-blue-300">bg-slate-900/80</code>.
          </p>
        </div>
        <span class="text-xs font-bold text-blue-400 flex items-center gap-1 group-hover:gap-2 transition-all">
          Explorar colores <i class="ph-bold ph-arrow-right"></i>
        </span>
      </div>

      <!-- Card 5 -->
      <div class="bg-slate-900/60 border border-slate-800 rounded-2xl p-7 hover:border-pink-500/40 hover:-translate-y-1.5 transition-all duration-300 flex flex-col justify-between group">
        <div>
          <div class="w-12 h-12 rounded-xl bg-pink-500/10 border border-pink-500/20 text-pink-400 flex items-center justify-center text-2xl mb-6 group-hover:scale-110 group-hover:bg-pink-500 group-hover:text-white transition-all">
            <i class="ph-bold ph-moon-stars"></i>
          </div>
          <h3 class="font-heading font-bold text-xl text-white mb-2">Modo Oscuro Integrado</h3>
          <p class="text-slate-400 text-xs leading-relaxed mb-6">
            Soporte de dark mode instantáneo con el prefijo <code class="text-pink-300">dark:</code> activable por clase o preferencias del sistema operativo.
          </p>
        </div>
        <span class="text-xs font-bold text-pink-400 flex items-center gap-1 group-hover:gap-2 transition-all">
          Ver dark mode <i class="ph-bold ph-arrow-right"></i>
        </span>
      </div>

      <!-- Card 6 -->
      <div class="bg-slate-900/60 border border-slate-800 rounded-2xl p-7 hover:border-amber-500/40 hover:-translate-y-1.5 transition-all duration-300 flex flex-col justify-between group">
        <div>
          <div class="w-12 h-12 rounded-xl bg-amber-500/10 border border-amber-500/20 text-amber-400 flex items-center justify-center text-2xl mb-6 group-hover:scale-110 group-hover:bg-amber-500 group-hover:text-white transition-all">
            <i class="ph-bold ph-cube"></i>
          </div>
          <h3 class="font-heading font-bold text-xl text-white mb-2">Ecosistema shadcn & UI</h3>
          <p class="text-slate-400 text-xs leading-relaxed mb-6">
            Compatibilidad total con librerías modernas como shadcn/ui, DaisyUI, Flowbite y Headless UI para React.
          </p>
        </div>
        <span class="text-xs font-bold text-amber-400 flex items-center gap-1 group-hover:gap-2 transition-all">
          Ver ecosistema <i class="ph-bold ph-arrow-right"></i>
        </span>
      </div>

    </div>
  </div>
</section>
```

---

## 📖 Desglose de Clases Tailwind para Explicar en Clase

1. **`grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6`:**
   * Control responsivo de columnas: 1 columna en móviles, 2 en tablets (`md:`) y 3 en pantallas grandes (`lg:`).
2. **`group` y `group-hover:scale-110`:**
   * La clase `group` en el padre permite que al pasar el mouse por cualquier parte de la tarjeta, los hijos con `group-hover` reaccionen (por ejemplo, el icono se agranda y cambia de color).
3. **`hover:-translate-y-1.5 transition-all duration-300`:**
   * Produce una suave elevación visual hacia arriba al interactuar con cada tarjeta.

---

➡️ **Siguiente:** [`04_planes_precios.md`](04_planes_precios.md)
