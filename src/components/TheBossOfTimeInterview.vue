<template>
  <div class="wrap">
    <!-- HERO SECTION -->
    <section class="hero">
      <div class="hero-grid">
        <div class="hero-copy">
          <span class="eyebrow">
            <span class="dot"></span>Bảng phỏng vấn cá nhân
          </span>
          <h1 class="title">
            The Boss of
            <span class="accent">Time Interview</span>
          </h1>
          <span class="subtitle-pill">Hiểu mình — làm chủ thời gian</span>
          <p class="hero-text">
            5 câu hỏi ngắn giúp bạn nhìn lại cách mình đang dùng 24 giờ mỗi ngày,
            thứ tự ưu tiên thật sự, và điều gì đang cản bạn hoàn thành công việc.
            Điền trực tiếp bên dưới, không cần in ra giấy.
          </p>
          <div class="cta-row">
            <button
              class="btn btn-primary"
              @click="scrollTo('form-panel')"
            >
              Bắt đầu điền &nbsp;→
            </button>
            <button
              class="btn btn-ghost"
              @click="scrollTo('quote')"
            >
              Xem trước
            </button>
          </div>
        </div>
        <div class="hero-clock">
          <div class="clock-deco" aria-hidden="true">
            <div class="hand hour"></div>
            <div class="hand min"></div>
            <div class="center-dot"></div>
          </div>
        </div>
      </div>
    </section>

    <!-- FORM SECTION -->
    <form @submit.prevent="submitForm" id="interview-form">
      <!-- ID Row -->
      <div class="panel" id="form-panel">
        <div class="id-row">
          <div class="field">
            <label for="hoten">Họ tên</label>
            <input
              v-model="formData.hoten"
              type="text"
              id="hoten"
              placeholder="Nguyễn Văn A"
              required
            />
          </div>
          <div class="field" style="max-width: 140px">
            <label for="tuoi">Tuổi</label>
            <input
              v-model.number="formData.tuoi"
              type="number"
              id="tuoi"
              min="1"
              max="120"
              placeholder="25"
            />
          </div>
        </div>
      </div>

      <!-- Questions Grid -->
      <div class="q-grid">
        <!-- Q1: Wheel / Hours Distribution -->
        <div class="panel">
          <div class="q-head">
            <span class="q-num">1</span>
            <div>
              <div class="q-title">Một ngày bạn dành thời gian như thế nào?</div>
              <div class="q-sub">Kéo thanh trượt để chia 24 tiếng trong ngày của bạn.</div>
            </div>
          </div>
          <div class="wheel-block">
            <div class="wheel" :style="wheelStyle">
              <div class="core" :class="{ balanced: isBalanced }">
                <span class="num">{{ totalHours }}</span>
                <span class="lbl">TIẾNG</span>
              </div>
            </div>
            <div class="sliders">
              <div
                v-for="cat in categories"
                :key="cat.key"
                class="slider-row"
              >
                <span class="swatch" :style="{ background: cat.color }"></span>
                <span class="name">{{ cat.name }}</span>
                <input
                  v-model.number="formData.wheel[cat.key]"
                  type="range"
                  min="0"
                  max="24"
                  step="0.5"
                  @input="updateWheel"
                />
                <span class="val">{{ formData.wheel[cat.key] }}h</span>
              </div>
            </div>
          </div>
          <div
            class="total-note"
            :class="{ ok: isBalanced, warn: !isBalanced }"
          >
            {{ balanceText }}
          </div>
        </div>

        <!-- Q2: Ranking -->
        <div class="panel">
          <div class="q-head">
            <span class="q-num">2</span>
            <div>
              <div class="q-title">Hiện tại bạn đang ưu tiên việc nào nhất?</div>
              <div class="q-sub">Nhấp theo thứ tự ưu tiên, từ quan trọng nhất trở đi.</div>
            </div>
          </div>
          <div class="rank-list">
            <div
              v-for="item in rankItems"
              :key="item.key"
              class="rank-item"
              :class="{ active: formData.rankOrder.includes(item.key) }"
              @click="toggleRank(item.key)"
            >
              <span class="rank-icon" :style="{ background: item.bg }">
                {{ item.icon }}
              </span>
              <span class="lbl">
                {{ item.name }}
                <small v-if="item.sub">{{ item.sub }}</small>
              </span>
              <span class="rank-badge">
                {{ getRankPosition(item.key) }}
              </span>
            </div>
          </div>
          <div class="rank-hint">Nhấp lại vào một mục để bỏ chọn thứ tự.</div>
        </div>

        <!-- Q3: Checklist (full span) -->
        <div class="panel full-span">
          <div class="q-head">
            <span class="q-num">3</span>
            <div>
              <div class="q-title">Hằng ngày bạn làm gì để quản lý thời gian của mình?</div>
              <div class="q-sub">Tích chọn những việc bạn đang thực sự làm.</div>
            </div>
          </div>
          <div class="check-list">
            <label
              v-for="item in checkItems"
              :key="item.key"
              class="check-item"
            >
              <input
                v-model="formData.checklist[item.key].checked"
                type="checkbox"
              />
              <span class="clbl">{{ item.label }}</span>
              <input
                v-model="formData.checklist[item.key].note"
                type="text"
                :placeholder="
                  item.freeText ? 'Ghi chú...' : 'Ghi chú thêm (tuỳ chọn)'
                "
              />
            </label>
          </div>
        </div>

        <!-- Q4: Barriers -->
        <div class="panel">
          <div class="q-head">
            <span class="q-num">4</span>
            <div>
              <div class="q-title">Điều gì ngăn cản bạn hoàn thành các công việc trong một ngày?</div>
            </div>
          </div>
          <div class="bullet-block">
            <div
              v-for="(_, index) in formData.q4"
              :key="index"
              class="bullet-row"
            >
              <span class="dot"></span>
              <input
                v-model="formData.q4[index]"
                type="text"
                :placeholder="`Ý ${index + 1}...`"
              />
            </div>
          </div>
        </div>

        <!-- Q5: Solutions -->
        <div class="panel">
          <div class="q-head">
            <span class="q-num">5</span>
            <div>
              <div class="q-title">Bạn có hướng gì để khắc phục không?</div>
            </div>
          </div>
          <div class="bullet-block">
            <div
              v-for="(_, index) in formData.q5"
              :key="index"
              class="bullet-row"
            >
              <span class="dot"></span>
              <input
                v-model="formData.q5[index]"
                type="text"
                :placeholder="`Ý ${index + 1}...`"
              />
            </div>
          </div>
        </div>
      </div>

      <!-- Submit Button -->
      <div class="submit-row">
        <button type="submit" class="btn btn-primary" :disabled="isSubmitting">
          {{ isSubmitting ? 'Đang gửi...' : 'Gửi câu trả lời' }}
        </button>
        <div v-if="submitMessage" :class="['submit-message', submitStatus]">
          {{ submitMessage }}
        </div>
      </div>
    </form>

    <!-- QUOTE SECTION -->
    <div class="quote-band" id="quote">
      <span class="mark">"</span>
      <p>Thời gian không chờ ai cả, nhưng bạn hoàn toàn có thể làm chủ cách mình sử dụng nó.</p>
    </div>

    <!-- COACHING CTA -->
    <div class="coaching">
      <div class="coaching-copy">
        <span class="coaching-eyebrow">
          <span class="dot"></span>Bước tiếp theo
        </span>
        <p class="coaching-lead">
          Kết quả bài khảo sát không phải là đích đến, mà là điểm khởi đầu.
        </p>
        <p class="coaching-body">
          Nếu bạn muốn biến những kết quả đó thành hành động cụ thể, 1–2 buổi
          coaching online sẽ giúp bạn nhìn rõ nguyên nhân, tháo gỡ những rào cản
          trong tư duy và tìm ra cách quản lý thời gian phù hợp với chính mình.
        </p>
      </div>
      <div class="coaching-cta">
        <button type="button" class="btn btn-primary" @click="scrollTo('form-panel')">
          Điền đơn đăng ký
        </button>
        <div class="note">1–2 buổi · Online · Theo lịch của bạn</div>
      </div>
    </div>

    <!-- FOOTER -->
    <footer>THE BOSS OF TIME — bảng phỏng vấn cá nhân, điền &amp; gửi kết quả.</footer>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

