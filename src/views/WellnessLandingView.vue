<template>
  <div class="page-shell wellness-page" :data-scroll-animation="scrollAnimation">
    <header class="wellness-header">
      <div class="container wellness-header-inner">
        <a href="#wellness-inicio" class="wellness-brand" @click.prevent="scrollToSection('#wellness-inicio')">Equilibria 45+</a>
        <nav class="wellness-nav" aria-label="Principal Equilibria">
          <a v-for="item in sectionNav" :key="item.id" :href="`#${item.id}`" @click.prevent="scrollToSection(`#${item.id}`)">{{ item.label }}</a>
        </nav>
        <a href="#comprar" class="button button-primary wellness-header-cta" @click.prevent="scrollToSection('#comprar')">Rutina 30 dias</a>
      </div>
    </header>

    <main ref="scroller" class="wellness-horizontal-main">
      <section id="wellness-inicio" class="wellness-panel wellness-panel--hero">
        <div class="container wellness-panel-shell">
          <div class="wellness-hero-grid">
            <div class="wellness-hero-copy">
              <p class="section-eyebrow">Bienestar femenino con base cientifica</p>
              <h1>Recupera tu energia y tu bienestar con una rutina pensada para tu etapa.</h1>
              <p class="wellness-hero-text">Equilibrio hormonal, huesos fuertes y menos fatiga con una propuesta clara, amable y sostenible.</p>
              <div class="wellness-hero-actions">
                <a href="#ciencia" class="button button-primary" @click.prevent="scrollToSection('#ciencia')">Descubre como funciona</a>
                <a href="#opiniones" class="button button-secondary" @click.prevent="scrollToSection('#opiniones')">Ver experiencias</a>
              </div>
              <div class="wellness-hero-points">
                <article v-for="point in heroPoints" :key="point.title" class="wellness-mini-card">
                  <strong>{{ point.title }}</strong>
                  <p>{{ point.text }}</p>
                </article>
              </div>
            </div>

            <div class="wellness-hero-photo-card">
              <img src="https://images.unsplash.com/photo-1517841905240-472988babdf9?auto=format&fit=crop&w=1200&q=80" alt="Mujer adulta sonriendo al aire libre con sensacion de bienestar y energia" />
              <div class="wellness-photo-caption">
                <span class="product-tag">Rutina amable, resultados sostenibles</span>
                <p>Una formula pensada para acompanarte con sencillez durante los cambios de esta etapa.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section id="entendemos" class="wellness-panel wellness-panel--soft">
        <div class="container wellness-panel-shell">
          <div class="section-intro">
            <p class="section-eyebrow">Te entendemos</p>
            <h2>Tu cuerpo cambia. Tu energia diaria tambien.</h2>
            <p class="section-description">Muchas mujeres entre los 46 y 60 anos conviven con cansancio, molestias fisicas o una sensacion de desajuste que no siempre saben como abordar.</p>
          </div>
          <div class="wellness-grid wellness-grid--4">
            <article v-for="item in empathyCards" :key="item.title" class="wellness-card">
              <h3>{{ item.title }}</h3>
              <p>{{ item.text }}</p>
            </article>
          </div>
        </div>
      </section>

      <section id="ciencia" class="wellness-panel wellness-panel--tinted">
        <div class="container wellness-panel-shell">
          <div class="section-intro">
            <p class="section-eyebrow">La solucion</p>
            <h2>Una rutina clara para apoyar energia, huesos y equilibrio.</h2>
            <p class="section-description">Explicado con lenguaje cercano y sustentado por ingredientes con respaldo cientifico.</p>
          </div>
          <div class="wellness-grid wellness-grid--2">
            <article class="wellness-card wellness-card--large">
              <strong class="wellness-tag">Infografia en 45 segundos</strong>
              <h3>Comprension rapida</h3>
              <p>Como la combinacion de proteina, vitamina D3 y magnesio ayuda a sostener energia, masa muscular y bienestar diario.</p>
            </article>
            <div class="wellness-stack">
              <article v-for="ingredient in ingredients" :key="ingredient.name" class="wellness-card">
                <span class="wellness-tag">{{ ingredient.kicker }}</span>
                <h3>{{ ingredient.name }}</h3>
                <p>{{ ingredient.text }}</p>
              </article>
            </div>
          </div>
          <div class="wellness-detail">
            <button type="button" class="button button-secondary" @click="scienceOpen = !scienceOpen">
              {{ scienceOpen ? 'Ocultar detalle cientifico' : 'Profundizar en la ciencia' }}
            </button>
            <Transition name="science-panel">
              <div v-if="scienceOpen" class="wellness-grid wellness-grid--3">
                <article v-for="detail in scienceDetails" :key="detail.title" class="wellness-card">
                  <h3>{{ detail.title }}</h3>
                  <p>{{ detail.text }}</p>
                </article>
              </div>
            </Transition>
          </div>
        </div>
      </section>

      <section id="confianza" class="wellness-panel">
        <div class="container wellness-panel-shell">
          <div class="section-intro">
            <p class="section-eyebrow">Respaldo</p>
            <h2>Respaldado por la ciencia y por una presentacion limpia.</h2>
          </div>
          <div class="wellness-grid wellness-grid--4">
            <article class="wellness-card wellness-card--large">
              <span class="wellness-tag">Lab verified</span>
              <h3>Formula verificada y pensada para adherencia real</h3>
              <p>El objetivo no es impresionarte con tecnicismos, sino ofrecer una rutina fiable y entendible.</p>
            </article>
            <article v-for="pillar in trustPillars" :key="pillar.title" class="wellness-card">
              <h3>{{ pillar.title }}</h3>
              <p>{{ pillar.text }}</p>
            </article>
          </div>
        </div>
      </section>

      <section id="opiniones" class="wellness-panel wellness-panel--tinted">
        <div class="container wellness-panel-shell">
          <div class="wellness-section-head">
            <div class="section-intro">
              <p class="section-eyebrow">Prueba social</p>
              <h2>Mujeres reales, resultados percibidos de forma realista.</h2>
            </div>
            <div class="wellness-controls">
              <button type="button" class="wellness-carousel-button" @click="prevTestimonial">Anterior</button>
              <button type="button" class="wellness-carousel-button" @click="nextTestimonial">Siguiente</button>
            </div>
          </div>
          <div class="wellness-grid wellness-grid--3">
            <article v-for="testimonial in visibleTestimonials" :key="testimonial.name" class="wellness-card">
              <div class="wellness-testimonial-top">
                <img :src="testimonial.image" :alt="testimonial.alt" class="wellness-avatar" />
                <div>
                  <strong>{{ testimonial.name }}</strong>
                  <span>{{ testimonial.role }}</span>
                </div>
              </div>
              <p class="wellness-quote">"{{ testimonial.quote }}"</p>
            </article>
          </div>
        </div>
      </section>

      <section id="recursos" class="wellness-panel">
        <div class="container wellness-panel-shell">
          <div class="section-intro">
            <p class="section-eyebrow">Generacion de valor</p>
            <h2>Recursos utiles para sentirte mejor y sostener tus habitos.</h2>
          </div>
          <div class="wellness-grid wellness-grid--2">
            <a v-for="resource in resources" :key="resource.title" :href="resource.href" target="_blank" rel="noreferrer" class="wellness-card wellness-resource-card">
              <span class="wellness-tag">Abrir recurso</span>
              <h3>{{ resource.title }}</h3>
              <p>{{ resource.text }}</p>
            </a>
          </div>
        </div>
      </section>

      <section id="faq" class="wellness-panel wellness-panel--tinted">
        <div class="container wellness-panel-shell">
          <div class="section-intro">
            <p class="section-eyebrow">Preguntas frecuentes</p>
            <h2>Resolver frenos de compra con claridad ayuda mas que presionar.</h2>
          </div>
          <div class="wellness-stack">
            <article v-for="(item, index) in faqItems" :key="item.question" class="wellness-card wellness-faq-item">
              <button type="button" class="wellness-faq-trigger" :aria-expanded="String(openFaqIndex === index)" @click="toggleFaq(index)">
                <span>{{ item.question }}</span>
                <strong>{{ openFaqIndex === index ? '-' : '+' }}</strong>
              </button>
              <Transition name="faq-panel">
                <div v-if="openFaqIndex === index" class="wellness-faq-answer">
                  <p>{{ item.answer }}</p>
                </div>
              </Transition>
            </article>
          </div>
        </div>
      </section>

      <section id="comprar" class="wellness-panel wellness-panel--final">
        <div class="container wellness-panel-shell">
          <div class="wellness-grid wellness-grid--2 wellness-final-grid">
            <article class="wellness-card wellness-card--large">
              <p class="section-eyebrow">Empieza ahora</p>
              <h2>Comprar ahora y recuperar tu energia.</h2>
              <p>Una propuesta clara para mujeres que quieren sentirse mejor, sin rutinas agresivas ni mensajes complicados.</p>
              <div class="wellness-final-list">
                <span>Equilibrio hormonal</span>
                <span>Apoyo oseo</span>
                <span>Menos fatiga percibida</span>
              </div>
              <a href="#wellness-inicio" class="button button-primary" @click.prevent="scrollToSection('#wellness-inicio')">Volver al inicio</a>
            </article>
            <article class="wellness-card wellness-product-card">
              <div class="wellness-product-bottle" aria-hidden="true">
                <div class="wellness-product-cap" />
                <div class="wellness-product-label">Equilibria 45+</div>
              </div>
              <p>Suplemento de bienestar femenino pensado para acompanar la vida activa con una toma sencilla.</p>
            </article>
          </div>
        </div>
      </section>
    </main>
  </div>
