# SKILL: Landing Pages para Negocios Locales Mexicanos
**Versión:** 1.0  
**Compatibilidad:** Claude Code, Cursor, VS Code + MCP  
**Stack:** HTML5 + Tailwind CSS (CDN) + Vanilla JS  
**Mercado objetivo:** Negocios locales en México (Jalisco y CDMX prioritariamente)

---

## PROPÓSITO

Esta skill convierte información básica de un negocio local mexicano en una landing page profesional, de alta conversión y lista para publicarse en la web. No genera plantillas genéricas — genera páginas que parecen diseñadas a medida para el negocio del cliente.

**Nichos soportados:**
- Servicios del hogar (plomeros, electricistas, técnicos, herreros, soldadores)
- Belleza y bienestar (salones, spas, estéticas, masajes)
- Calzado (zapaterías, tiendas de ropa y accesorios)
- Viajes y turismo (agencias de viajes, tours, paquetes)

---

## REGLAS GLOBALES (SIEMPRE SEGUIR)

1. **Mobile-first obligatorio.** La mayoría de clientes en México navega desde celular. Todo diseño empieza en 375px y escala hacia arriba.
2. **WhatsApp es prioridad máxima.** Siempre incluir botón flotante de WhatsApp visible en todas las secciones. Es el canal de contacto #1 en México.
3. **Velocidad sobre belleza.** Sin imágenes pesadas sin comprimir, sin fuentes externas múltiples, sin librerías innecesarias.
4. **Español mexicano natural.** El copy usa expresiones mexicanas, no castellano de España ni inglés traducido.
5. **Un solo archivo HTML.** Todo el CSS (Tailwind + custom) y JS van en el mismo archivo `index.html`. Facilita la edición y el deploy.
6. **Accesibilidad básica.** Todos los `<img>` con `alt`, contraste mínimo WCAG AA, etiquetas semánticas (`<header>`, `<main>`, `<footer>`, `<section>`).

---

## FASE 1 — ENTREVISTA AL CLIENTE

**Antes de generar una sola línea de código**, el agente DEBE recopilar esta información. Si el agente no tiene los datos, los pregunta en este orden:

### Preguntas obligatorias (sin estas no se puede construir):
```
1. ¿Cuál es el nombre del negocio?
2. ¿Qué servicio o producto principal ofrece?
3. ¿En qué ciudad/colonia/zona opera?
4. ¿Cuál es el número de WhatsApp del negocio?
5. ¿Tiene logotipo? (sí/no, y si sí, pedir el archivo)
6. ¿Tiene fotos del negocio, trabajo o productos? (sí/no)
```

### Preguntas de conversión (mejoran mucho el resultado):
```
7. ¿Cuántos años lleva operando el negocio?
8. ¿Tiene reseñas en Google? ¿Cuántas estrellas y cuántas reseñas?
9. ¿Cuáles son sus 3 servicios o productos más populares?
10. ¿Qué lo diferencia de la competencia?
11. ¿Tiene promoción o garantía especial?
12. ¿Tiene horario de atención definido?
13. ¿Tiene dirección física con mapa o solo trabaja a domicilio?
14. ¿Tiene redes sociales activas? (Instagram, Facebook, TikTok)
15. ¿Qué acción quiere que el visitante tome? (llamar, enviar WhatsApp, visitar local, agendar cita)
```

### Si el cliente no tiene fotos o logotipo:
- Usar íconos SVG inline de Heroicons que representen el servicio
- Usar paleta de colores predeterminada del nicho (ver Fase 4)
- Usar gradientes sólidos en secciones hero en lugar de imágenes

---

## FASE 2 — ESTRUCTURA DE LA PÁGINA

Toda landing page generada con esta skill sigue esta estructura en orden:

```
1. <header>      → Logo + nombre + nav (solo 3-4 links) + botón CTA principal
2. #hero         → Título poderoso + subtítulo + CTA + imagen/gradiente
3. #servicios    → 3 a 6 servicios con ícono, nombre y descripción corta
4. #por-que      → Propuesta de valor: 3 razones para elegirlos
5. #testimonios  → 3 reseñas reales o representativas con estrellas
6. #galeria      → Fotos de trabajos/productos (si las hay)
7. #contacto     → Formulario simple + datos de contacto + mapa (opcional)
8. <footer>      → Logo + links + redes sociales + copyright
9. #whatsapp-btn → Botón flotante fijo de WhatsApp (siempre visible)
```