// Categories for Q1
const categories = ref([
  { key: 'ngu', name: 'Ngủ', color: '#31507E', default: 8 },
  { key: 'cv', name: 'Công việc/Học tập', color: '#2E6E6E', default: 8 },
  { key: 'giadinh', name: 'Gia đình', color: '#C1743A', default: 3 },
  { key: 'canhan', name: 'Cá nhân', color: '#C9A24C', default: 3 },
  { key: 'khac', name: 'Khác', color: '#7C5CA6', default: 2 },
])

// Rank items for Q2
const rankItems = ref([
  { key: 'cv', icon: '💼', bg: '#F1E2CE', name: 'Công việc / Học tập' },
  { key: 'gd', icon: '❤️', bg: '#F4DCD2', name: 'Gia đình' },
  { key: 'bt', icon: '🧘', bg: '#E6EEE9', name: 'Bản thân', sub: 'Sức khoẻ, phát triển' },
  { key: 'mqh', icon: '👥', bg: '#E4E8F1', name: 'Mối quan hệ', sub: 'Bạn bè, xã hội' },
  { key: 'mt', icon: '🎯', bg: '#F1E8D2', name: 'Mục tiêu dài hạn / Ước mơ' },
  { key: 'gt', icon: '🎮', bg: '#E9E2F0', name: 'Giải trí / Thư giãn' },
  { key: 'khac', icon: '✏️', bg: '#EDEDED', name: 'Khác' },
])

