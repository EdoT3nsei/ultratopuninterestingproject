<script setup>
import { ref } from 'vue'
import SecretPage from './components/SecretPage.vue'
import StepOne from './components/StepOne.vue'
import StepTwo from './components/StepTwo.vue'
import StepThree from './components/StepThree.vue'
import decembre01 from './components/calender/decembre01.vue'
import decembre02 from './components/calender/decembre02.vue'
import decembre03 from './components/calender/decembre03.vue'
import decembre04 from './components/calender/decembre04.vue'
import decembre05 from './components/calender/decembre05.vue'
import decembre06 from './components/calender/decembre06.vue'
import decembre07 from './components/calender/decembre07.vue'
import decembre08 from './components/calender/decembre08.vue'
import decembre09 from './components/calender/decembre09.vue'
import decembre10 from './components/calender/decembre10.vue'
import decembre11 from './components/calender/decembre11.vue'
import decembre12 from './components/calender/decembre12.vue'
import decembre13 from './components/calender/decembre13.vue'
import decembre14 from './components/calender/decembre14.vue'
import decembre15 from './components/calender/decembre15.vue'
import decembre16 from './components/calender/decembre16.vue'
import decembre17 from './components/calender/decembre17.vue'
import decembre18 from './components/calender/decembre18.vue'
import decembre19 from './components/calender/decembre19.vue'
import decembre20 from './components/calender/decembre20.vue'
import decembre21 from './components/calender/decembre21.vue'
import decembre22 from './components/calender/decembre22.vue'
import decembre23 from './components/calender/decembre23.vue'
import decembre24 from './components/calender/decembre24.vue'

const code = ref('')
const currentPage = ref('home')
const error = ref('')

const validateCode = () => {
  // Exemple: code "1234" ouvre la page secrète
  if (code.value === '1234') {
    currentPage.value = 'secret'
    error.value = ''
  } else if (code.value === 'K4F3'){
    currentPage.value = 'step-one'
    error.value = 'Code incorrect'
  } else if (code.value === '24mai2026'){
    currentPage.value = 'step-two'
    error.value = 'Code incorrect'
  } else if (code.value === 'Astrologie'){
    currentPage.value = 'step-three'
    error.value = 'Code incorrect'
  } else if (code.value === 'Vampire Nocturnus'){
    currentPage.value = 'decembre01'
    error.value = ''
  } else if (code.value === 'Duke'){
    currentPage.value = 'decembre02'
    error.value = ''
  } else if (code.value === 'Bran'){
    currentPage.value = 'decembre03'
    error.value = ''
  } else if (code.value === 'Moine'){
    currentPage.value = 'decembre04'
    error.value = ''
  } else if (code.value === 'Chasse au trésor'){
    currentPage.value = 'decembre05'
    error.value = ''
  }  else if (code.value === '8891'){
    currentPage.value = 'decembre06'
    error.value = ''
  }
  else if (code.value === 'Aliment'){
    currentPage.value = 'decembre07'
    error.value = ''
  }
  else if (code.value === 'Un marron'){
    currentPage.value = 'decembre08'
    error.value = ''
  }
  else if (code.value === 'Marron'){
    currentPage.value = 'decembre08'
    error.value = ''
  }
  else if (code.value === '76'){
    currentPage.value = 'decembre09'
    error.value = ''
  }
  else if (code.value === 'Fiat 500'){
    currentPage.value = 'decembre10'
    error.value = ''
  }
  else if (code.value === 'Café'){
    currentPage.value = 'decembre10'
    error.value = ''
  }
  else if (code.value === 'Rage'){
    currentPage.value = 'decembre10'
    error.value = ''
  }
  else if (code.value === 'BLEU'){
    currentPage.value = 'decembre11'
    error.value = ''
  }
  else if (code.value === 'roller'){
    currentPage.value = 'decembre12'
    error.value = ''
  }
  else if (code.value === 'BDYMCLHINAAB'){
    currentPage.value = 'decembre13'
    error.value = ''
  }
  else if (code.value === 'Voracité de Hadar'){
    currentPage.value = 'decembre14'
    error.value = ''
  }
  else if (code.value === 'Faim de Hadar'){
    currentPage.value = 'decembre14'
    error.value = ''
  }
  else if (code.value === 'Faim d\'Hadar'){
    currentPage.value = 'decembre14'
    error.value = ''
  }
  else if (code.value === '10011101110011'){
    currentPage.value = 'decembre15'
    error.value = ''
  }
  else if (code.value === 'Custodes'){
    currentPage.value = 'decembre16'
    error.value = ''
  }
  else if (code.value === 'Adeptus Custodes'){
    currentPage.value = 'decembre16'
    error.value = ''
  }
  else if (code.value === 'Sésame'){
    currentPage.value = 'decembre17'
    error.value = ''
  }
  else if (code.value === '51'){
    currentPage.value = 'decembre18'
    error.value = ''
  }
  else if (code.value === '4'){
    currentPage.value = 'decembre19'
    error.value = ''
  }
  else if (code.value === 'CHAT'){
    currentPage.value = 'decembre20'
    error.value = ''
  }
  else if (code.value === 'Rotonde'){
    currentPage.value = 'decembre21'
    error.value = ''
  }
  else if (code.value === 'Birds'){
    currentPage.value = 'decembre22'
    error.value = ''
  }
  else if (code.value === 'Guiseppe Garibaldi'){
    currentPage.value = 'decembre23'
    error.value = ''
  }
  else if (code.value === 'Crucial'){
    currentPage.value = 'decembre24'
    error.value = ''
  }
  else {
    error.value = 'Code incorrect'
  }
}

