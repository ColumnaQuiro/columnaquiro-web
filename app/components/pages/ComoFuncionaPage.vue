<script setup lang="ts">
import { computed, onMounted, onUnmounted, ref } from 'vue'
import { useAppI18n } from '@/composables/useAppI18n'
import { useSeo } from '@/composables/useSeo'
import CtaBanner from '@/components/ui/CtaBanner.vue'
import FaqAccordion from '@/components/ui/FaqAccordion.vue'
import PageHero from '@/components/ui/PageHero.vue'
import { clinic, socialLinks } from '@/data/clinic'

const whatsappUrl = computed(() => socialLinks.find((link) => link.label === 'WhatsApp')?.href ?? '')

const { locale } = useAppI18n()

const activeStage = ref(0)
const stageRefs = ref<HTMLElement[]>([])
let observer: IntersectionObserver | undefined

function setStageRef(el: Element | null, index: number) {
  if (el instanceof HTMLElement) stageRefs.value[index] = el
}

function closestStageToCenter() {
  const viewportCenter = window.innerHeight / 2
  let closest = 0
  let closestDistance = Infinity
  stageRefs.value.forEach((el, i) => {
    const rect = el.getBoundingClientRect()
    const distance = Math.abs(rect.top + rect.height / 2 - viewportCenter)
    if (distance < closestDistance) {
      closestDistance = distance
      closest = i
    }
  })
  return closest
}

onMounted(() => {
  activeStage.value = closestStageToCenter()

  observer = new IntersectionObserver(
    (entries) => {
      for (const entry of entries) {
        if (entry.isIntersecting) {
          activeStage.value = stageRefs.value.indexOf(entry.target as HTMLElement)
        }
      }
    },
    { rootMargin: '-45% 0px -45% 0px', threshold: 0 },
  )
  stageRefs.value.forEach((el) => observer?.observe(el))
})

onUnmounted(() => observer?.disconnect())

const seoText = {
  es: {
    title: '¿Cómo funciona nuestro cuidado quiropráctico? | ColumnaQuiro',
    description:
      'Conoce las etapas de tu plan de cuidado quiropráctico personalizado: primera visita, informe, ajustes, revisión y mantenimiento.',
  },
  en: {
    title: 'How does our chiropractic care work? | ColumnaQuiro',
    description:
      'Learn the stages of your personalized chiropractic care plan: first visit, report, adjustments, review, and maintenance.',
  },
}
useSeo({
  title: computed(() => seoText[locale.value].title),
  description: computed(() => seoText[locale.value].description),
})