// Check items for Q3
const checkItems = ref([
  { key: 'plan', label: 'Lập kế hoạch (ngày / tuần)' },
  { key: 'todo', label: 'To-do list / danh sách việc cần làm' },
  { key: 'priority', label: 'Ưu tiên công việc quan trọng' },
  { key: 'focus', label: 'Hạn chế xao nhãng' },
  { key: 'review', label: 'Đánh giá / review mỗi ngày' },
  { key: 'other', label: 'Khác', freeText: true },
])

// Form data
const formData = ref({
  hoten: '',
  tuoi: null,
  wheel: {
    ngu: 8,
    cv: 8,
    giadinh: 3,
    canhan: 3,
    khac: 2,
  },
  rankOrder: [],
  checklist: {
    plan: { checked: false, note: '' },
    todo: { checked: false, note: '' },
    priority: { checked: false, note: '' },
    focus: { checked: false, note: '' },
    review: { checked: false, note: '' },
    other: { checked: false, note: '' },
  },
  q4: ['', '', ''],
  q5: ['', '', ''],
})

const isSubmitting = ref(false)
const submitMessage = ref('')
const submitStatus = ref('')

// Computed properties
const totalHours = computed(() => {
  const sum = Object.values(formData.value.wheel).reduce((a, b) => a + b, 0)
  return sum % 1 === 0 ? sum : sum.toFixed(1)
})

const isBalanced = computed(() => {
  const sum = Object.values(formData.value.wheel).reduce((a, b) => a + b, 0)
  return Math.abs(sum - 24) < 0.01
})

const balanceText = computed(() => {
  const sum = Object.values(formData.value.wheel).reduce((a, b) => a + b, 0)
  if (isBalanced.value) {
    return `Tổng: ${sum} / 24 giờ — cân bằng!`
  }
  return `Tổng: ${sum.toFixed(1)} / 24 giờ — điều chỉnh để đủ 24 giờ.`
})