const goHome = () => {
  currentPage.value = 'home'
  code.value = ''
  error.value = ''
}
</script>

<template>
  <div class="app-container">
    <!-- Page d'accueil -->
    <div v-if="currentPage === 'home'" class="home-page">
      <h1>🔒 Accès Sécurisé</h1>
      <p>Entrez votre code d'accès</p>
      
      <div class="code-input-container">
        <input 
          v-model="code"
          type="password"
          placeholder="Code d'accès"
          class="code-input"
          @keyup.enter="validateCode"
        />
        <button @click="validateCode" class="submit-btn">
          Valider
        </button>
      </div>
      
      <p v-if="error" class="error-message">{{ error }}</p>
      <p class="hint">Astuce: essayez 1234</p>
    </div>

    <!-- Page secrète -->
    <SecretPage v-else-if="currentPage === 'secret'" @go-home="goHome" />
    <StepOne v-else-if="currentPage === 'step-one'" @go-home="goHome" />
    <StepTwo v-else-if="currentPage === 'step-two'" @go-home="goHome" />
    <StepThree v-else-if="currentPage === 'step-three'" @go-home="goHome" />
    <decembre01 v-else-if="currentPage === 'decembre01'" @go-home="goHome" />
    <decembre02 v-else-if="currentPage === 'decembre02'" @go-home="goHome" />
    <decembre03 v-else-if="currentPage === 'decembre03'" @go-home="goHome" />
    <decembre04 v-else-if="currentPage === 'decembre04'" @go-home="goHome" />
    <decembre05 v-else-if="currentPage === 'decembre05'" @go-home="goHome" />
    <decembre06 v-else-if="currentPage === 'decembre06'" @go-home="goHome" />
    <decembre07 v-else-if="currentPage === 'decembre07'" @go-home="goHome" />
    <decembre08 v-else-if="currentPage === 'decembre08'" @go-home="goHome" />
    <decembre09 v-else-if="currentPage === 'decembre09'" @go-home="goHome" />
    <decembre10 v-else-if="currentPage === 'decembre10'" @go-home="goHome" />
    <decembre11 v-else-if="currentPage === 'decembre11'" @go-home="goHome" />
    <decembre12 v-else-if="currentPage === 'decembre12'" @go-home="goHome" />
    <decembre13 v-else-if="currentPage === 'decembre13'" @go-home="goHome" />
    <decembre14 v-else-if="currentPage === 'decembre14'" @go-home="goHome" />
    <decembre15 v-else-if="currentPage === 'decembre15'" @go-home="goHome" />
    <decembre16 v-else-if="currentPage === 'decembre16'" @go-home="goHome" />
    <decembre17 v-else-if="currentPage === 'decembre17'" @go-home="goHome" />
    <decembre18 v-else-if="currentPage === 'decembre18'" @go-home="goHome" />
    <decembre19 v-else-if="currentPage === 'decembre19'" @go-home="goHome" />
    <decembre20 v-else-if="currentPage === 'decembre20'" @go-home="goHome" />
    <decembre21 v-else-if="currentPage === 'decembre21'" @go-home="goHome" />
    <decembre22 v-else-if="currentPage === 'decembre22'" @go-home="goHome" />
    <decembre23 v-else-if="currentPage === 'decembre23'" @go-home="goHome" />
    <decembre24 v-else-if="currentPage === 'decembre24'" @go-home="goHome" />
  </div>
</template>

<style scoped>
.app-container {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
}

.home-page {
  text-align: center;
  padding: 2rem;
  max-width: 400px;
  width: 100%;
}

.home-page h1 {
  font-size: 2.5rem;
  margin-bottom: 1rem;
  color: #646cff;
}

.home-page p {
  color: #888;
  margin-bottom: 2rem;
}

.code-input-container {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 1rem;
}

.code-input {
  flex: 1;
  padding: 0.75rem 1rem;
  font-size: 1.1rem;
  border: 2px solid #ddd;
  border-radius: 8px;
  transition: border-color 0.3s;
}

.code-input:focus {
  outline: none;
  border-color: #646cff;
}

.submit-btn {
  padding: 0.75rem 1.5rem;
  font-size: 1.1rem;
  background-color: #646cff;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.submit-btn:hover {
  background-color: #535bf2;
}

.error-message {
  color: #ff4444;
  margin: 0.5rem 0;
  font-weight: bold;
}

.hint {
  font-size: 0.9rem;
  color: #aaa;
  font-style: italic;
}
</style>
