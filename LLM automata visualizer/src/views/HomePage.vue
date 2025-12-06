<template>
  <div class="home-container">
    <h1 class="title">Natural language → Regex → Automata Visualizer</h1>
   <br>
   <br>
    <p class="subtitle">Now with AI — describe in English!</p>
     <p class="subtitle"> Made by "Abdullah & Sarmad" under the supervision of "Dr.Sohail Iqbal"</p>
    <!-- AI Input -->
    <div class="input-group">
      <input
        v-model="naturalLanguage"
        @keyup.enter="convertWithAI"
        placeholder="e.g., any string ending with abb, a followed by b"
        class="nl-input"
      />
      <button @click="convertWithAI" :disabled="isLoading" class="btn-ai">
        {{ isLoading ? 'Thinking...' : 'Convert with AI' }}
      </button>
    </div>

    <!-- Direct Regex Input (keeps original behavior) -->
    <div class="input-group">
      <input
        v-model="regex"
        @input="updateRegex"
        placeholder="Or type regex directly..."
        class="regex-input"
      />
    </div>

    

    <!-- THE REAL VISUALIZER FROM YOUR PROJECT -->
    <div class="visualizer-wrapper">
      <AutomataBox :regex="regex" />
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import AutomataBox from '@/components/Automata/AutomataBox.vue'
import AutomataGraph from '@/components/Automata/AutomataGraph.vue'

const naturalLanguage = ref('')
const regex = ref('')
const isLoading = ref(false)

const updateRegex = () => {
  // AutomataBox listens to :regex prop → updates automatically
}

const convertWithAI = async () => {
  if (!naturalLanguage.value.trim()) return

  isLoading.value = true
  try {
    const res = await fetch('http://localhost:11434/api/generate', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        model: 'gemma:2b',
        prompt: `Convert to regex (only a,b,*,|,(,),ε allowed)

Examples:
any string ending with abb → (a|b)*abb
a followed by b → ab
a or b → (a|b)

Convert: "${naturalLanguage.value}"

Return ONLY the regex. No text. No quotes.`,
        stream: false,
        temperature: 0,
        options: { stop: ["\n", " ", "\"", "'"] }
      })
    })

    if (!res.ok) throw new Error('Ollama not running')

    const data = await res.json()
    let result = data.response.trim()
      .split('\n')[0]
      .replace(/.*[:→]\s*/i, '')
      .replace(/[^a-z|()*ε]/gi, '')
      .replace(/ε/g, '')
      .trim()

    regex.value = result || '(a|b)*'
    naturalLanguage.value = ''

  } catch (err) {
    alert('Start Ollama → ollama run gemma:2b')
  } finally {
    isLoading.value = false
  }
}
</script>

<style scoped>
.home-container { background: #fe7322ff; max-width: 1500px; margin: 0 auto; padding: 30px; text-align: center; }
.title { font-size: 4rem; color: #ffffffff; margin: 0; font-weight: 800; }
.subtitle { color: #ffffffff; font-size: 2rem; margin-bottom: 40px; }

.input-group {
  margin: 30px 0;
  display: flex;
  justify-content: center;
  gap: 15px;
  flex-wrap: wrap;
}

.nl-input, .regex-input {
  padding: 16px 20px;
  font-size: 1.5rem;
  width: 520px;
  max-width: 90vw;
  border-radius: 12px;
  border: 2px solid #afafafff;
  background: #ffffffff;
  color: #000000ff; 
}

.btn-ai {
  padding: 16px 32px;
  background: #09af2fff;
  color: white;
  border: none;
  border-radius: 12px;
  font-size: 1.2rem;
  font-weight: bold;
  cursor: pointer;
}

.btn-ai:disabled { background: #666; }


.current-regex code {
  background: #dededeff;
  padding: 10px 20px;
  border-radius: 8px;
  color: #000000ff;
}

.visualizer-wrapper {
  margin-top: 40px;
  background: #ffffffff;
  border-radius: 16px;
  padding: 30px;
  box-shadow: 0 10px 40px rgba(150, 150, 150, 0.6);
}

/* Center the two graphs vertically */
:deep(.automata-container) {
  flex-direction: column !important;
  align-items: center;
}
:deep(.graph-container) {
  width: 100% !important;
  max-width: 900px;
  margin: 30px auto;
}
</style>