</template>

<script setup>
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import { gsap } from 'gsap'

const props = defineProps({
  scrollAnimation: {
    type: String,
    default: 'soft-slide',
  },
})

const scroller = ref(null)
const isDesktopHorizontal = ref(false)
const scienceOpen = ref(false)
const openFaqIndex = ref(0)
const currentTestimonialIndex = ref(0)
const panelProgress = ref(0)

let panels = []
let panelAnimators = []

const sectionNav = [
  { label: 'Beneficios', id: 'entendemos' },
  { label: 'Ingredientes', id: 'ciencia' },
  { label: 'Opiniones', id: 'opiniones' },
  { label: 'FAQ', id: 'faq' },
]

const heroPoints = [
  { title: 'Pensado para 46-60', text: 'Mensajes, ritmo y beneficios alineados con esta etapa vital.' },
  { title: 'Ciencia entendible', text: 'Respaldo real explicado con un tono calido y profesional.' },
  { title: 'Rutina simple', text: 'Sin protocolos complejos ni barreras para empezar.' },
]

const empathyCards = [
  { title: 'Sentimiento de fatiga constante', text: 'Dias que arrancan con menos chispa y jornadas que pesan mas de lo habitual.' },
  { title: 'Molestias o dolores fisicos', text: 'Rigidez, pesadez o incomodidades que afectan el ritmo diario y el descanso.' },
  { title: 'Cambios hormonales', text: 'Etapas de transicion que alteran equilibrio, estado de animo y sensacion general.' },
  { title: 'Necesidad de algo claro', text: 'No mas ruido ni formulas imposibles: una solucion que se entienda y se use.' },
]

