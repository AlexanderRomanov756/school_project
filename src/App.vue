<script setup>
import { ref, onMounted, computed } from 'vue'

const questions = ref([])
const userAnswers = ref({})
const username = ref('')
const resultData = ref(null)
const loading = ref(true)
const errorMsg = ref('')

onMounted(async () => {
  try {
    const response = await fetch('http://localhost:3100/api/questions')
    if (!response.ok) throw new Error('Ошибка сервера')
    questions.value = await response.json()
  } catch (err) {
    errorMsg.value = 'Не удалось загрузить вопросы. Проверь, запущен ли Express-сервер (порт 3100) и MongoDB!'
  } finally {
    loading.value = false
  }
})

const submitQuiz = async () => {
  if (Object.keys(userAnswers.value).length < questions.value.length) {
    alert('Пожалуйста, ответь на все 15 вопросов перед завершением!')
    return
  }

  try {
    const response = await fetch('http://localhost:3100/api/check', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        username: username.value || 'Ученик 9 класса',
        answers: userAnswers.value
      })
    })
    resultData.value = await response.json()

    setTimeout(() => {
      document.getElementById('resultBlock')?.scrollIntoView({ behavior: 'smooth' })
    }, 100)
  } catch (err) {
    alert('Ошибка при отправке ответов на сервер!')
  }
}

const resetQuiz = () => {
  userAnswers.value = {}
  resultData.value = null
  document.getElementById('quiz')?.scrollIntoView({ behavior: 'smooth' })
}

const userRank = computed(() => {
  if (!resultData.value) return { text: '', color: 'info' }
  const s = resultData.value.score
  if (s >= 13) return { text: '🏆 Кибер-эксперт! Тебя практически невозможно взломать.', color: 'success' }
  if (s >= 9) return { text: '🛡️ Продвинутый пользователь. Хорошие знания, но будь внимательнее.', color: 'warning' }
  return { text: '⚠️ Новичок в сети. Обязательно перечитай теорию выше!', color: 'error' }
})
</script>