**Secciones opcionales** (agregar según el nicho):
- `#proceso` — Para servicios: "¿Cómo funciona?" en 3-4 pasos
- `#promocion` — Banner destacado si hay oferta o garantía
- `#equipo` — Para clínicas o salones: presentación del equipo
- `#paquetes` — Para agencias de viajes: cards de paquetes con precio

---

## FASE 3 — ESPECIFICACIONES TÉCNICAS

### Archivos a generar:
```
index.html          ← Archivo principal (todo en uno)
```

### Head del HTML (copiar siempre):
```html
<!DOCTYPE html>
<html lang="es-MX">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="[DESCRIPCION_SEO_DEL_NEGOCIO]">
  <meta name="keywords" content="[KEYWORDS_LOCALES]">
  <meta property="og:title" content="[NOMBRE_NEGOCIO] - [CIUDAD]">
  <meta property="og:description" content="[DESCRIPCION_CORTA]">
  <meta property="og:type" content="website">
  <title>[NOMBRE_NEGOCIO] | [SERVICIO_PRINCIPAL] en [CIUDAD]</title>
  
  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  
  <!-- Google Fonts: Inter (cuerpo) + una fuente de display según nicho -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=[FUENTE_NICHO]&display=swap" rel="stylesheet">
  
  <!-- Tailwind config personalizado -->
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            primary: '[COLOR_PRIMARIO]',
            secondary: '[COLOR_SECUNDARIO]',
            accent: '[COLOR_ACENTO]',
          },
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            display: ['[FUENTE_NICHO]', 'sans-serif'],
          }
        }
      }
    }
  </script>
</head>
```

### Botón flotante de WhatsApp (copiar siempre al final del body):
```html
<!-- Botón flotante WhatsApp -->
<a href="https://wa.me/52[NUMERO_SIN_ESPACIOS]?text=[MENSAJE_PREDEFINIDO_ENCODED]"
   target="_blank"
   rel="noopener"
   class="fixed bottom-6 right-6 z-50 flex items-center gap-2 bg-green-500 hover:bg-green-600 text-white rounded-full shadow-lg transition-all duration-300 group"
   aria-label="Contactar por WhatsApp">
  <div class="flex items-center justify-center w-14 h-14 rounded-full">
    <svg class="w-7 h-7" fill="currentColor" viewBox="0 0 24 24">
      <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413Z"/>
    </svg>
  </div>
  <span class="hidden group-hover:block pr-4 font-semibold text-sm whitespace-nowrap">
    ¡Escríbenos!
  </span>
</a>
```

---

## FASE 4 — GUÍAS DE DISEÑO POR NICHO

### 🔧 Servicios del Hogar (Plomeros, Electricistas, Técnicos, Soldadores)

**Personalidad de marca:** Confiable, profesional, rápido, accesible  
**Paleta de colores:**
- Primary: `#1E40AF` (azul marino — transmite confianza y profesionalismo)
- Secondary: `#F59E0B` (ámbar — urgencia, energía)
- Accent: `#EFF6FF` (azul muy claro — fondos de secciones)

**Fuente display:** `Barlow Condensed:wght@600;700`

**Frases de conversión que funcionan:**
- "Servicio de emergencia 24/7"
- "Llegamos en menos de [X] hora(s)"
- "Diagnóstico gratis"
- "Garantía en todos nuestros trabajos"
- "+[X] clientes satisfechos en [Ciudad]"

**Elementos obligatorios para este nicho:**
- Badge de disponibilidad 24/7 en el hero
- Número de teléfono grande y clickeable (tel:)
- Sección "¿Cómo funciona?" con 3 pasos (Llamas → Llegamos → Resolvemos)
- Certificaciones o años de experiencia destacados
- Lista de zonas donde tienen cobertura

**Secciones recomendadas:** hero, servicios, proceso (3 pasos), por-qué, testimonios, contacto

---

### ⚙️ Soldadura y Herrería (Soldadores, Herreros, Fabricación Metálica)

**Personalidad de marca:** Moderno, preciso, confiable, sólido — transmite que el trabajo dura para siempre  
**Paleta de colores:**
- Primary: `#1F2937` (gris carbón — fuerza, metal, seriedad)
- Secondary: `#F97316` (naranja fuego — chispa de soldadura, energía, acción)
- Accent: `#F3F4F6` (gris muy claro — limpieza, modernidad)