const ingredients = [
  { kicker: 'Ingrediente principal', name: 'Proteina funcional de alta biodisponibilidad', text: 'Apoya masa muscular y sensacion de energia sostenida, clave en esta etapa.' },
  { kicker: 'Apoyo oseo', name: 'Vitamina D3 + K2', text: 'Una dupla habitual en estrategias orientadas a mantenimiento oseo y absorcion adecuada.' },
  { kicker: 'Equilibrio diario', name: 'Magnesio de buena tolerancia', text: 'Muy valorado por su relacion con descanso, sistema neuromuscular y bienestar general.' },
]

const scienceDetails = [
  { title: 'Energia y fatiga', text: 'El soporte nutricional adecuado puede ayudar a sostener vitalidad cotidiana cuando la alimentacion no cubre todo lo necesario.' },
  { title: 'Huesos y estructura', text: 'A partir de esta edad, reforzar habitos de cuidado oseo cobra especial relevancia dentro de una estrategia completa de bienestar.' },
  { title: 'Uso realista', text: 'La adherencia mejora cuando la toma es simple, el mensaje es claro y el producto no se siente ajeno a tu vida diaria.' },
]

const trustPillars = [
  { title: 'Natural', text: 'Selecciones limpias y un tono visual calmado que transmite bienestar y credibilidad.' },
  { title: 'Sin artificiales', text: 'Una forma de reforzar la percepcion de sencillez y pureza que esta audiencia busca.' },
  { title: 'Clinicamente probado', text: 'La comunicacion prioriza criterios verificables y evita promesas estridentes.' },
]

