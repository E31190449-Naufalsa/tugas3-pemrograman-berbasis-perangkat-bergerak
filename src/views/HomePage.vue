<!-- Buat View -->
<template>
  <ion-page>
    <ion-content class="ion-padding white-bg">
      <div class="container">
        <button class="refresh-btn" @click="getCryptos">Refresh</button>

        <div class="crypto-table">
          <div v-for="coin in cryptos" :key="coin.id" class="crypto-row">
            <div class="rank">
              <small>Rank</small>
              <strong>{{ coin.rank }}</strong>
            </div>
            <div class="info">
              <small>{{ coin.name }}</small>
              <strong>{{ coin.symbol }}</strong>
            </div>
            <div class="price">
              <small>USD</small>
              <strong>
                {{ Number(coin.price_usd).toFixed(2) }}
              </strong>
            </div>
          </div>
        </div>
      </div>
      <ion-loading :is-open="loading" message="Loading..." />
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { ref, onMounted } from "vue";
import { IonPage, IonContent, IonLoading } from "@ionic/vue";

// Buat Tipe Data

interface Crypto {
  id: string;
  rank: number;
  name: string;
  symbol: string;
  price_usd: string;
}

// Setup ref untuk data api
const cryptos = ref<Crypto[]>([]);

// Setup ref untuk data loading
// default false
const loading = ref<boolean>(false);

// Fetching Data
const getCryptos = async () => {
  try {
    // loading aktif
    loading.value = true;
    // proses fetching data
    const response = await fetch("https://api.coinlore.net/api/tickers/");
    const result = await response.json();

    // mendapatkan data fetching dan simpan ke ref cryptos
    cryptos.value = result.data;
  } catch (error) {
    // tampilkan log jika error
    console.log(error);
  } finally {
    // matikan loading
    loading.value = false;
  }
};

// mount function
onMounted(() => {
  getCryptos();
});
</script>

<style scoped>
.white-bg {
  --background: #ffffff;
}

.container {
  max-width: 350px;
  margin: 40px auto;
}

.refresh-btn {
  display: block;
  margin: 0 auto 15px;
  background: #0d6efd;
  color: white;
  border: none;
  padding: 14px 24px;
  border-radius: 4px;
  cursor: pointer;
  font-size: 16px;
}

.crypto-table {
  border: 1px solid #d4c089;
  background: #f7e8b4;
}

.crypto-row {
  display: flex;
  justify-content: space-between;
  border-bottom: 1px solid #d4c089;
  padding: 8px;
}

.crypto-row:last-child {
  border-bottom: none;
}

.rank {
  width: 50px;
}

.info {
  flex: 1;
}

.price {
  width: 90px;
}

small {
  display: block;
  font-size: 11px;
  color: #555;
  margin-bottom: 5px;
}

strong {
  font-size: 20px;
  font-weight: bold;
  color: #000;
}
</style>
