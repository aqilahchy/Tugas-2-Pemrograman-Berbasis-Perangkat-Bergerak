<template>
  <ion-page>
    <ion-header>
      <ion-toolbar class="custom-toolbar">
        <ion-title>Cuaca Jakarta</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content class="custom-content">
      <div id="container">
        <div v-if="groupedWeather">
          <div v-for="(group, date) in groupedWeather" :key="date" class="day-group">
            <div class="day-header">📅 {{ date }}</div>
            <table class="user-table">
              <thead>
                <tr><th>Jam</th><th>Suhu (°C)</th></tr>
              </thead>
              <tbody>
                <tr v-for="(item, index) in group" :key="index">
                  <td>{{ item.hour }}</td>
                  <td>{{ item.temperature_2m }} °C</td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
        <p v-else class="hint-text">Memuat data...</p>
      </div>
    </ion-content>
  </ion-page>
</template>

<script lang="ts">
import { IonContent, IonHeader, IonPage, IonTitle, IonToolbar } from '@ionic/vue';
import { defineComponent } from 'vue';
import EndPointAccess from '@/services/EndPointAccess';

export default defineComponent({
  name: 'Home',
  data() {
    return { groupedWeather: null as any };
  },
  mounted() {
    const api = new EndPointAccess(
      'https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m'
    );
    api.getRes().then((response: any) => {
      const times = response.data.hourly.time;
      const temps = response.data.hourly.temperature_2m;
      const grouped: any = {};
      times.forEach((time: string, i: number) => {
        const d = new Date(time);
        const dateKey = d.toLocaleDateString('id-ID', { weekday: 'long', day: 'numeric', month: 'long', year: 'numeric' });
        const hour = d.toLocaleTimeString('id-ID', { hour: '2-digit', minute: '2-digit' });
        if (!grouped[dateKey]) grouped[dateKey] = [];
        grouped[dateKey].push({ hour, temperature_2m: temps[i] });
      });
      this.groupedWeather = grouped;
    });
  },
  components: { IonContent, IonHeader, IonPage, IonTitle, IonToolbar }
});
</script>

<style scoped>
.custom-toolbar { --background: #c9b8e8; --color: #3b2a5a; }
.custom-content { --background: #f3eeff; }
#container { padding: 16px; }
.day-group { margin-bottom: 20px; }
.day-header { background: #c9b8e8; color: #3b2a5a; font-weight: 700; font-size: 14px; padding: 10px 16px; border-radius: 10px 10px 0 0; }
.user-table { width: 100%; border-collapse: collapse; background: #fff; border-radius: 0 0 10px 10px; overflow: hidden; box-shadow: 0 2px 8px rgba(180,150,220,0.15); }
.user-table th { background: #e0d4f7; color: #3b2a5a; padding: 10px 14px; font-size: 12px; text-align: left; }
.user-table td { padding: 10px 14px; font-size: 13px; color: #4a3f6b; border-bottom: 1px solid #f0e8ff; }
.user-table tr:last-child td { border-bottom: none; }
.hint-text { color: #a990cc; font-size: 14px; text-align: center; margin-top: 40px; }
</style>