const testimonials = [
  { name: 'Isabel, 49', role: 'Directora comercial', quote: 'Me gusto que hablaba claro. No parecia un suplemento de moda, sino una ayuda seria para volver a sentirme con mas energia.', image: 'https://images.unsplash.com/photo-1551836022-deb4988cc6c0?auto=format&fit=crop&w=400&q=80', alt: 'Mujer adulta sonriendo en interior luminoso' },
  { name: 'Rocio, 54', role: 'Profesora', quote: 'Lo integre sin esfuerzo en el desayuno. Con el tiempo senti mas estabilidad y menos sensacion de agotamiento.', image: 'https://images.unsplash.com/photo-1544005313-94ddf0286df2?auto=format&fit=crop&w=400&q=80', alt: 'Mujer de mediana edad con expresion relajada' },
  { name: 'Carmen, 58', role: 'Abogada', quote: 'Me convencio la mezcla entre cercania y ciencia. No necesito exageraciones, necesito algo que entienda y use.', image: 'https://images.unsplash.com/photo-1488426862026-3ee34a7d66df?auto=format&fit=crop&w=400&q=80', alt: 'Mujer madura en retrato natural' },
  { name: 'Marta, 52', role: 'Consultora freelance', quote: 'La garantia y el enfoque femenino me dieron confianza. Se nota pensado para una etapa real de la vida.', image: 'https://images.unsplash.com/photo-1573496359142-b8d87734a5a2?auto=format&fit=crop&w=400&q=80', alt: 'Mujer adulta elegante sonriendo a camara' },
]

const resources = [
  { title: 'Recetas Faciles y Saludables', text: 'Ideas simples para desayunos, meriendas y comidas que apoyen una rutina de bienestar sostenible.', href: 'https://www.healthline.com/nutrition/healthy-recipes' },
  { title: 'Habitos para Sentirme Mejor', text: 'Pequenos ajustes diarios relacionados con descanso, movimiento y nutricion consciente.', href: 'https://www.nia.nih.gov/health/exercise-and-physical-activity' },
]

const faqItems = [
  { question: 'Es natural?', answer: 'La propuesta parte de una formulacion limpia y explicada con transparencia, priorizando ingredientes bien entendidos y evitando un lenguaje artificioso.' },
  { question: 'Cuanto tardan los resultados?', answer: 'Lo razonable es hablar de constancia. La percepcion de bienestar puede variar, y el producto se plantea como apoyo dentro de una rutina sostenida.' },
  { question: 'Como se toma?', answer: 'La idea es una integracion simple en el desayuno o en un momento fijo del dia, para favorecer la adherencia sin complicaciones.' },
  { question: 'Es adecuado durante cambios hormonales?', answer: 'La comunicacion y el enfoque estan pensados justamente para esta etapa, aunque siempre conviene personalizar cualquier rutina con criterio profesional si hay dudas especificas.' },
]