const wheelStyle = computed(() => {
  const vals = categories.value.map(c => formData.value.wheel[c.key])
  const total = vals.reduce((a, b) => a + b, 0)

  if (total === 0) {
    return { background: '#DCD2B8' }
  }

  let acc = 0
  const stops = []
  vals.forEach((v, i) => {
    const start = (acc / total) * 360
    acc += v
    const end = (acc / total) * 360
    stops.push(`${categories.value[i].color} ${start}deg ${end}deg`)
  })

  return { background: `conic-gradient(${stops.join(',')})` }
})

// Methods
const updateWheel = () => {
  // Triggers computed properties
}

const toggleRank = (key) => {
  const idx = formData.value.rankOrder.indexOf(key)
  if (idx > -1) {
    formData.value.rankOrder.splice(idx, 1)
  } else {
    formData.value.rankOrder.push(key)
  }
}

const getRankPosition = (key) => {
  const idx = formData.value.rankOrder.indexOf(key)
  return idx > -1 ? idx + 1 : '–'
}

const scrollTo = (id) => {
  const el = document.getElementById(id)
  if (el) {
    el.scrollIntoView({ behavior: 'smooth' })
  }
}

const submitForm = async () => {
  if (!formData.value.hoten.trim()) {
    submitMessage.value = '⚠️ Vui lòng nhập tên của bạn'
    submitStatus.value = 'error'
    return
  }

  isSubmitting.value = true
  submitMessage.value = ''
  submitStatus.value = ''

  try {
    // Prepare data for Formspree
    const formBody = new FormData()
    
    formBody.append('Họ tên', formData.value.hoten)
    if (formData.value.tuoi) {
      formBody.append('Tuổi', formData.value.tuoi)
    }
    
    // Q1: Wheel
    formBody.append('Q1: Phân bổ 24 giờ', 
      categories.value
        .map(c => `${c.name}: ${formData.value.wheel[c.key]} giờ`)
        .join(' | ')
    )
    
    // Q2: Ranking
    const rankLines = formData.value.rankOrder.length
      ? formData.value.rankOrder
          .map((k, i) => `${i + 1}. ${rankItems.value.find(r => r.key === k).name}`)
          .join(' | ')
      : 'Chưa xếp thứ tự'
    formBody.append('Q2: Thứ tự ưu tiên', rankLines)
    
    // Q3: Checklist
    const checkLines = checkItems.value
      .filter(it => formData.value.checklist[it.key].checked)
      .map(it => {
        const note = formData.value.checklist[it.key].note.trim()
        return `${it.label}${note ? ` — ${note}` : ''}`
      })
      .join(' | ') || 'Chưa chọn mục nào'
    formBody.append('Q3: Cách quản lý thời gian', checkLines)
    
    // Q4: Barriers
    const q4 = formData.value.q4.filter(v => v.trim()).join(' | ') || 'Chưa nhập'
    formBody.append('Q4: Điều ngăn cản', q4)
    
    // Q5: Solutions
    const q5 = formData.value.q5.filter(v => v.trim()).join(' | ') || 'Chưa nhập'
    formBody.append('Q5: Hướng khắc phục', q5)

    // Send to Formspree
    const response = await fetch('https://formspree.io/f/xykrrwyy', {
      method: 'POST',
      body: formBody,
    })

    if (response.ok) {
      submitMessage.value = '✅ Cảm ơn! Câu trả lời của bạn đã được gửi thành công.'
      submitStatus.value = 'success'
      
      // Reset form after success
      setTimeout(() => {
        formData.value = {
          hoten: '',
          tuoi: null,
          wheel: {
            ngu: 8,
            cv: 8,
            giadinh: 3,
            canhan: 3,
            khac: 2,
          },
          rankOrder: [],
          checklist: {
            plan: { checked: false, note: '' },
            todo: { checked: false, note: '' },
            priority: { checked: false, note: '' },
            focus: { checked: false, note: '' },
            review: { checked: false, note: '' },
            other: { checked: false, note: '' },
          },
          q4: ['', '', ''],
          q5: ['', '', ''],
        }
        submitMessage.value = ''
        scrollTo('form-panel')
      }, 3000)
    } else {
      submitMessage.value = '❌ Có lỗi khi gửi form. Vui lòng thử lại.'
      submitStatus.value = 'error'
    }
  } catch (error) {
    console.error('Error:', error)
    submitMessage.value = '❌ Lỗi kết nối. Vui lòng kiểm tra internet và thử lại.'
    submitStatus.value = 'error'
  } finally {
    isSubmitting.value = false
  }
}
</script>

