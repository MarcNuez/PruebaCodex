<template>
  <section id="contacto" class="section contact-section">
    <ScrollDriftSection class="container two-column-grid contact-grid" direction="right">
      <RevealOnScroll>
        <div>
          <SectionIntro
            eyebrow="Contacto"
            title="Unete a la lista prioritaria y recibe informacion clara antes del lanzamiento."
            description="Formulario de captacion frontend con validacion. Listo para conectar mas adelante con un CRM, email marketing o ecommerce."
          />
          <div class="contact-aside">
            <p>Que recibiras:</p>
            <ul>
              <li>Informacion sobre la formula y su enfoque</li>
              <li>Novedades de lanzamiento y acceso prioritario</li>
              <li>Consejos sencillos sobre fuerza, energia y bienestar diario</li>
            </ul>
          </div>
        </div>
      </RevealOnScroll>

      <RevealOnScroll delay="120ms">
        <form class="contact-form" @submit.prevent="handleSubmit" novalidate>
          <label>
            Nombre
            <input v-model.trim="form.name" type="text" name="name" placeholder="Tu nombre" />
            <span v-if="errors.name" class="field-error">{{ errors.name }}</span>
          </label>

          <label>
            Email
            <input v-model.trim="form.email" type="email" name="email" placeholder="tu@email.com" />
            <span v-if="errors.email" class="field-error">{{ errors.email }}</span>
          </label>

          <label>
            Rango de edad
            <select v-model="form.ageRange" name="ageRange">
              <option value="">Selecciona una opcion</option>
              <option v-for="range in options.ageRanges" :key="range" :value="range">{{ range }}</option>
            </select>
            <span v-if="errors.ageRange" class="field-error">{{ errors.ageRange }}</span>
          </label>

          <label>
            Objetivo principal
            <select v-model="form.goal" name="goal">
              <option value="">Selecciona una opcion</option>
              <option v-for="goal in options.goals" :key="goal" :value="goal">{{ goal }}</option>
            </select>
            <span v-if="errors.goal" class="field-error">{{ errors.goal }}</span>
          </label>

          <label>
            Mensaje
            <textarea
              v-model.trim="form.message"
              name="message"
              rows="4"
              placeholder="Cuentanos que te gustaria mejorar o resolver."
            />
            <span v-if="errors.message" class="field-error">{{ errors.message }}</span>
          </label>

          <button type="submit" class="button button-primary form-submit">
            Quiero recibir informacion
          </button>

          <p v-if="submitMessage" class="form-success">{{ submitMessage }}</p>
        </form>
      </RevealOnScroll>
    </ScrollDriftSection>
  </section>
</template>

<script setup>
import { reactive, ref } from 'vue'
import RevealOnScroll from '@/components/RevealOnScroll.vue'
import ScrollDriftSection from '@/components/ScrollDriftSection.vue'
import SectionIntro from '@/components/SectionIntro.vue'

defineProps({
  options: {
    type: Object,
    required: true,
  },
})

const form = reactive({
  name: '',
  email: '',
  ageRange: '',
  goal: '',
  message: '',
})

const errors = reactive({
  name: '',
  email: '',
  ageRange: '',
  goal: '',
  message: '',
})

const submitMessage = ref('')

const resetErrors = () => {
  Object.keys(errors).forEach((key) => {
    errors[key] = ''
  })
}

const validateEmail = (email) => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)

const handleSubmit = () => {
  resetErrors()
  submitMessage.value = ''

  if (!form.name) errors.name = 'Introduce tu nombre.'
  if (!form.email) errors.email = 'Introduce tu email.'
  else if (!validateEmail(form.email)) errors.email = 'Introduce un email valido.'
  if (!form.ageRange) errors.ageRange = 'Selecciona tu rango de edad.'
  if (!form.goal) errors.goal = 'Selecciona tu objetivo principal.'
  if (!form.message) errors.message = 'Cuentanos brevemente que buscas.'
  else if (form.message.length < 12) errors.message = 'Escribe al menos 12 caracteres.'

  const hasErrors = Object.values(errors).some(Boolean)

  if (hasErrors) return

  submitMessage.value =
    'Gracias. Tu solicitud se ha registrado en esta demo y el formulario esta listo para conectarse con tu herramienta real.'

  form.name = ''
  form.email = ''
  form.ageRange = ''
  form.goal = ''
  form.message = ''
}
</script>