const visibleTestimonials = computed(() => {
  const rotated = [...testimonials.slice(currentTestimonialIndex.value), ...testimonials.slice(0, currentTestimonialIndex.value)]
  return rotated.slice(0, 3)
})

const buildPanelAnimators = () => {
  panels = scroller.value ? [...scroller.value.querySelectorAll('.wellness-panel')] : []

  panelAnimators = panels.map((panel) => {
    gsap.set(panel, {
      transformOrigin: '50% 50%',
      x: 0,
      y: 0,
      scale: 1,
      opacity: 1,
      '--panel-blur': '0px',
    })

    return {
      x: gsap.quickTo(panel, 'x', { duration: 0.6, ease: 'power3.out' }),
      y: gsap.quickTo(panel, 'y', { duration: 0.6, ease: 'power3.out' }),
      scale: gsap.quickTo(panel, 'scale', { duration: 0.6, ease: 'power3.out' }),
      opacity: gsap.quickTo(panel, 'opacity', { duration: 0.45, ease: 'power2.out' }),
      blur: gsap.quickTo(panel, '--panel-blur', { duration: 0.6, ease: 'power2.out' }),
    }
  })
}

const panelTargetsFor = (delta) => {
  const abs = Math.min(Math.abs(delta), 1.6)

  if (!isDesktopHorizontal.value) {
    return { x: 0, y: 0, scale: 1, opacity: 1, blur: '0px' }
  }

  if (props.scrollAnimation === 'fade') {
    return {
      x: 0,
      y: 0,
      scale: 1 - abs * 0.06,
      opacity: 1 - abs * 0.32,
      blur: '0px',
    }
  }

  if (props.scrollAnimation === 'depth') {
    return {
      x: delta * -52,
      y: 0,
      scale: 1 - abs * 0.09,
      opacity: 1 - abs * 0.22,
      blur: `${abs * 2.2}px`,
    }
  }

  if (props.scrollAnimation === 'lift') {
    return {
      x: delta * -46,
      y: abs * 16,
      scale: 1 - abs * 0.05,
      opacity: 1 - abs * 0.18,
      blur: '0px',
    }
  }

  return {
    x: delta * -56,
    y: 0,
    scale: 1 - abs * 0.02,
    opacity: 1 - abs * 0.08,
    blur: '0px',
  }
}

const applyPanelTransforms = () => {
  if (!panelAnimators.length) {
    return
  }

  panelAnimators.forEach((animator, index) => {
    const targets = panelTargetsFor(index - panelProgress.value)
    animator.x(targets.x)
    animator.y(targets.y)
    animator.scale(targets.scale)
    animator.opacity(targets.opacity)
    animator.blur(targets.blur)
  })
}

const syncLayoutMode = () => {
  isDesktopHorizontal.value = window.matchMedia('(pointer: fine)').matches && window.innerWidth > 900
  syncPanelProgress()
}

const syncPanelProgress = () => {
  if (!scroller.value || !isDesktopHorizontal.value) {
    panelProgress.value = 0
    applyPanelTransforms()
    return
  }

  panelProgress.value = scroller.value.scrollLeft / Math.max(scroller.value.clientWidth, 1)
  applyPanelTransforms()
}

const scrollToSection = (selector) => {
  const element = scroller.value?.querySelector(selector)
  if (!element) return
  if (isDesktopHorizontal.value && scroller.value) {
    scroller.value.scrollTo({ left: element.offsetLeft, behavior: 'smooth' })
    window.requestAnimationFrame(syncPanelProgress)
    return
  }
  element.scrollIntoView({ behavior: 'smooth', block: 'start' })
}