<style scoped>
:root {
  --cream: #f6efe2;
  --paper: #fffcf5;
  --teal-900: #0f3535;
  --teal-800: #154242;
  --teal-700: #1d5252;
  --teal-500: #2e6e6e;
  --gold: #c9a24c;
  --gold-soft: #e7d3a0;
  --terracotta: #c1743a;
  --navy: #31507e;
  --purple: #7c5ca6;
  --ink: #1a2a26;
  --ink-soft: #4b5d57;
  --line: #dcd2b8;
  --radius: 22px;
}

* {
  box-sizing: border-box;
}

html,
body {
  margin: 0;
  padding: 0;
}

body {
  background: var(--cream);
  color: var(--ink);
  font-family: 'Inter', sans-serif;
  line-height: 1.5;
  -webkit-font-smoothing: antialiased;
}

::selection {
  background: var(--gold-soft);
}

.wrap {
  max-width: 980px;
  margin: 0 auto;
  padding: 0 20px;
}

/* HERO */
.hero {
  position: relative;
  padding: 64px 0 40px;
  overflow: hidden;
}

.hero::before {
  content: '';
  position: absolute;
  inset: 0;
  background: radial-gradient(circle at 85% 15%, rgba(201, 162, 76, 0.18), transparent 45%),
    radial-gradient(circle at 10% 90%, rgba(29, 82, 82, 0.1), transparent 40%);
  pointer-events: none;
}

.eyebrow {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  font-size: 12.5px;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  color: var(--teal-700);
  font-weight: 600;
  background: var(--paper);
  border: 1px solid var(--line);
  padding: 6px 14px;
  border-radius: 999px;
  margin-bottom: 22px;
}

.eyebrow .dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: var(--terracotta);
}

.hero-grid {
  display: flex;
  align-items: center;
  gap: 40px;
  position: relative;
}

.hero-copy {
  flex: 1.15;
  min-width: 0;
}

.hero-clock {
  flex: 1;
  display: flex;
  justify-content: center;
}

h1.title {
  font-family: 'Be Vietnam Pro', sans-serif;
  font-weight: 900;
  font-size: clamp(40px, 6vw, 64px);
  line-height: 0.98;
  margin: 6px 0 2px;
  color: var(--teal-900);
  letter-spacing: -0.01em;
}

h1.title .accent {
  display: block;
  font-family: 'Be Vietnam Pro', sans-serif;
  font-style: italic;
  font-weight: 600;
  font-size: 1.05em;
  color: var(--terracotta);
  line-height: 1;
  margin-top: 6px;
}

.subtitle-pill {
  display: inline-block;
  background: var(--teal-800);
  color: var(--gold-soft);
  font-weight: 600;
  font-size: 14px;
  letter-spacing: 0.04em;
  padding: 9px 18px;
  border-radius: 999px;
  margin: 18px 0 20px;
}

.hero-text {
  max-width: 480px;
  color: var(--ink-soft);
  font-size: 15.5px;
  margin-bottom: 26px;
}

.cta-row {
  display: flex;
  gap: 14px;
  align-items: center;
  flex-wrap: wrap;
}

