<script setup>
import { ref, onMounted } from 'vue';

const price = ref(0)
const qty = ref(0)
const amount = ref(0)
const counter = ref(0)
const lSData = ref('пусто')
const events = ref([])

const changeHistory = ref([])

const debounceTimers = {
  price: null,
  qty: null,
  amount: null
}
const handleInput = (field) => {
  if (debounceTimers[field]) {
    clearTimeout(debounceTimers[field])
    debounceTimers[field] = null 
  }
  debounceTimers[field] = setTimeout(() => {
    changeHistory.value.unshift(field)
    if (changeHistory.value.length > 3) {
      changeHistory.value = changeHistory.value.slice(0, 3)
    }
    calculate(field)
    addEvent(`Изменено поле: ${field}`)
  }, 300)
}

const calculate = (changed) => {
  if (changed === 'price' && qty.value || changed === 'qty' && price.value) {
    amount.value = price.value * qty.value
  } else if (changed === 'amount') {
    const earliestChanged = changeHistory.value[2]
    console.log(earliestChanged)
    if (earliestChanged === 'price' && price.value) {
      price.value = +(amount.value / price.value).toFixed(2)
    } else if (earliestChanged === 'qty' && qty.value) {
      qty.value = +(amount.value / qty.value).toFixed(2)
    } else {
      if (price.value) {
        qty.value = +(amount.value / price.value).toFixed(2)
      } else if (qty.value) {
        price.value = +(amount.value / qty.value).toFixed(2)
      }
    }
  }
}

const addEvent = (text) => {
  events.value.unshift({
    id: Date.now(),
    text,
    time: new Date().toLocaleTimeString()
  })
}
const loadFromLS = () => {
  const data = localStorage.getItem('FormData')
  if (data) {
    const parseData = JSON.parse(data)
    lSData.value = data
    counter.value = parseData.counter
  } else {
    lSData.value = 'пусто'
  }
}
onMounted(() => {
  loadFromLS()
})
const handleSubmit = async () => {
  const newCounter = counter.value + 1
  const data = {
    price: price.value,
    qty: qty.value,
    amount: amount.value,
    counter: newCounter
  }
  addEvent('Отправка данных...')
  setTimeout(() => {
    const success = amount.value % 2 === 0
    if (success) {
      localStorage.setItem('FormData', JSON.stringify(data))
      addEvent(`Успешно! Ответ: {success: true}, localStorage: ${localStorage.getItem('FormData')}`)
    }
    else {
      addEvent(`Ошибка! Ответ: {success: false}, localStorage: ${localStorage.getItem('FormData')}`)
    }
    loadFromLS()
  }, 1000)
}
</script>

<template>
  <div class="container">
    <div class="input-group">
      <div class="input-field">
        <label>Цена</label>
        <input v-model.number="price" type="number" @input="handleInput('price')" />
      </div>
      <div class="input-field">
        <label>Кол-во</label>
        <input v-model.number="qty" type="number" @input="handleInput('qty')" />
      </div>
      <div class="input-field">
        <label>Сумма</label>
        <input v-model.number="amount" type="number" @input="handleInput('amount')" />
      </div>
      <button @click="handleSubmit" class="submit-btn">Отправить</button>
    </div>

    <div class="labels-group">
      <div class="label-item">
        <strong>Цена:</strong> {{ price }}
      </div>
      <div class="label-item">
        <strong>Кол-во:</strong> {{ qty }}
      </div>
      <div class="label-item">
        <strong>Сумма:</strong> {{ amount }}
      </div>
      <div class="label-item">
        <strong>LocalStorage:</strong> {{ lSData }}
      </div>
    </div>

    <div class="events-section">
      <h3>События:</h3>
      <div class="events-list">
        <div v-for="event in events" :key="event.id">
          [{{ event.time }}] {{ event.text }}
        </div>
      </div>
    </div>
  </div>
</template>