const handleWheel = (event) => {
  if (!isDesktopHorizontal.value || !scroller.value) return
  if (scroller.value.scrollWidth <= scroller.value.clientWidth + 4) return
  event.preventDefault()
  scroller.value.scrollBy({ left: event.deltaY + event.deltaX, behavior: 'auto' })
  syncPanelProgress()
}

const handleKeydown = (event) => {
  if (!isDesktopHorizontal.value || !scroller.value) return
  const step = Math.round(window.innerWidth * 0.88)
  if (['ArrowRight', 'ArrowDown', 'PageDown', ' '].includes(event.key)) {
    event.preventDefault()
    scroller.value.scrollBy({ left: step, behavior: 'smooth' })
  }
  if (['ArrowLeft', 'ArrowUp', 'PageUp'].includes(event.key)) {
    event.preventDefault()
    scroller.value.scrollBy({ left: -step, behavior: 'smooth' })
  }
}

const nextTestimonial = () => {
  currentTestimonialIndex.value = (currentTestimonialIndex.value + 1) % testimonials.length
}

const prevTestimonial = () => {
  currentTestimonialIndex.value = (currentTestimonialIndex.value - 1 + testimonials.length) % testimonials.length
}

const toggleFaq = (index) => {
  openFaqIndex.value = openFaqIndex.value === index ? -1 : index
}

onMounted(() => {
  buildPanelAnimators()
  syncLayoutMode()

  if (scroller.value) {
    scroller.value.addEventListener('wheel', handleWheel, { passive: false })
    scroller.value.addEventListener('scroll', syncPanelProgress, { passive: true })
  }

  window.addEventListener('resize', syncLayoutMode)
  window.addEventListener('keydown', handleKeydown)
  syncPanelProgress()
})

watch(() => props.scrollAnimation, applyPanelTransforms)

onBeforeUnmount(() => {
  if (scroller.value) {
    scroller.value.removeEventListener('wheel', handleWheel)
    scroller.value.removeEventListener('scroll', syncPanelProgress)
  }

  window.removeEventListener('resize', syncLayoutMode)
  window.removeEventListener('keydown', handleKeydown)
  gsap.killTweensOf('.wellness-panel')
})
</script>