.btn {
  appearance: none;
  border: none;
  cursor: pointer;
  font-family: 'Inter', sans-serif;
  font-weight: 600;
  font-size: 14.5px;
  padding: 14px 26px;
  border-radius: 14px;
  transition: transform 0.15s ease, box-shadow 0.15s ease, background 0.15s ease;
}

.btn-primary {
  background: var(--teal-900);
  color: var(--cream);
  box-shadow: 0 8px 20px -8px rgba(15, 53, 53, 0.55);
}

.btn-primary:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 12px 24px -8px rgba(15, 53, 53, 0.6);
}

.btn-primary:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.btn-ghost {
  background: transparent;
  color: var(--teal-800);
  border: 1.5px solid var(--line);
}

.btn-ghost:hover {
  border-color: var(--teal-700);
}

/* Clock */
.clock-deco {
  width: 220px;
  height: 220px;
  border-radius: 50%;
  background: var(--paper);
  border: 6px solid var(--gold);
  position: relative;
  box-shadow: 0 20px 40px -18px rgba(15, 53, 53, 0.35);
  flex-shrink: 0;
}

.clock-deco .center-dot {
  position: absolute;
  top: 50%;
  left: 50%;
  width: 10px;
  height: 10px;
  margin: -5px;
  border-radius: 50%;
  background: var(--terracotta);
}

.clock-deco .hand {
  position: absolute;
  left: 50%;
  top: 50%;
  transform-origin: 0 0;
  background: var(--teal-900);
  border-radius: 4px;
}

.clock-deco .hand.hour {
  width: 60px;
  height: 5px;
  margin-top: -2.5px;
  animation: tickH 43200s linear infinite;
}

.clock-deco .hand.min {
  width: 82px;
  height: 3.5px;
  margin-top: -1.75px;
  background: var(--terracotta);
  animation: tickM 3600s linear infinite;
}

@keyframes tickH {
  to { transform: rotate(360deg); }
}

@keyframes tickM {
  to { transform: rotate(360deg); }
}

/* PANELS */
.panel {
  background: var(--paper);
  border: 1px solid var(--line);
  border-radius: var(--radius);
  padding: 28px 26px;
  margin-bottom: 22px;
}

.id-row {
  display: flex;
  gap: 18px;
  flex-wrap: wrap;
}

.field {
  flex: 1;
  min-width: 200px;
}

.field label {
  display: block;
  font-size: 12.5px;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--teal-700);
  margin-bottom: 8px;
}

.field input[type='text'],
.field input[type='number'] {
  width: 100%;
  border: none;
  border-bottom: 2px solid var(--line);
  background: transparent;
  font-family: 'Inter', sans-serif;
  font-size: 16px;
  color: var(--ink);
  padding: 6px 2px 10px;
  outline: none;
  transition: border-color 0.15s ease;
}

.field input:focus {
  border-color: var(--terracotta);
}

form {
  display: block;
}

.q-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 22px;
  margin-top: 22px;
}

@media (max-width: 820px) {
  .q-grid {
    grid-template-columns: 1fr;
  }
}

.q-num {
  width: 30px;
  height: 30px;
  border-radius: 50%;
  background: var(--teal-900);
  color: var(--gold-soft);
  display: inline-flex;
  align-items: center;
  justify-content: center;
  font-weight: 700;
  font-size: 14px;
  flex-shrink: 0;
}

.q-head {
  display: flex;
  align-items: flex-start;
  gap: 12px;
  margin-bottom: 14px;
}

.q-title {
  font-family: 'Be Vietnam Pro', sans-serif;
  font-weight: 700;
  font-size: 18px;
  color: var(--teal-900);
  line-height: 1.3;
}

.q-sub {
  font-size: 13px;
  color: var(--ink-soft);
  margin-top: 3px;
}

/* Q1 wheel */
.wheel-block {
  display: flex;
  gap: 22px;
  align-items: center;
  flex-wrap: wrap;
}