**Fuente display:** `Exo 2:wght@600;700;800` — geométrica, moderna, ligeramente industrial sin ser ruda

**Servicios típicos a listar:**
- Soldadura estructural (trabes, columnas, marcos)
- Herrería artística (portones, rejas, barandales, escaleras)
- Fabricación de muebles metálicos (mesas, sillas, estantes)
- Reparaciones y mantenimiento de estructuras
- Instalación y colocación incluida

**Frases de conversión que funcionan:**
- "Cotización gratis en menos de 24 horas"
- "Fabricamos a medida según tus planos o ideas"
- "Acero, fierro y aluminio de primera calidad"
- "Instalación incluida en toda la zona metropolitana"
- "+[X] portones y estructuras instaladas en [Ciudad]"
- "Tu obra lista en el tiempo acordado — garantizado"

**Elementos obligatorios para este nicho:**
- Galería de trabajos terminados como sección principal (es el vendedor más poderoso)
- CTA principal: "Solicitar cotización gratis" → WhatsApp con mensaje predefinido
- Sección de materiales con los que trabajan (acero inoxidable, fierro negro, aluminio, etc.)
- Proceso en 3 pasos: **Cotizas → Fabricamos → Instalamos**
- Zona de cobertura (muy importante: clientes necesitan saber si llegan a su domicilio)
- Badge o texto de garantía visible ("Garantía en soldaduras y acabados")

**Mensaje predefinido de WhatsApp para este nicho:**
```
Hola, me interesa una cotización para [tipo de trabajo]. 
¿Me pueden dar más información?
```
Encodeado: `Hola%2C%20me%20interesa%20una%20cotizaci%C3%B3n.%20%C2%BFMe%20pueden%20dar%20m%C3%A1s%20informaci%C3%B3n%3F`

**Secciones recomendadas:** hero, servicios, galería (prioritaria), proceso (3 pasos), por-qué, testimonios, contacto

**Nota de diseño:** Usar fondos oscuros (`bg-gray-900`) en hero y sección de proceso para dar contraste y sensación de solidez. Las cards de servicios y galería van sobre fondo claro. El botón CTA naranja debe destacar visualmente en ambos fondos.

---

### 🌿 Jardinería (Jardineros, Paisajistas, Mantenimiento de Jardines)

**Personalidad de marca:** Natural, cuidadoso, de confianza, transformador — transmite que el jardín quedará hermoso y bien cuidado  
**Paleta de colores:**
- Primary: `#14532D` (verde oscuro — naturaleza, vida, profesionalismo)
- Secondary: `#84CC16` (verde lima — frescura, acento de energía)
- Accent: `#F0FDF4` (verde muy claro — fondos de secciones, limpieza)

**Fuente display:** `Nunito:wght@600;700;800` — amigable, accesible, sin ser infantil

**Servicios típicos a listar:**
- Diseño y creación de jardines desde cero
- Poda de árboles, arbustos y setos
- Mantenimiento periódico (semanal, quincenal, mensual)
- Instalación de riego automático
- Limpieza de jardín y retiro de maleza
- Trasplante y siembra de plantas

**Frases de conversión que funcionan:**
- "Tu jardín, transformado en un día"
- "Mantenimiento sin que tengas que preocuparte por nada"
- "Presupuesto gratis en 24 horas"
- "Más de [X] jardines cuidados en [Ciudad]"
- "Servicio semanal, quincenal o mensual — tú decides"
- "Usamos productos seguros para niños y mascotas"

**Elementos obligatorios para este nicho:**
- Galería de antes/después como sección estrella (el cambio visual es el mejor argumento de venta)
- CTA principal: "Solicitar presupuesto gratis" → WhatsApp con mensaje predefinido
- Sección de servicios con descripción breve e ícono de planta/herramienta
- Proceso en 3 pasos: **Cotizamos → Trabajamos → Tú disfrutas**
- Zona de cobertura (colonias o municipios donde operan)
- Opción de plan de mantenimiento recurrente destacada

**Mensaje predefinido de WhatsApp para este nicho:**
```
Hola, me interesa un presupuesto para mantenimiento/diseño de jardín.
¿Me pueden dar más información?
```
Encodeado: `Hola%2C%20me%20interesa%20un%20presupuesto%20para%20mi%20jard%C3%ADn.%20%C2%BFMe%20pueden%20dar%20m%C3%A1s%20informaci%C3%B3n%3F`