<style scoped>
.wellness-page { --wellness-surface: rgba(255,255,255,.8); --wellness-border: rgba(95,119,104,.14); --wellness-shadow: 0 22px 46px rgba(66,88,75,.12); height: 100svh; overflow: hidden; }
.wellness-header { position: fixed; top: 0; left: 0; width: 100%; z-index: 18; padding: 1rem 0; background: color-mix(in srgb, var(--color-background) 82%, white 18%); border-bottom: 1px solid var(--wellness-border); backdrop-filter: blur(18px); }
.wellness-horizontal-main { display: flex; height: 100svh; overflow-x: auto; overflow-y: hidden; scroll-snap-type: x mandatory; scroll-behavior: smooth; scrollbar-width: none; }
.wellness-horizontal-main::-webkit-scrollbar, .wellness-panel::-webkit-scrollbar { display: none; }
.wellness-panel { flex: 0 0 100vw; width: 100vw; min-width: 100vw; min-height: 100svh; height: 100svh; overflow-y: auto; overflow-x: hidden; scroll-snap-align: start; transition: none; transform: translate3d(0,0,0) scale(1); opacity: 1; filter: blur(var(--panel-blur, 0px)); will-change: transform, opacity, filter; }
.wellness-panel--soft { background: linear-gradient(180deg, rgba(255,255,255,.22), rgba(255,255,255,.04)); }
.wellness-panel--tinted { background: linear-gradient(180deg, var(--gradient-tint), var(--gradient-tint-end)); }
.wellness-panel--final { background: radial-gradient(circle at 82% 20%, rgba(169,204,227,.24), transparent 22%), linear-gradient(180deg, rgba(255,255,255,.18), rgba(255,255,255,0)); }
.wellness-panel-shell { min-height: 100svh; padding: 5.9rem 0 2.2rem; display: grid; align-content: center; justify-items: center; gap: 1rem; }
.wellness-header-inner, .wellness-nav, .wellness-hero-actions, .wellness-controls, .wellness-final-list { display: flex; align-items: center; }
.wellness-header-inner, .wellness-section-head { justify-content: space-between; gap: 1.2rem; }
.wellness-nav { gap: .7rem; }
.wellness-brand { font-size: 1.05rem; font-weight: 800; letter-spacing: .08em; text-transform: uppercase; color: var(--color-primary-deep); }
.wellness-nav a, .wellness-footer-link { padding: .55rem .9rem; border-radius: 999px; color: var(--color-text-muted); font-size: .9rem; }
.section-intro, .wellness-detail, .wellness-section-head, .wellness-grid, .wellness-stack, .wellness-hero-grid { width: min(100%, 1120px); margin: 0 auto; }
.section-intro { max-width: 48rem; text-align: center; }
.section-intro .section-description { margin-inline: auto; }
.wellness-grid { display: grid; gap: 1rem; }
.wellness-grid--2 { grid-template-columns: repeat(2, minmax(0, 1fr)); }
.wellness-grid--3 { grid-template-columns: repeat(3, minmax(0, 1fr)); }
.wellness-grid--4 { grid-template-columns: repeat(4, minmax(0, 1fr)); }
.wellness-stack, .wellness-hero-points { display: grid; gap: 1rem; }
.wellness-hero-grid { display: grid; grid-template-columns: 1.04fr .96fr; gap: 1.5rem; align-items: center; width: min(100%, 1080px); min-height: calc(100svh - 8.4rem); margin: 0 auto; }
.wellness-hero-copy { max-width: 35rem; margin-inline: auto; text-align: center; }
.wellness-hero-copy h1 { max-width: 12ch; margin-inline: auto; font-size: clamp(2.55rem, 4vw, 4.1rem); line-height: .96; }
.wellness-hero-text { max-width: 34rem; margin: .9rem auto 0; font-size: 1rem; }
.wellness-hero-actions { gap: .9rem; flex-wrap: wrap; justify-content: center; margin-top: 1.15rem; }
.wellness-hero-photo-card, .wellness-card { border: 1px solid var(--wellness-border); border-radius: 28px; background: var(--wellness-surface); backdrop-filter: blur(14px); box-shadow: var(--wellness-shadow); }
.wellness-card, .wellness-hero-photo-card { padding: 1rem; }
.wellness-card--large { padding: 1.2rem; }
.wellness-hero-photo-card { padding: 0; overflow: hidden; max-width: 32rem; margin-inline: auto; align-self: center; }
.wellness-hero-photo-card img { width: 100%; height: min(48svh, 27rem); object-fit: cover; object-position: center 18%; }
.wellness-photo-caption { display: grid; gap: .55rem; padding: .95rem 1rem 1rem; }
.wellness-tag { display: inline-block; font-size: .8rem; font-weight: 800; letter-spacing: .12em; text-transform: uppercase; color: var(--color-secondary); }
.wellness-section-head { align-items: center; }
.wellness-controls { gap: .7rem; justify-content: center; }
.wellness-carousel-button, .wellness-faq-trigger { font: inherit; }
.wellness-carousel-button { padding: .7rem 1rem; border: 1px solid var(--wellness-border); border-radius: 999px; background: rgba(255,255,255,.65); color: var(--color-primary-deep); cursor: pointer; }
.wellness-card { text-align: center; }
.wellness-testimonial-top { display: grid; grid-template-columns: auto 1fr; gap: .9rem; align-items: center; justify-content: center; text-align: left; }
.wellness-avatar { width: 3.5rem; height: 3.5rem; border-radius: 999px; object-fit: cover; }
.wellness-quote { margin-top: 1rem; color: var(--color-text); }
.wellness-resource-card { display: block; }
.wellness-faq-item { padding: .2rem; }
.wellness-faq-trigger { display: flex; align-items: center; justify-content: space-between; width: 100%; padding: .9rem; border: 0; border-radius: 22px; background: transparent; color: var(--color-primary-deep); text-align: left; cursor: pointer; }
.wellness-faq-answer { padding: 0 .9rem .9rem; }
.wellness-final-grid { align-items: center; }
.wellness-final-list { gap: .6rem; flex-wrap: wrap; justify-content: center; margin: 1rem 0 1.1rem; }
.wellness-final-list span { padding: .45rem .8rem; border-radius: 999px; background: rgba(255,255,255,.58); color: var(--color-primary-deep); font-size: .82rem; font-weight: 700; }
.wellness-product-card { display: grid; place-items: center; gap: 1rem; min-height: 19rem; background: linear-gradient(180deg, rgba(255,255,255,.75), rgba(169,204,227,.16)); }
.wellness-product-bottle { position: relative; display: grid; place-items: center; width: 13rem; height: 16rem; border-radius: 2.6rem; background: linear-gradient(180deg, rgba(255,255,255,.96), rgba(245,245,220,.85)); border: 1px solid rgba(95,119,104,.16); box-shadow: 0 30px 40px rgba(66,88,75,.12); }
.wellness-product-cap { position: absolute; top: -1rem; width: 6rem; height: 1.8rem; border-radius: 999px; background: rgba(169,204,227,.85); }
.wellness-product-label { width: 72%; padding: 1.2rem .8rem; border-radius: 1.4rem; background: rgba(143,188,143,.2); color: var(--color-primary-deep); font-weight: 800; letter-spacing: .08em; text-align: center; }
.science-panel-enter-active, .science-panel-leave-active, .faq-panel-enter-active, .faq-panel-leave-active { transition: opacity 220ms ease, transform 260ms ease; }
.science-panel-enter-from, .science-panel-leave-to, .faq-panel-enter-from, .faq-panel-leave-to { opacity: 0; transform: translateY(-8px); }

