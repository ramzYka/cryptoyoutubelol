<template>
  <h1>CRYPTO</h1>
  <Input-item :changeAmount="changeAmount" :convert="convert"/>
  <p v-if="error != ''">{{ error }}</p>
  <p v-if="result != 0">{{ result }}</p>
  <div class="selectors">

    <Selector-Item :setCrypto="setCriptoFirst" />
    <Selector-Item :setCrypto="setCriptoSecond" />

  </div>
  
</template>

<script>

import InputItem from './components/InputItem.vue';
import SelectorItem from './components/SelectorItem.vue';
import CryptoConvert from 'crypto-convert';

const convert = new CryptoConvert();
export default {
  components: {InputItem,SelectorItem},

  data() {
    return {
      amount: 0,
      cryptoFirst: '',
      cryptoSecond: '',
      error: '',
      result: 0,
    }
  },
  methods: {
    changeAmount(val) {
      this.amount = val
    },

    setCriptoFirst(val) {
      this.cryptoFirst = val
    },

    setCriptoSecond(val) {
      this.cryptoSecond = val
    },

    async convert() {
      if(this.amount <= 0) {
        this.error = 'Введите число больше 0'
        return
      } else if(this.cryptoFirst == '' || this.cryptoSecond == '') {
        this.error = 'Выберите пожалуйста валюту'
        return
      } else if(this.cryptoFirst == this.cryptoSecond) {
        this.error = 'Вы выбрали одинаковые валюты!'
        return
      }

      this.error = ''
      await convert.ready();
      this.result = convert[this.cryptoFirst][this.cryptoSecond](this.amount);
    }
  }
}
</script>

<style>

  .selectors {
    display: flex;
    justify-content: center;
    width: 700px;
    margin: 0 auto;
    gap: 80px;
  }

</style>
