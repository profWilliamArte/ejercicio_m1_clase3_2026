# Paso 04 — Tabla de Precios con Tarjeta Destacada

⏱️ **Tiempo estimado:** 20 minutos  
🎯 **Objetivo:** Maquetar la sección de planes de suscripción en 3 columnas con Tailwind CSS, destacando la tarjeta Pro con `border-2 border-cyan-500`, escala `md:scale-105` y badge absoluto "Más Popular".  
📋 **Archivos:** `index.html`

---

## 4.1 Código HTML de la Tabla de Precios

```html
<!-- 4. TABLA DE PRECIOS -->
<section id="precios" class="py-24 bg-slate-900/30 border-t border-slate-800/80">
  <div class="max-w-7xl mx-auto px-6">
    
    <div class="text-center max-w-2xl mx-auto mb-16">
      <span class="text-xs font-bold uppercase tracking-widest text-cyan-400 block mb-2">Planes Flexibles</span>
      <h2 class="font-heading font-black text-3xl sm:text-4xl text-white mb-4">Comienza gratis, escala cuando lo necesites</h2>
      <p class="text-slate-400 text-sm">Precios transparentes y sin compromisos. Cancela en cualquier momento.</p>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-3 gap-8 items-center max-w-6xl mx-auto">
      
      <!-- Plan Starter -->
      <div class="bg-slate-900/80 border border-slate-800 rounded-3xl p-8 flex flex-col justify-between">
        <div>
          <h3 class="font-heading font-bold text-xl text-white mb-1">Starter</h3>
          <p class="text-slate-400 text-xs mb-6">Para estudiantes y proyectos de práctica.</p>
          <div class="flex items-baseline gap-1 mb-6">
            <span class="text-4xl font-heading font-black text-white">$0</span>
            <span class="text-xs text-slate-400">/ siempre gratis</span>
          </div>
          <ul class="space-y-3 text-xs text-slate-300 mb-8">
            <li class="flex items-center gap-2"><i class="ph-bold ph-check text-cyan-400"></i> Acceso a utilidades base</li>
            <li class="flex items-center gap-2"><i class="ph-bold ph-check text-cyan-400"></i> Responsive breakpoints</li>
            <li class="flex items-center gap-2"><i class="ph-bold ph-check text-cyan-400"></i> Iconos Phosphor</li>
            <li class="flex items-center gap-2 text-slate-600 line-through"><i class="ph-bold ph-x"></i> Soporte prioritario</li>
          </ul>
        </div>
        <a href="#hero" class="w-full py-3 text-center rounded-xl bg-slate-800 hover:bg-slate-700 text-white font-bold text-xs transition-all">
          Comenzar Gratis
        </a>
      </div>

      <!-- Plan Pro (Destacado con Ring y Escala) -->
      <div class="bg-gradient-to-b from-slate-800 to-slate-900/90 border-2 border-cyan-500 rounded-3xl p-8 flex flex-col justify-between shadow-2xl shadow-cyan-500/10 md:scale-105 relative">
        <div class="absolute -top-3.5 left-1/2 -translate-x-1/2 px-3.5 py-1 bg-gradient-to-r from-cyan-500 to-blue-600 rounded-full text-[10px] font-black uppercase tracking-widest text-white shadow-lg shadow-cyan-500/30">
          Más Popular
        </div>
        <div>
          <h3 class="font-heading font-bold text-2xl text-white mb-1">Desarrollador Pro</h3>
          <p class="text-slate-400 text-xs mb-6">Para desarrolladores frontend y freelancers.</p>
          <div class="flex items-baseline gap-1 mb-6">
            <span class="text-5xl font-heading font-black text-white">$19</span>
            <span class="text-xs text-slate-400">/ mes</span>
          </div>
          <ul class="space-y-3 text-xs text-slate-200 mb-8">
            <li class="flex items-center gap-2"><i class="ph-bold ph-check text-cyan-400"></i> Todo lo del plan Starter</li>
            <li class="flex items-center gap-2"><i class="ph-bold ph-check text-cyan-400"></i> Componentes listos en React</li>
            <li class="flex items-center gap-2"><i class="ph-bold ph-check text-cyan-400"></i> Animaciones avanzadas</li>
            <li class="flex items-center gap-2"><i class="ph-bold ph-check text-cyan-400"></i> Soporte técnico prioritario</li>
          </ul>
        </div>
        <a href="#hero" class="w-full py-3.5 text-center rounded-xl bg-gradient-to-r from-cyan-500 to-blue-600 hover:from-cyan-400 hover:to-blue-500 text-white font-bold text-xs shadow-lg shadow-cyan-500/25 transition-all">
          Obtener Pro Ahora
        </a>
      </div>

      <!-- Plan Enterprise -->
      <div class="bg-slate-900/80 border border-slate-800 rounded-3xl p-8 flex flex-col justify-between">
        <div>
          <h3 class="font-heading font-bold text-xl text-white mb-1">Agencia / Team</h3>
          <p class="text-slate-400 text-xs mb-6">Para equipos de diseño y agencias digitales.</p>
          <div class="flex items-baseline gap-1 mb-6">
            <span class="text-4xl font-heading font-black text-white">$49</span>
            <span class="text-xs text-slate-400">/ mes</span>
          </div>
          <ul class="space-y-3 text-xs text-slate-300 mb-8">
            <li class="flex items-center gap-2"><i class="ph-bold ph-check text-cyan-400"></i> Proyectos ilimitados</li>
            <li class="flex items-center gap-2"><i class="ph-bold ph-check text-cyan-400"></i> Plantillas SaaS privadas</li>
            <li class="flex items-center gap-2"><i class="ph-bold ph-check text-cyan-400"></i> Consultoría personalizada</li>
            <li class="flex items-center gap-2"><i class="ph-bold ph-check text-cyan-400"></i> Facturación de empresa</li>
          </ul>
        </div>
        <a href="#hero" class="w-full py-3 text-center rounded-xl bg-slate-800 hover:bg-slate-700 text-white font-bold text-xs transition-all">
          Contactar Ventas
        </a>
      </div>

    </div>
  </div>
</section>
```

---

## 📖 Desglose de Clases Tailwind para Explicar en Clase

1. **`md:scale-105`:**
   * Aplica una escala del 105% a la tarjeta Pro solo a partir de pantallas de escritorio (`md:`), logrando que sobresalga visualmente por encima de los otros planes sin desalinear en móviles.
2. **`absolute -top-3.5 left-1/2 -translate-x-1/2`:**
   * Posiciona el badge "Más Popular" exactamente en el borde superior centrado.
3. **`items-baseline`:**
   * Alinea el precio grande (`$19`) con el texto pequeño (`/ mes`) por su línea base tipográfica.

---

➡️ **Siguiente:** [`05_footer_y_responsive.md`](05_footer_y_responsive.md)
