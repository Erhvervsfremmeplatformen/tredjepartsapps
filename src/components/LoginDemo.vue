<template>
  <div>
    <h2 class="mt-5">Login Demo:</h2>
    <div class="my-5">
      <span><strong>Bruger:</strong></span>
      <span class="ml-2">
        <div v-if="bruger" class="mt-5">
          <pre>{{ bruger }}</pre>
        </div>
        <p v-else class="mt-5">Brugeren er ikke logget ind</p>
      </span>
    </div>
    <div class="my-5">
      <span><strong>Hash før login:</strong></span>
      <span class="ml-2">{{ hashBeforeLogin }}</span>
    </div>
    <div class="my-5">
      <span><strong>token:</strong></span>
      <span v-if="token" class="ml-2 my-5">
        {{ token }}
      </span>
      <span v-else class="ml-2">Leverandør-applikationen har endnu ikke anmodet om token </span>
    </div>
    <div v-if="!token" class="my-5">
      <p>
        Hvis brugeren ikke er logget ind i platformen, er det muligt at benytte <strong>VgLoginButton.vue</strong> som følger det officielle
        MitID-design.
      </p>
      <p>NPM komponent: <strong>node_modules/@erst-vg/vg-design-wrapper/src/components/VgLoginButton.vue</strong></p>
      <VgLoginButton @click="$emit('requestToken')" />
    </div>
    <div v-else>
      <div class="alert alert-warning">
        <div class="alert-body">
          <p class="alert-heading">Logout</p>
          <p class="alert-text">
            Hvis brugeren er logget ind, er det muligt for applikationen at anmode om, at få logget brugeren ud. Dette medvirker dog, at brugeren
            logges ud på hele Virksomhedsguidens platformen, samt andre systemer som brugeren kunne være logget ind i. Af denne grund må denne
            funktionalitet ikke benyttes, med mindre man har fået forretningsmæssig tilladelse af Erhvervsstyrelsen.
          </p>
        </div>
      </div>
      <button type="button" class="button button-primary" @click="$emit('requestLogout')">Log ud af Virksomhedsguiden</button>
    </div>
  </div>
</template>

<script setup lang="ts">
import { VgLoginButton } from '@erst-vg/vg-design-wrapper';
import { PropType } from 'vue';
import { Bruger } from '../models/bruger.model';

defineEmits(['requestToken', 'requestLogout']);

defineProps({
  token: {
    type: String,
    default: ''
  },
  bruger: {
    type: Object as PropType<Bruger | null>,
    default: null
  },
  hashBeforeLogin: {
    type: String,
    default: ''
  }
});
</script>