<template>
  <v-app class="cyber-bg">
    <v-app-bar color="#0a0f1d" elevation="2" border="b">
      <v-container class="d-flex align-center justify-space-between">
        <div class="text-h6 font-weight-bold font-monospace">
          <v-icon color="green-accent-3" class="mr-2">mdi-shield-check</v-icon>
          Кибер<span class="text-green-accent-3">Щит</span>
          <v-chip size="x-small" color="green-accent-3" variant="tonal" class="ml-2">
            Vuetify + MongoDB
          </v-chip>
        </div>

        <div>
          <v-btn variant="text" href="#threats">Угрозы</v-btn>
          <v-btn variant="text" href="#protection">Защита</v-btn>
          <v-btn color="green-accent-3" variant="outlined" href="#quiz" class="ml-2">
            Пройти тест
          </v-btn>
        </div>
      </v-container>
    </v-app-bar>

    <v-main>
      <v-sheet class="hero-section py-16 text-center" color="transparent">
        <v-container>
          <h1 class="text-h3 font-weight-bold mb-4 text-white">
            Твоя безопасность в сети — в твоих руках
          </h1>
          <p class="text-subtitle-1 text-grey-lighten-1 mx-auto mb-8" style="max-width: 650px;">
            Проект по информатике: изучи главные угрозы современного интернета, научись защищать свои данные и проверь
            знания в интерактивном тесте из 15 вопросов.
          </p>
          <v-btn color="green-accent-3" size="large" href="#quiz" prepend-icon="mdi-play-circle"
            class="text-black font-weight-bold">
            Начать проверку знаний
          </v-btn>
        </v-container>
      </v-sheet>

      <v-container class="pb-16">
        <section id="threats" class="my-10">
          <h2 class="text-h4 font-weight-bold mb-6 section-title text-white">
            ⚠️ Основные виды киберугроз
          </h2>
          <v-row>
            <v-col cols="12" sm="6" md="3">
              <v-card color="#131c31" class="h-100 pa-4 cyber-card" border>
                <v-card-title class="text-green-accent-3 px-0">
                  <v-icon class="mr-2">mdi-fish</v-icon> Фишинг
                </v-card-title>
                <v-card-text class="px-0 text-grey-lighten-1">
                  Создание точных копий популярных сайтов (соцсетей, банков) для кражи логинов и паролей. Мошенники
                  присылают ссылки под видом акций или сообщений от друзей.
                </v-card-text>
              </v-card>
            </v-col>

            <v-col cols="12" sm="6" md="3">
              <v-card color="#131c31" class="h-100 pa-4 cyber-card" border>
                <v-card-title class="text-green-accent-3 px-0">
                  <v-icon class="mr-2">mdi-bug</v-icon> Вредоносное ПО
                </v-card-title>
                <v-card-text class="px-0 text-grey-lighten-1">
                  Вирусы, трояны и программы-шифровальщики. Часто маскируются под бесплатные игры, читы или взломанные
                  программы (пиратский софт).
                </v-card-text>
              </v-card>
            </v-col>

            <v-col cols="12" sm="6" md="3">
              <v-card color="#131c31" class="h-100 pa-4 cyber-card" border>
                <v-card-title class="text-green-accent-3 px-0">
                  <v-icon class="mr-2">mdi-account-alert</v-icon> Соц. инженерия
                </v-card-title>
                <v-card-text class="px-0 text-grey-lighten-1">
                  Психологические уловки. Злоумышленники представляются сотрудниками банка или техподдержки, заставляя
                  жертву паниковать и раскрывать коды из СМС.
                </v-card-text>
              </v-card>
            </v-col>

            <v-col cols="12" sm="6" md="3">
              <v-card color="#131c31" class="h-100 pa-4 cyber-card" border>
                <v-card-title class="text-green-accent-3 px-0">
                  <v-icon class="mr-2">mdi-foot-print</v-icon> Утечка данных
                </v-card-title>
                <v-card-text class="px-0 text-grey-lighten-1">
                  Публикация личной информации в открытом доступе (геолокация, фото документов, номер телефона)
                  позволяет мошенникам собрать на вас досье.
                </v-card-text>
              </v-card>
            </v-col>
          </v-row>
        </section>

        <section id="protection" class="my-12">
          <h2 class="text-h4 font-weight-bold mb-6 section-title text-white">
            🔒 Как защитить себя в интернете
          </h2>
          <v-row>
            <v-col cols="12" sm="6" md="3">
              <v-card color="#131c31" class="h-100 pa-4 cyber-card" border>
                <v-card-title class="text-green-accent-3 px-0">
                  <v-icon class="mr-2">mdi-key-variant</v-icon> Сложные пароли
                </v-card-title>
                <v-card-text class="px-0 text-grey-lighten-1">
                  Используйте уникальные пароли длиной от 12 символов для каждого сайта. Для удобства храните их в
                  специальных менеджерах паролей.
                </v-card-text>
              </v-card>
            </v-col>

            <v-col cols="12" sm="6" md="3">
              <v-card color="#131c31" class="h-100 pa-4 cyber-card" border>
                <v-card-title class="text-green-accent-3 px-0">
                  <v-icon class="mr-2">mdi-cellphone-key</v-icon> Защита 2FA
                </v-card-title>
                <v-card-text class="px-0 text-grey-lighten-1">
                  Обязательно включите двухфакторную аутентификацию с подтверждением через СМС или приложение во всех
                  важных аккаунтах.
                </v-card-text>
              </v-card>
            </v-col>

            <v-col cols="12" sm="6" md="3">
              <v-card color="#131c31" class="h-100 pa-4 cyber-card" border>
                <v-card-title class="text-green-accent-3 px-0">
                  <v-icon class="mr-2">mdi-lock-check</v-icon> Проверка ссылок
                </v-card-title>
                <v-card-text class="px-0 text-grey-lighten-1">
                  Внимательно читайте адрес сайта в строке браузера перед вводом пароля и проверяйте наличие защищённого
                  соединения <strong>HTTPS</strong>.
                </v-card-text>
              </v-card>
            </v-col>

            <v-col cols="12" sm="6" md="3">
              <v-card color="#131c31" class="h-100 pa-4 cyber-card" border>
                <v-card-title class="text-green-accent-3 px-0">
                  <v-icon class="mr-2">mdi-update</v-icon> Обновления
                </v-card-title>
                <v-card-text class="px-0 text-grey-lighten-1">
                  Регулярно обновляйте систему, браузер и антивирус — обновления закрывают уязвимости, которыми
                  пользуются хакеры.
                </v-card-text>
              </v-card>
            </v-col>
          </v-row>
        </section>

        <section id="quiz" class="my-12">
          <v-card color="#131c31" class="pa-6 pa-md-8 rounded-xl" border>
            <h2 class="text-h4 font-weight-bold mb-2 section-title">
              🧠 Тест: Проверь свою киберграмотность
            </h2>
            <p class="text-grey-lighten-1 mb-6">
              Вопросы загружаются из базы данных MongoDB (база <code>blog</code>). Ответь на все 15 вопросов и узнай
              результат.
            </p>

            <div v-if="loading" class="text-center py-8">
              <v-progress-circular indeterminate color="green-accent-3" size="48"></v-progress-circular>
              <p class="mt-4">Загрузка вопросов из MongoDB...</p>
            </div>

            <v-alert v-else-if="errorMsg" type="error" variant="tonal" class="mb-4">
              {{ errorMsg }}
            </v-alert>

            <v-form v-else @submit.prevent="submitQuiz">
              <v-text-field v-model="username" label="Введи своё имя (для сохранения результата в БД)"
                placeholder="Например: Алексей Иванов, 9А" variant="outlined" color="green-accent-3"
                prepend-inner-icon="mdi-account" class="mb-6" required></v-text-field>

              <v-card v-for="q in questions" :key="q.id" color="#0d1424" class="mb-5 pa-4 rounded-lg" border>
                <div class="text-subtitle-1 font-weight-bold mb-2 text-white">
                  {{ q.id }}. {{ q.question }}
                </div>

                <v-radio-group v-model="userAnswers[q.id]" color="green-accent-3" hide-details>
                  <v-radio v-for="(opt, idx) in q.options" :key="idx" :label="opt" :value="idx" class="mb-1"></v-radio>
                </v-radio-group>
              </v-card>

              <v-btn type="submit" color="green-accent-3" size="x-large" block class="text-black font-weight-bold mt-6"
                prepend-icon="mdi-check-decagram">
                Завершить тест и узнать результат
              </v-btn>
            </v-form>

            <div v-if="resultData" id="resultBlock" class="mt-8 pt-6 border-t">
              <v-alert :type="userRank.color" variant="tonal" border="start" class="mb-6 pa-5">
                <div class="text-h5 font-weight-bold mb-1">
                  Результат ({{ username || 'Ученик' }}): {{ resultData.score }} из {{ resultData.total }} баллов
                </div>
                <div class="text-subtitle-1">{{ userRank.text }}</div>
              </v-alert>

              <h3 class="text-h5 font-weight-bold mb-4">Подробный разбор ответов:</h3>

              <v-card v-for="item in resultData.results" :key="item.id" color="#0d1424" class="mb-4 pa-4"
                :style="{ borderLeft: item.is_correct ? '4px solid #00E676' : '4px solid #FF5252' }">
                <div class="font-weight-bold text-subtitle-1 mb-1">
                  <v-icon :color="item.is_correct ? 'green-accent-3' : 'red-accent-2'" class="mr-1">
                    {{ item.is_correct ? 'mdi-check-circle' : 'mdi-close-circle' }}
                  </v-icon>
                  {{ item.id }}. {{ item.question }}
                </div>

                <div class="text-body-2 mt-2">
                  Ваш ответ: <strong>{{ item.user_answer }}</strong>
                </div>

                <div v-if="!item.is_correct" class="text-body-2 text-green-accent-3 mt-1">
                  Правильный ответ: <strong>{{ item.correct_answer }}</strong>
                </div>

                <div class="text-caption text-grey-lighten-1 mt-2">
                  💡 {{ item.explanation }}
                </div>
              </v-card>

              <v-btn @click="resetQuiz" color="green-accent-3" variant="outlined" size="large" block class="mt-6"
                prepend-icon="mdi-refresh">
                Пройти тест заново
              </v-btn>
            </div>
          </v-card>
        </section>
      </v-container>
    </v-main>

    <v-footer color="#0a0f1d" border="t" class="text-center py-4">
      <v-container class="text-grey">
        Школьный проект по информатике • 9Б класс • Романов Александр • Vue 3 + Vuetify + Express + MongoDB
      </v-container>
    </v-footer>
  </v-app>
</template>

<style>
html {
  scroll-behavior: smooth;
}

.cyber-bg {
  background-color: #0a0f1d !important;
}

.hero-section {
  background: radial-gradient(circle at top, #162447 0%, #0a0f1d 75%);
}

.section-title {
  border-left: 4px solid #00E676;
  padding-left: 16px;
}

.cyber-card {
  transition: transform 0.25s ease, border-color 0.25s ease;
}

.cyber-card:hover {
  transform: translateY(-5px);
  border-color: #00E676 !important;
}
</style>