const content = {
  es: {
    title: '¿Cómo funciona nuestro cuidado quiropráctico?',
    planTitle: 'Así será tu plan de cuidado quiropráctico personalizado',
    planIntro: 'Te explicamos cómo funciona cada etapa del cuidado y en cuantas sesiones se divide.',
    heroButton: 'Reserva tu visita',
    bookingIntro: 'Para reservar tu visita tienes 3 opciones: escribirnos a través de',
    bookingPhoneIntro: ', por teléfono al',
    bookingOnlineIntro: ', u online en este',
    bookingLink: 'link',
    stages: [
      {
        title: 'Reserva tu primera visita',
        isBooking: true,
      },
      {
        title: 'Primera visita',
        text: 'En la primera visita tomaremos tu historial de salud, para conocer mejor tus necesidades y poder hacer un plan de cuidado personalizado. Además realizaremos unas pruebas de postura para que veas el progreso durante el plan de cuidado. Por último, realizarás la primera sesión del ajuste quiropráctico con Léa, nuestra quiropráctica.',
      },
      {
        title: 'Informe quiropráctico',
        text: 'Empezaremos entregando los resultados de la primera sesión. Aquí podrás preguntar todas las dudas a nuestro equipo quiropráctico. Después pasaremos a realizar un ajuste quiropráctico y te informaremos del plan quiropráctico personalizado para ti.',
      },
      {
        title: 'Plan de cuidado',
        text: 'Empieza el plan que te hayamos explicado en la sesión anterior. Constará de ciertas sesiones de ajustes quiroprácticos realizadas entre una o dos veces por semana.',
      },
      {
        title: 'Revisión',
        text: 'Se realiza una vez terminadas todas las sesiones del plan de cuidado. Volveremos a realizar las pruebas que hicimos en la primera visita para contrastar la mejora durante el cuidado quiropráctico. Por último realizaremos un ajuste quiropráctico.',
      },
      {
        title: 'Mantenimiento',
        text: 'Opcional. Si tu dolor tiende a volver, una revisión cada pocas semanas puede ayudar a que aparezca menos. Tú decides si la quieres.',
      },
    ],
    pathTitle: 'Las fases del plan',
    pathIntro:
      'En tu segunda visita te explicamos el plan, que suele tener tres fases. Revisamos tu progreso en cada una y, si no mejoras como esperábamos, cambiamos el plan o te derivamos a otro profesional.',
    phases: [
      {
        title: '1. Recuperación',
        text: 'El objetivo es aliviar el dolor. Las sesiones son más seguidas, una o dos por semana, y muchas personas notan mejoría en pocas sesiones.',
      },
      {
        title: '2. Corrección',
        text: 'Cuando el dolor ha bajado, espaciamos las sesiones durante unas semanas y añadimos ejercicios para recuperar movilidad y fuerza, que es lo que más ayuda a que el dolor no vuelva.',
      },
      {
        title: '3. Mantenimiento',
        text: 'Opcional. Si tu dolor ha sido recurrente, revisiones cada pocas semanas pueden ayudar a reducir los días con dolor. Si no, te damos el alta con tus ejercicios.',
      },
    ],
    faqTitle: '¿Alguna pregunta?',
    faqs: [
      {
        q: '¿Por qué necesito el mantenimiento?',
        a: 'Como explicamos en el camino al bienestar, el mantenimiento es el último paso del cuidado quiropráctico. Por desgracia, aunque hayas terminado el cuidado quiropráctico con todos los ajustes recomendados, todos acumulamos estrés en nuestra vida diaria. Esto hace que necesites hacer ajustes puntuales normalmente cada 3 semanas o un mes para no recaer y seguir mejorando tu salud.',
      },
      {
        q: '¿Cuánto dura el plan de cuidado?',
        a: 'El plan de cuidado depende de cada persona y las dolencias u objetivos que tenga. No es lo mismo una persona que busque mejorar su salud y no tiene ninguna dolencia, a una persona que tiene escoliosis o un problema grave y busca un cuidado. Nuestros quiroprácticos te ayudarán a solucionar cualquier duda sobre el cuidado en la segunda cita donde te explicarán todo en detalle.',
      },
      {
        q: '¿Por qué es necesario el historial de salud?',
        a: 'La información de tu historial de salud es importante para brindarte una mejor atención. También nos ayuda a identificar posibles problemas que puedan afectar el cuidado quiropráctico que te ofrecemos.',
      },
      {
        q: '¿Puedo cancelar la visita?',
        a: 'Sí. Puedes cambiar o cancelar tu cita sin coste hasta 3 horas antes, por WhatsApp o por teléfono. Si avisas con menos de 3 horas o no te presentas, se cobrará el importe de la visita. A menudo hay lista de espera, y avisar a tiempo nos permite dar ese hueco a otra persona.',
      },
      {
        q: '¿Necesito cita previa para acudir al centro?',
        a: 'Sí, nuestro centro funciona con cita previa, ya sea para la primera visita o una sesión de ajuste normal. Esto nos ayuda a planificar cada paciente y poder darte una mejor atención.',
      },
      {
        q: '¿Tenéis horario para quien trabaja?',
        a: 'Sí. De lunes a jueves atendemos por la tarde hasta las 20 h, y martes, miércoles y jueves también por la mañana. Los ajustes de seguimiento duran entre 15 y 20 minutos, así que caben antes o después de la jornada.',
      },
      {
        q: '¿Lo cubre mi seguro médico?',
        a: 'La sanidad pública no cubre la quiropráctica y la mayoría de seguros privados tampoco, aunque algunas pólizas de reembolso devuelven parte. Te damos factura para que la presentes. No necesitas derivación médica para venir.',
      },
      {
        q: '¿Dónde aparco y cómo llego?',
        a: 'Estamos en Carrer dels Vivons, 29, bajo izquierda (Russafa). En coche, lo más cómodo es el parking del Mercado de Russafa; en la calle hay zona azul y naranja. En metro, Xàtiva y Colón quedan a 8-10 minutos andando.',
      },
    ],
  },
  en: {
    title: 'How does our chiropractic care work?',
    planTitle: 'This will be your personalized chiropractic care plan',
    planIntro: 'We explain how each stage of care works and how many sessions it is divided into.',
    heroButton: 'Book your visit',
    bookingIntro: 'To book your visit you have 3 options: write to us on',
    bookingPhoneIntro: ', by phone at',
    bookingOnlineIntro: ', or online at this',
    bookingLink: 'link',
    stages: [
      {
        title: 'Book your first visit',
        isBooking: true,
      },
      {
        title: 'First visit',
        text: 'On the first visit we will take your health history, to better understand your needs and put together a personalized care plan. We will also run some posture tests so you can see your progress during the care plan. Finally, you will have your first chiropractic adjustment session with Léa, our chiropractor.',
      },
      {
        title: 'Chiropractic report',
        text: "We'll start by delivering the results of the first session. Here you can ask our chiropractic team any questions you have. Then we will perform a chiropractic adjustment and walk you through your personalized chiropractic plan.",
      },
      {
        title: 'Care plan',
        text: 'This starts the plan we explained to you in the previous session. It will consist of a number of chiropractic adjustment sessions, performed once or twice a week.',
      },
      {
        title: 'Review',
        text: 'This happens once all sessions of the care plan are complete. We will re-run the tests from your first visit to measure the improvement from chiropractic care, and finish with a chiropractic adjustment.',
      },
      {
        title: 'Maintenance',
        text: 'Optional. If your pain tends to come back, a check-up every few weeks can help it come back less. It is your choice.',
      },
    ],
    pathTitle: 'The phases of your plan',
    pathIntro:
      'On your second visit we explain the plan, which usually has three phases. We review your progress at each one and, if you are not improving as expected, we change the plan or refer you to another professional.',
    phases: [
      {
        title: '1. Recovery',
        text: 'The goal is to ease the pain. Sessions are closer together, once or twice a week, and many people notice an improvement within a few sessions.',
      },
      {
        title: '2. Correction',
        text: 'Once the pain has eased, we space sessions out over a few weeks and add exercises to rebuild mobility and strength, which is what helps most to keep the pain from coming back.',
      },
      {
        title: '3. Maintenance',
        text: 'Optional. If your pain has been recurrent, check-ups every few weeks can help reduce the days with pain. If not, we discharge you with your exercises.',
      },
    ],
    faqTitle: 'Any questions?',
    faqs: [
      {
        q: 'Why do I need maintenance?',
        a: "As we explained on the path to wellness, maintenance is the last step of chiropractic care. Unfortunately, even after finishing chiropractic care with all the recommended adjustments, we all accumulate stress in our daily lives. That's why you'll need occasional adjustments, usually every 3 weeks or a month, to avoid relapse and keep improving your health.",
      },
      {
        q: 'How long does the care plan last?',
        a: "The care plan depends on each person and the ailments or goals they have. Someone looking to improve their health with no particular condition is different from someone with scoliosis or a serious problem seeking care. Our chiropractors will answer any questions about your care at your second appointment, where everything is explained in detail.",
      },
      {
        q: 'Why is a health history necessary?',
        a: 'Your health history helps us provide better care. It also helps us identify potential issues that could affect the chiropractic care we offer you.',
      },
      {
        q: 'Can I cancel my visit?',
        a: "Yes. You can change or cancel your appointment free of charge up to 3 hours before, by WhatsApp or phone. With less than 3 hours' notice, or if you don't show up, the visit will be charged. We often have a waiting list, and letting us know in time means we can give that slot to someone else.",
      },
      {
        q: 'Do I need an appointment to visit the center?',
        a: 'Yes, our center works by appointment, whether for the first visit or a regular adjustment session. This helps us plan for each patient and give you better care.',
      },
      {
        q: 'Do you have hours for people who work?',
        a: 'Yes. Monday to Thursday we see patients in the afternoon until 20:00, and Tuesday to Thursday in the morning too. Follow-up adjustments take 15 to 20 minutes, so they fit before or after work.',
      },
      {
        q: 'Does my health insurance cover it?',
        a: "Spain's public health system doesn't cover chiropractic and most private insurers don't either, although some reimbursement policies pay part of it back. We give you an invoice to submit. You don't need a doctor's referral.",
      },
      {
        q: 'Where can I park and how do I get there?',
        a: "We're at Carrer dels Vivons 29, ground floor left (Russafa). By car, the Russafa Market car park is the easiest; on-street parking is blue and orange zone. By metro, Xàtiva and Colón are an 8-10 minute walk.",
      },
    ],
  },
}