@media (max-width: 1280px) {
  .wellness-grid--4, .wellness-grid--3 { grid-template-columns: repeat(2, minmax(0, 1fr)); }
}

@media (max-width: 1100px) {
  .wellness-nav { display: none; }
  .wellness-hero-grid, .wellness-grid--2 { grid-template-columns: 1fr; }
  .wellness-hero-grid { min-height: auto; }
}

@media (max-width: 900px) {
  .wellness-page { height: auto; overflow: visible; }
  .wellness-horizontal-main { display: block; height: auto; overflow: visible; scroll-snap-type: none; }
  .wellness-panel { width: auto; min-width: 0; min-height: auto; height: auto; overflow: visible; transform: none !important; filter: none !important; opacity: 1 !important; }
  .wellness-panel-shell { min-height: auto; padding: 5.8rem 0 3rem; justify-items: stretch; align-content: start; }
  .section-intro, .wellness-detail, .wellness-section-head, .wellness-grid, .wellness-stack, .wellness-hero-grid { width: 100%; }
  .section-intro, .wellness-hero-copy, .wellness-card { text-align: left; }
  .wellness-hero-actions, .wellness-final-list, .wellness-controls { justify-content: flex-start; }
}

@media (max-width: 640px), (pointer: coarse) {
  .wellness-header { padding: .9rem 0; }
  .wellness-header-inner, .wellness-section-head { flex-direction: column; align-items: start; }
  .wellness-grid--2, .wellness-grid--3, .wellness-grid--4 { grid-template-columns: 1fr; }
  .wellness-panel-shell { padding-top: 5.7rem; }
  .wellness-hero-actions, .wellness-controls, .wellness-final-list { flex-direction: column; align-items: stretch; }
  .wellness-header-cta, .wellness-carousel-button { width: 100%; }
  .wellness-hero-copy h1 { max-width: 100%; font-size: clamp(2.45rem, 11vw, 3.5rem); }
  .wellness-hero-photo-card img { height: min(24rem, 52vw); }
}
</style>
