# Paso 05 — Footer Multi-columna y Responsive Design

⏱️ **Tiempo estimado:** 15 minutos  
🎯 **Objetivo:** Maquetar el pie de página con `grid grid-cols-1 md:grid-cols-2 lg:grid-cols-5 gap-10`, agregar el formulario de newsletter con utilidades de foco (`focus:ring-1`) y validar la adaptabilidad móvil de toda la landing page.  
📋 **Archivos:** `index.html`

---

## 5.1 Código HTML del Footer

```html
<!-- ==================== FOOTER (GRID MULTI-COLUMNA) ==================== -->
<footer class="border-t border-slate-800 bg-[#05070d] py-16">
  <div class="max-w-7xl mx-auto px-6">
    
    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-5 gap-10 mb-12">
      
      <!-- Marca y Redes (Ocupa 2 columnas en lg:) -->
      <div class="lg:col-span-2">
        <a href="#" class="flex items-center gap-3 mb-4">
          <div class="w-9 h-9 rounded-xl bg-gradient-to-tr from-cyan-500 to-blue-600 flex items-center justify-center text-white text-lg font-bold shadow-md shadow-cyan-500/20">
            <i class="ph-bold ph-lightning"></i>
          </div>
          <span class="font-heading font-extrabold text-xl text-white">Dev<span class="text-cyan-400">Pulse</span></span>
        </a>
        <p class="text-slate-400 text-xs leading-relaxed max-w-sm mb-6">
          Proyecto didáctico de la Clase 3 del Curso Fullstack JavaScript 2026. Dominando Tailwind CSS, utility-first y diseño responsive profesional.
        </p>
        <div class="flex gap-3">
          <a href="#" class="w-9 h-9 rounded-xl bg-slate-900 border border-slate-800 flex items-center justify-center text-slate-400 hover:text-white hover:border-cyan-500/50 hover:bg-cyan-500/10 transition-all"><i class="ph-bold ph-github-logo"></i></a>
          <a href="#" class="w-9 h-9 rounded-xl bg-slate-900 border border-slate-800 flex items-center justify-center text-slate-400 hover:text-white hover:border-cyan-500/50 hover:bg-cyan-500/10 transition-all"><i class="ph-bold ph-twitter-logo"></i></a>
          <a href="#" class="w-9 h-9 rounded-xl bg-slate-900 border border-slate-800 flex items-center justify-center text-slate-400 hover:text-white hover:border-cyan-500/50 hover:bg-cyan-500/10 transition-all"><i class="ph-bold ph-youtube-logo"></i></a>
        </div>
      </div>

      <!-- Enlaces: Navegación -->
      <div>
        <h4 class="text-white font-heading font-bold text-xs uppercase tracking-wider mb-4">Navegación</h4>
        <ul class="space-y-2.5 text-xs text-slate-400">
          <li><a href="#hero" class="hover:text-cyan-400 transition-colors">Inicio</a></li>
          <li><a href="#servicios" class="hover:text-cyan-400 transition-colors">Servicios</a></li>
          <li><a href="#metricas" class="hover:text-cyan-400 transition-colors">Métricas</a></li>
          <li><a href="#precios" class="hover:text-cyan-400 transition-colors">Planes</a></li>
        </ul>
      </div>

      <!-- Enlaces: Utilidades -->
      <div>
        <h4 class="text-white font-heading font-bold text-xs uppercase tracking-wider mb-4">Utilidades</h4>
        <ul class="space-y-2.5 text-xs text-slate-400">
          <li><span class="text-slate-500">Flexbox: flex, gap-4</span></li>
          <li><span class="text-slate-500">Grid: grid-cols-3</span></li>
          <li><span class="text-slate-500">Glass: backdrop-blur</span></li>
          <li><span class="text-slate-500">Gradients: bg-clip-text</span></li>
        </ul>
      </div>

      <!-- Formulario Newsletter -->
      <div>
        <h4 class="text-white font-heading font-bold text-xs uppercase tracking-wider mb-4">Boletín</h4>
        <p class="text-slate-400 text-xs mb-3">Recibe tips semanales de Tailwind y React.</p>
        <form class="space-y-2" onsubmit="event.preventDefault(); alert('¡Gracias por suscribirte!');">
          <input type="email" placeholder="tu@correo.com" required class="w-full px-3.5 py-2.5 bg-slate-900 border border-slate-800 rounded-xl text-xs text-white placeholder-slate-500 focus:outline-none focus:border-cyan-500 focus:ring-1 focus:ring-cyan-500 transition-all">
          <button type="submit" class="w-full py-2.5 bg-cyan-600 hover:bg-cyan-500 text-white font-bold text-xs rounded-xl shadow-md transition-all">
            Suscribirme
          </button>
        </form>
      </div>

    </div>

    <div class="border-t border-slate-800/80 pt-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-slate-500">
      <p>&copy; 2026 DevPulse Studio • Desarrollado con 💙 y Tailwind CSS.</p>
      <p>AR Sistema — Curso Fullstack JavaScript.</p>
    </div>

  </div>
</footer>
```

---

## 📖 Desglose de Clases Tailwind para Explicar en Clase

1. **`lg:col-span-2`:**
   * Permite que la columna de la marca ocupe 2 de las 5 columnas del grid en pantallas grandes, dejando más espacio para la descripción y los iconos de redes sociales.
2. **`focus:ring-1 focus:ring-cyan-500 focus:border-cyan-500`:**
   * Efecto de foco profesional en el input sin necesidad de escribir selectores `:focus` en CSS.
3. **Estrategia Responsive:**
   * Móvil (`< 768px`): Todo fluye en 1 columna vertical.
   * Tablet (`md:`): El footer pasa a 2 columnas.
   * Escritorio (`lg:`): El footer se expande a 5 columnas.

---

## 🏆 ¡Felicitaciones!
Has completado la construcción guiada de la landing page con **Tailwind CSS**, dominando utilidades de layout, colores, responsive design y microinteracciones sin escribir un solo archivo `.css`.