const c = computed(() => content[locale.value])
</script>

<template>
  <PageHero
    :eyebrow="c.title"
    :title="c.planTitle"
    :body="c.planIntro"
    :button-label="c.heroButton"
    :button-to="locale === 'es' ? '/reserva-cita' : '/en/book-appointment'"
    image="/assets/images/comofunciona-header.webp"
    image-alt="how chiropractic care works"
  />

  <section class="mx-auto max-w-3xl px-6 py-24">
    <div>
      <div
        v-for="(stage, i) in c.stages"
        :key="stage.title"
        :ref="(el) => setStageRef(el as Element | null, i)"
        class="flex gap-6 rounded-3xl p-6 transition-all duration-300 md:min-h-[50vh] md:items-center"
        :class="activeStage === i ? 'bg-white shadow-[0_1px_2px_0_rgba(0,0,0,0.05)]' : 'opacity-50'"
      >
        <div class="flex shrink-0 flex-col items-center">
          <span
            class="flex h-12 w-12 shrink-0 items-center justify-center rounded-full text-lg font-semibold transition-colors duration-300"
            :class="activeStage === i ? 'bg-gold text-gold-dark' : 'bg-taupe text-body/50'"
          >
            {{ String(i + 1).padStart(2, '0') }}
          </span>
          <span v-if="i < c.stages.length - 1" class="mt-2 w-px flex-1 bg-taupe" />
        </div>
        <div>
          <h3 class="text-lg font-semibold text-forest">{{ stage.title }}</h3>
          <p v-if="stage.isBooking" class="mt-2 text-body/80">
            {{ c.bookingIntro }}
            <a
              :href="whatsappUrl"
              target="_blank"
              rel="noopener"
              class="font-semibold text-gold-dark underline"
              >WhatsApp</a
            >{{ c.bookingPhoneIntro }}
            <a :href="clinic.phoneHref" class="font-semibold text-gold-dark underline">{{
              clinic.phone
            }}</a
            >{{ c.bookingOnlineIntro }}
            <a
              :href="locale === 'es' ? '/reserva-cita' : '/en/book-appointment'"
              class="font-semibold text-gold-dark underline"
              >{{ c.bookingLink }}</a
            >.
          </p>
          <p v-else class="mt-2 text-body/80">{{ stage.text }}</p>
        </div>
      </div>
    </div>
  </section>

  <section class="px-6 py-24">
    <div class="mx-auto max-w-4xl text-center">
      <h2 class="text-3xl font-semibold text-forest">{{ c.pathTitle }}</h2>
      <p class="mx-auto mt-4 max-w-2xl text-body/80" v-html="c.pathIntro" />
      <img
        src="/assets/images/camino-al-bienestar.webp"
        alt="the path to wellness"
        class="mx-auto mt-10 max-w-2xl"
      />
    </div>
    <div class="mx-auto mt-12 grid max-w-5xl gap-6 sm:grid-cols-3">
      <div v-for="phase in c.phases" :key="phase.title" class="rounded-3xl bg-white p-6 shadow-[0_1px_2px_0_rgba(0,0,0,0.05)]">
        <h3 class="text-lg font-medium text-forest">{{ phase.title }}</h3>
        <p class="mt-2 text-sm text-body/70">{{ phase.text }}</p>
      </div>
    </div>
  </section>

  <section class="mx-auto max-w-4xl px-6 py-24">
    <div class="text-center">
      <h2 class="text-3xl font-semibold text-forest">{{ c.faqTitle }}</h2>
      <img
        src="/assets/images/comofunciona-preguntas.webp"
        alt="frequently asked questions"
        class="mx-auto mt-6 max-w-md"
      />
    </div>
    <div class="mx-auto mt-12 max-w-3xl">
      <FaqAccordion :faqs="c.faqs" />
    </div>
  </section>

  <CtaBanner />
</template>