**Secciones recomendadas:** hero, servicios, galería antes/después (prioritaria), proceso (3 pasos), por-qué, testimonios, contacto

**Nota de diseño:** El verde oscuro en el header y hero transmite seriedad y conexión con la naturaleza. Alternar secciones entre fondo `accent` (#F0FDF4) y blanco puro. El botón CTA en `secondary` (#84CC16) con texto oscuro tiene muy buen contraste y llama la atención sin saturar.

---

### 💇 Belleza y Bienestar (Salones, Spas, Estéticas)

**Personalidad de marca:** Elegante, cálido, exclusivo pero accesible, femenino/neutro  
**Paleta de colores (opción A — spa/lujo):**
- Primary: `#7C3AED` (violeta elegante)
- Secondary: `#F9A8D4` (rosa suave)
- Accent: `#FDF4FF` (lavanda muy claro)

**Paleta de colores (opción B — moderno/minimalista):**
- Primary: `#1C1917` (negro cálido)
- Secondary: `#D4A574` (dorado/champagne)
- Accent: `#FAFAF9` (blanco cálido)

**Fuente display:** `Playfair Display:wght@400;700`

**Frases de conversión que funcionan:**
- "Reserva tu cita en segundos"
- "Primera visita con [X]% de descuento"
- "Más de [X] clientas satisfechas"
- "Productos de primera calidad"
- "Ambiente relajante y privado"

**Elementos obligatorios para este nicho:**
- Botón de "Agendar cita" como CTA principal (link a WhatsApp con mensaje predefinido)
- Galería de antes/después o trabajos realizados
- Sección de servicios con precios (o rangos de precio)
- Reseñas de Google con foto y nombre
- Horarios de atención visibles

**Secciones recomendadas:** hero, servicios (con precios), galería, testimonios, equipo (opcional), contacto

---

### 👟 Zapaterías y Tiendas de Calzado/Accesorios

**Personalidad de marca:** Limpio, moderno, trendy — inspira confianza y variedad  
**Paleta de colores:**
- Primary: `#F7F6F2` (blanco roto cálido — fondo principal, sensación limpia y premium)
- Secondary: `#EF4444` (rojo energético — ofertas, CTAs, badges)
- Accent: `#111827` (casi negro — header, footer, textos principales, secciones oscuras)

**Lógica de uso de colores:**
- Fondo general de la página: `primary` (#F7F6F2) — claro y limpio
- Header y footer: `accent` (#111827) — oscuro con texto blanco
- Botones CTA: `secondary` (#EF4444) — rojo destaca en ambos fondos
- Texto principal: `accent` (#111827) sobre fondo `primary`
- Secciones alternadas: una clara (`primary`), una oscura (`accent`)

**Fuente display:** `Poppins:wght@600;700;800`

**Frases de conversión que funcionan:**
- "Modelos nuevos cada semana"
- "Envío a domicilio en [Ciudad]"
- "Todas las tallas disponibles"
- "Precio de fábrica"
- "Paga en parcialidades sin intereses"

**Elementos obligatorios para este nicho:**
- Sección de promoción/oferta prominente (si existe)
- **Sección de marcas** con logos en círculos (ver especificación abajo)
- Grid de productos destacados con foto, nombre y precio
- Indicadores de tallas disponibles
- Info de envío o zona de cobertura
- CTA hacia catálogo en WhatsApp o Instagram

**Secciones recomendadas:** hero (con oferta), marcas, productos-destacados, por-qué, galería, contacto

---

#### 🏷️ Especificación de la Sección de Marcas (`#marcas`)

Inspirada en el estilo de tiendas como Innvictus — fila horizontal de logos en círculos que comunica al visitante qué marcas puede encontrar en la tienda.

**Preguntar al cliente antes de construir:**
```
¿Qué marcas de calzado maneja tu tienda?
(ej: Nike, Adidas, Puma, New Balance, Skechers, Vans, Converse, etc.)
```

**Estructura visual:**
- Fondo blanco o `primary`
- Título centrado: "Marcas que manejamos" o "Encuentra tus marcas favoritas"
- Fila de círculos con borde gris claro, fondo blanco, scrollable en mobile
- Cada círculo: 80-100px, borde `border border-gray-200`, logo o nombre de la marca centrado
- En desktop: todos visibles en una fila. En mobile: scroll horizontal (`overflow-x-auto`)

**Código base para la sección de marcas:**
```html
<!-- SECCIÓN MARCAS -->
<section id="marcas" class="py-14 bg-white border-y border-gray-100">
  <div class="max-w-6xl mx-auto px-4">
    <p class="text-center text-sm font-semibold text-gray-400 uppercase tracking-widest mb-8">
      Encuentra tus marcas favoritas
    </p>
    <!-- Scroll horizontal en mobile, fila en desktop -->
    <div class="flex items-center gap-6 overflow-x-auto pb-2 scrollbar-hide
                md:justify-center md:flex-wrap md:overflow-visible">
      <!-- Repetir este bloque por cada marca -->
      <div class="flex-shrink-0 flex flex-col items-center gap-2 group cursor-pointer">
        <div class="w-20 h-20 rounded-full border-2 border-gray-200 
                    group-hover:border-gray-400 transition-colors
                    flex items-center justify-center bg-white shadow-sm">
          <!-- Si tiene imagen del logo: -->
          <!-- <img src="./images/marca-nike.png" alt="Nike" class="w-12 h-12 object-contain"> -->
          <!-- Si NO tiene imagen, usar texto del nombre: -->
          <span class="text-xs font-bold text-gray-700 text-center leading-tight px-2">
            [NOMBRE MARCA]
          </span>
        </div>
        <span class="text-xs text-gray-500 font-medium">[NOMBRE MARCA]</span>
      </div>
      <!-- /fin bloque marca -->
    </div>
  </div>
</section>
```

**Nota importante:** Si el cliente tiene los archivos PNG/SVG de los logos de las marcas, colocarlos en `./images/` y usar `<img>`. Si no los tiene, usar texto del nombre de la marca dentro del círculo — se ve igualmente limpio y profesional. Los logos de marcas reconocidas (Nike, Adidas, etc.) se pueden encontrar en sus press kits oficiales o en sitios como [brandlogos.net](https://brandlogos.net).

---

### ✈️ Agencias de Viajes y Turismo

**Personalidad de marca:** Soñador, aventurero, de confianza, experiencial  
**Paleta de colores:**
- Primary: `#0369A1` (azul cielo profundo)
- Secondary: `#F97316` (naranja cálido — aventura, sol)
- Accent: `#F0F9FF` (azul muy claro — cielo)

**Fuente display:** `Montserrat:wght@600;700;800`

**Frases de conversión que funcionan:**
- "Tu viaje soñado al mejor precio"
- "Incluye vuelo + hotel + traslados"
- "Atención personalizada 24/7"
- "Más de [X] viajeros felices"
- "Paga en cómodas mensualidades"
- "Cotiza gratis y sin compromiso"

**Elementos obligatorios para este nicho:**
- Hero con imagen de destino inspiracional
- Cards de paquetes con: destino, duración, precio desde, botón de cotizar
- Sección de destinos populares
- Formulario de cotización simple (destino, fechas, personas)
- Logos o sellos de confianza (IATA, SECTUR, etc. si aplica)

**Secciones recomendadas:** hero, paquetes-destacados, destinos, proceso (cotiza→planea→viaja), testimonios, contacto

---

## FASE 5 — COPY Y CONTENIDO

### Fórmula para el título del hero:
```
[Beneficio principal] + [Ubicación] + [Diferenciador]

Ejemplos:
✅ "Plomería profesional en Zapopan — llegamos en menos de 1 hora"
✅ "El spa que Guadalajara necesitaba — lujo a precios accesibles"
✅ "Los mejores paquetes a Cancún desde Guadalajara"
✅ "Zapatos de moda a precio directo de fábrica — Tlaquepaque"
```

### Fórmula para el subtítulo:
```
[Prueba social] + [Propuesta de valor] + [CTA implícita]

Ejemplo:
"Más de 500 familias en Zapopan confían en nosotros. 
Servicio garantizado, precios justos y atención inmediata."
```

### Reglas de copy:
- Párrafos máximo 2-3 líneas. El mexicano escanea, no lee.
- Usar "tú" (tuteo), no "usted" — a menos que sea un spa de lujo o médico.
- Números siempre en destacado: "**+500 clientes**", "**desde $299**", "**24/7**"
- Llamadas a la acción directas: "Llámanos ahora", "Mándanos un WhatsApp", "Ver paquetes"
- Evitar anglicismos innecesarios salvo que el nicho los use (ej. "spa", "tour")

---

## FASE 6 — SEO LOCAL

Siempre incluir estas optimizaciones:

### Meta tags (en el `<head>`):
```html
<meta name="description" content="[Servicio] en [Ciudad/Colonia]. [Beneficio principal]. [CTA]. Tel: [número]">
```

### Título de página:
```
[Nombre Negocio] | [Servicio] en [Ciudad] - [Diferenciador corto]
Ejemplo: "PlomeroGDL | Plomería 24 horas en Guadalajara - Diagnóstico Gratis"
```

### Schema markup básico (al final del body):
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "LocalBusiness",
  "name": "[NOMBRE_NEGOCIO]",
  "description": "[DESCRIPCION]",
  "telephone": "[TELEFONO]",
  "address": {
    "@type": "PostalAddress",
    "addressLocality": "[CIUDAD]",
    "addressRegion": "Jalisco",
    "addressCountry": "MX"
  },
  "openingHours": "[HORARIO]",
  "url": "[URL_DEL_SITIO]"
}
</script>
```

### Keywords locales a incluir naturalmente en el contenido:
```
[servicio] en [ciudad]
[servicio] [colonia]
[servicio] cerca de mí [ciudad]
[servicio] a domicilio [ciudad]
mejor [servicio] [ciudad]
[servicio] económico [ciudad]
```

---

## FASE 7 — ELEMENTOS DE CONVERSIÓN OBLIGATORIOS

Todo sitio generado con esta skill DEBE incluir:

### 1. CTA principal en hero
```html
<!-- Siempre dos botones: primario (WhatsApp) y secundario (ver servicios) -->
<a href="https://wa.me/52[NUMERO]" class="btn-primary">
  💬 Escríbenos por WhatsApp
</a>
<a href="#servicios" class="btn-secondary">
  Ver servicios
</a>
```

### 2. Barra de prueba social (debajo del hero)
```html
<!-- 3 stats del negocio -->
<div class="stats-bar">
  <div>+[X] clientes satisfechos</div>
  <div>[X] años de experiencia</div>
  <div>[X]⭐ en Google ([N] reseñas)</div>
</div>
```

### 3. Número de teléfono clickeable (si aplica)
```html
<a href="tel:+52[NUMERO]">[NUMERO FORMATEADO]</a>
```

### 4. Formulario de contacto simple (máximo 4 campos)
```
- Nombre
- Teléfono (o WhatsApp)
- Servicio de interés (select con opciones)
- Mensaje (opcional)
```
El formulario envía a WhatsApp con `window.open('https://wa.me/...')` en el submit.

### 5. Mapa de Google (si tiene dirección física)
```html
<iframe
  src="https://maps.google.com/maps?q=[DIRECCION_ENCODED]&output=embed"
  width="100%"
  height="300"
  loading="lazy"
  allowfullscreen>
</iframe>
```

---

## FASE 8 — CHECKLIST ANTES DE ENTREGAR

Antes de entregar el `index.html` al cliente, verificar:

- [ ] Se ve bien en mobile (375px) y desktop (1280px)
- [ ] Botón de WhatsApp flotante funciona con número correcto
- [ ] Todos los `href="tel:"` y `href="mailto:"` tienen datos reales
- [ ] No hay placeholders sin reemplazar (`[NOMBRE]`, `[COLOR]`, etc.)
- [ ] Las fuentes cargan correctamente
- [ ] El título `<title>` incluye nombre del negocio y ciudad
- [ ] La meta description tiene menos de 160 caracteres
- [ ] Hay al menos un `<h1>` en la página
- [ ] Todas las imágenes tienen atributo `alt`
- [ ] El formulario de contacto redirige a WhatsApp correctamente

---

## FASE 9 — DEPLOY

Subir los cambios al repositorio de GitHub.

```
git add .
git commit -m "descripción del cambio"
git push
```

---

## NOTAS FINALES PARA EL AGENTE

- Si no hay imágenes, usa gradientes CSS creativos o ilustraciones SVG inline — nunca dejes secciones vacías con texto de placeholder.
- El objetivo siempre es: **que el dueño del negocio pueda mostrárselo a sus clientes ese mismo día**.
- Prioriza la velocidad de entrega sobre la perfección. Una página buena entregada hoy vale más que una perfecta entregada en una semana.
