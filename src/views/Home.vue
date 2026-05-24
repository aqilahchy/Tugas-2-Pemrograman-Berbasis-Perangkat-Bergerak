<template>
  <ion-page>
    <ion-header>
      <ion-toolbar class="custom-toolbar">
        <ion-title>Daftar User</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content class="custom-content">
      <div id="container">

        <ion-button @click="ambilData" class="ambil-btn">
          Ambil Data
        </ion-button>

        <table v-if="dataUsers" class="user-table">
          <thead>
            <tr>
              <th>ID</th>
              <th>Name</th>
              <th>E-mail</th>
              <th>Company</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="user in dataUsers" :key="user.id">
              <td>{{ user.id }}</td>
              <td>{{ user.name }}</td>
              <td>{{ user.email }}</td>
              <td>{{ user.company.name }}</td>
            </tr>
          </tbody>
        </table>

        <p v-else class="hint-text">Tekan tombol untuk memuat data</p>

      </div>
    </ion-content>
  </ion-page>
</template>

<script lang="ts">
import {
  IonContent, IonHeader, IonPage,
  IonTitle, IonToolbar, IonButton
} from '@ionic/vue';
import { defineComponent } from 'vue';
import EndPointAccess from '@/services/EndPointAccess';

let resData: any;

export default defineComponent({
  name: 'Home',
  data() {
    return {
      dataUsers: null
    };
  },
  methods: {
    ambilData() {
      resData = new EndPointAccess('https://jsonplaceholder.typicode.com/users');
      resData.getRes()
        .then((response: any) => (this.dataUsers = response.data));
    }
  },
  components: {
    IonContent, IonHeader, IonPage,
    IonTitle, IonToolbar, IonButton
  }
});
</script>

<style scoped>
.custom-toolbar {
  --background: #c9b8e8;
  --color: #3b2a5a;
}

.custom-content {
  --background: #f3eeff;
}

#container {
  padding: 24px 16px;
  text-align: center;
}

.ambil-btn {
  --background: #b39ddb;
  --background-hover: #9c7cc9;
  --color: #ffffff;
  --border-radius: 20px;
  margin-bottom: 24px;
  font-weight: 600;
}

.user-table {
  width: 100%;
  border-collapse: collapse;
  margin: 0 auto;
  background: #ffffff;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 2px 12px rgba(180, 150, 220, 0.2);
}

.user-table th {
  background: #d8c9f5;
  color: #3b2a5a;
  padding: 10px 14px;
  font-size: 13px;
  text-transform: uppercase;
  letter-spacing: 0.06em;
}

.user-table td {
  padding: 10px 14px;
  font-size: 13px;
  color: #4a3f6b;
  border-bottom: 1px solid #ede6ff;
  text-align: left;
}

.user-table tr:last-child td {
  border-bottom: none;
}

.user-table tr:hover td {
  background: #f5eeff;
}

.hint-text {
  color: #a990cc;
  font-size: 14px;
  margin-top: 32px;
}
</style>