.wheel {
  width: 172px;
  height: 172px;
  border-radius: 50%;
  flex-shrink: 0;
  position: relative;
  box-shadow: inset 0 0 0 3px var(--paper), 0 0 0 6px var(--teal-900);
}

.wheel .core {
  position: absolute;
  inset: 26px;
  border-radius: 50%;
  background: var(--paper);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
}

.core .num {
  font-family: 'Be Vietnam Pro', sans-serif;
  font-weight: 800;
  font-size: 26px;
  color: var(--teal-900);
}

.core .lbl {
  font-size: 10px;
  letter-spacing: 0.1em;
  color: var(--ink-soft);
  font-weight: 600;
}

.core.balanced .num {
  color: var(--terracotta);
}

.sliders {
  flex: 1;
  min-width: 220px;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.slider-row {
  display: flex;
  align-items: center;
  gap: 10px;
}

.swatch {
  width: 11px;
  height: 11px;
  border-radius: 50%;
  flex-shrink: 0;
}

.slider-row .name {
  font-size: 13px;
  width: 96px;
  flex-shrink: 0;
  color: var(--ink);
  font-weight: 500;
}

.slider-row input[type='range'] {
  flex: 1;
  accent-color: var(--teal-700);
}

.slider-row .val {
  width: 44px;
  text-align: right;
  font-size: 13px;
  font-weight: 700;
  color: var(--teal-800);
  font-variant-numeric: tabular-nums;
}

.total-note {
  font-size: 12.5px;
  margin-top: 4px;
  color: var(--ink-soft);
}

.total-note.ok {
  color: var(--teal-700);
  font-weight: 600;
}

.total-note.warn {
  color: var(--terracotta);
  font-weight: 600;
}

/* Q2 ranking */
.rank-list {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.rank-item {
  display: flex;
  align-items: center;
  gap: 12px;
  border: 1.5px solid var(--line);
  border-radius: 14px;
  padding: 9px 12px;
  cursor: pointer;
  user-select: none;
  background: var(--cream);
  transition: border-color 0.15s ease, background 0.15s ease;
}

.rank-item:hover {
  border-color: var(--gold);
}

.rank-item.active {
  border-color: var(--teal-700);
  background: #eff6f3;
}

.rank-icon {
  width: 32px;
  height: 32px;
  border-radius: 50%;
  flex-shrink: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 16px;
}

.rank-item .lbl {
  font-size: 13.5px;
  font-weight: 600;
  flex: 1;
}

.rank-item .lbl small {
  display: block;
  font-weight: 400;
  color: var(--ink-soft);
  font-size: 11.5px;
}

.rank-badge {
  width: 24px;
  height: 24px;
  border-radius: 50%;
  background: var(--line);
  color: var(--paper);
  font-size: 12px;
  font-weight: 700;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.rank-item.active .rank-badge {
  background: var(--terracotta);
}

.rank-hint {
  font-size: 12px;
  color: var(--ink-soft);
  margin-top: 10px;
}

/* Q3 checklist */
.check-list {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.check-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 8px 4px;
  border-bottom: 1px dashed var(--line);
}

.check-item:last-child {
  border-bottom: none;
}

.check-item input[type='checkbox'] {
  width: 19px;
  height: 19px;
  accent-color: var(--teal-700);
  flex-shrink: 0;
}

.check-item .clbl {
  font-size: 13.5px;
  font-weight: 500;
  width: 180px;
  flex-shrink: 0;
}

.check-item input[type='text'] {
  flex: 1;
  border: none;
  border-bottom: 1.5px solid var(--line);
  background: transparent;
  font-family: 'Inter', sans-serif;
  font-size: 13.5px;
  padding: 4px 2px;
  outline: none;
}

.check-item input[type='text']:focus {
  border-color: var(--terracotta);
}

/* Q4/Q5 bullets */
.bullet-block {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.bullet-row {
  display: flex;
  align-items: center;
  gap: 10px;
}

.bullet-row .dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: var(--teal-700);
  flex-shrink: 0;
}

.bullet-row input[type='text'] {
  flex: 1;
  border: none;
  border-bottom: 1.5px solid var(--line);
  background: transparent;
  font-family: 'Inter', sans-serif;
  font-size: 14px;
  padding: 6px 2px;
  outline: none;
}

.bullet-row input[type='text']:focus {
  border-color: var(--terracotta);
}

.full-span {
  grid-column: 1 / -1;
}

.submit-row {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
  margin: 8px 0 0;
}

.submit-message {
  padding: 12px 18px;
  border-radius: 10px;
  font-size: 14px;
  font-weight: 500;
  animation: slideIn 0.3s ease;
}

.submit-message.success {
  background: #E6EEE9;
  color: #1d5252;
  border: 1px solid #2e6e6e;
}

.submit-message.error {
  background: #F4DCD2;
  color: #c1743a;
  border: 1px solid #c1743a;
}

@keyframes slideIn {
  from {
    opacity: 0;
    transform: translateY(-10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Quote */
.quote-band {
  background: var(--teal-900);
  color: var(--cream);
  border-radius: var(--radius);
  padding: 30px 30px;
  display: flex;
  align-items: center;
  gap: 18px;
  margin-top: 6px;
}

.quote-band .mark {
  font-family: 'Be Vietnam Pro', sans-serif;
  font-weight: 800;
  font-size: 40px;
  color: var(--gold);
  line-height: 1;
}

.quote-band p {
  font-family: 'Be Vietnam Pro', sans-serif;
  font-style: italic;
  font-size: 19px;
  font-weight: 600;
  margin: 0;
  color: var(--gold-soft);
  line-height: 1.5;
}

/* Coaching CTA */
.coaching {
  background: linear-gradient(135deg, var(--teal-800), var(--teal-900));
  border-radius: var(--radius);
  padding: 36px 34px;
  margin-top: 22px;
  display: flex;
  align-items: center;
  gap: 30px;
  flex-wrap: wrap;
  position: relative;
  overflow: hidden;
}

.coaching::after {
  content: '';
  position: absolute;
  right: -40px;
  top: -40px;
  width: 180px;
  height: 180px;
  border-radius: 50%;
  border: 1.5px solid rgba(201, 162, 76, 0.35);
}

.coaching-copy {
  flex: 1.3;
  min-width: 260px;
  position: relative;
  z-index: 1;
}

.coaching-eyebrow {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  font-size: 12px;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  color: var(--gold);
  font-weight: 700;
  margin-bottom: 12px;
}

.coaching-eyebrow .dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: var(--gold);
}

.coaching-lead {
  font-family: 'Be Vietnam Pro', sans-serif;
  font-style: italic;
  font-weight: 600;
  font-size: 19px;
  color: var(--gold-soft);
  line-height: 1.5;
  margin: 0 0 14px;
}

.coaching-body {
  font-size: 14.5px;
  color: var(--cream);
  opacity: 0.92;
  line-height: 1.7;
  max-width: 520px;
}

.coaching-cta {
  flex: 0 0 auto;
  position: relative;
  z-index: 1;
  text-align: center;
}

.coaching-cta .btn-primary {
  background: var(--gold);
  color: var(--teal-900);
  box-shadow: 0 8px 20px -8px rgba(201, 162, 76, 0.55);
}

.coaching-cta .note {
  margin-top: 10px;
  font-size: 12px;
  color: var(--gold-soft);
  opacity: 0.85;
}

footer {
  text-align: center;
  padding: 34px 0 50px;
  color: var(--ink-soft);
  font-size: 12.5px;
}

@media (max-width: 640px) {
  .hero-grid {
    flex-direction: column;
  }

  .panel {
    padding: 22px 18px;
  }

  .q-head {
    align-items: center;
  }
}
</style>