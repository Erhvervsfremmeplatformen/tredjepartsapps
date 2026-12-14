<template>
  <div>
    <div id="app" class="app-body" tabindex="-1">
      <div class="flexgrow container pt-8 pb-8">
        <Applikation
          v-if="loaded"
          :variant="variant"
          :token="token"
          :bruger="bruger"
          :is-virksomhedsguiden="false"
          :tekstnoegle-bundt-id="TEKSTNOEGLE_BUNDT_ID"
          :tekstnoegle-cvr-numre="[TEKSTNOEGLE_CVR_NUMMER_1, TEKSTNOEGLE_CVR_NUMMER_2]"
          :allow-passiv-token="false"
          :hash-before-login="hashBeforeLogin"
          :applikation-id="applikationId"
          :ydelses-id="ydelsesId"
          @piwik-page-view="onPiwikPageView"
          @piwik-download-event="onPiwikDownloadEvent"
          @piwik-c-t-a-click-event="onPiwikCTAClickEvent"
          @piwik-start-event="handlePiwikStartEvent"
          @piwik-slut-event="handlePiwikSlutEvent"
          @request-token="onRequestToken"
          @request-logout="onRequestLogout"
        />
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
// INFO: Bemærk ændringer til denne fil, vil ikke blive inkluderet i den endelige applikation
import * as DKFDS from 'dkfds';
import { Ref, computed, onMounted, provide, ref } from 'vue';
import Applikation from './components/Applikation.vue';
import { Role } from './enums/role.enum';
import { DEMO_ACCESS_TOKEN } from './utils/jwt-util';
import { LOG_PREFIX } from './utils/log-util';
import { TEKSTNOEGLE_BUNDT_ID, TEKSTNOEGLE_CVR_NUMMER_1, TEKSTNOEGLE_CVR_NUMMER_2 } from './utils/tekstnoegle-util';

// Key som VG sætter i sessionStorage når login flow initieres, og når leverandør-applikationen vises igen efter successfuldt login
const VG_BEFORE_LOGIN_HASH = 'vg_before_login_hash';

const hashBeforeLogin = ref('');
const loaded = ref(false);
const token = ref('');
const variant = ref({
  navn: 'blå',
  aktiv: true,
  parametre: [
    {
      parameternavn: 'farve',
      parametervaerdi: 'skyBlue'
    }
  ]
});

// Det er nøvendigt at provide $t, som bliver brugt i VgDesign komponenter til opslag af tekstnøgler. Denne vil normalt blive provided af Virksomhedsguiden
provide('$t', (key: string, params: string[] = []) => {
  const tekstnoeglerMap: Ref<{ [key: string]: string }> = ref({
    'content.applikation.cardliste.results.text': `Viser ${params[0]} af ${params[1]} resultater`,
    'content.application.emnelandningside.button.visflere': 'Vis flere',
    'erhvervsfremme.content.application.pagination.forwards.button': 'Næste',
    'erhvervsfremme.content.application.pagination.backwards.button': 'Forrige',
    'erhvervsfremme.content.application.pagination.goto': 'Gå til side:'
  });
  return tekstnoeglerMap.value[key] ?? key;
});

provide('siteIkoner', {});

// ID på ydelsen, som viser leverandør-applikationen. VG sørger for denne værdi
const ydelsesId = ref('968f4e4f-b782-52ab-9e12-955de4d2b92a');
// ID på leverandør-applikation. VG sørger for denne værdi
const applikationId = ref('6aede1a8-d2fd-51b0-8f4a-29cf6b5f530f');

const bruger = computed(() =>
  !token.value
    ? null
    : {
        navn: 'Jens Hansen',
        organisation: 'Demo Nation',
        virksomhedsnavn: 'Business Demo',
        cvr: TEKSTNOEGLE_CVR_NUMMER_1,
        entityId: 'eid-CVR:12345678-RID:e4f13c3b-3c5a-459d-90a9-847ab9596157',
        roller: [Role.ERF_LEVERANDOER]
      }
);

onMounted(() => {
  DKFDS.init();
  /**
   * Flag der sørger for initialisering af DKFDS sker inden de resterende Vue komponenter loades.
   * Dette gøres for at undgå dobbelt initialisering af DKFDS komponenter fx. når Accordions loades
   */
  loaded.value = true;

  // Simulér bruger er kommet tilbage efter login, og derfor skal vise rumlerille modal
  const hash = sessionStorage.getItem(VG_BEFORE_LOGIN_HASH);
  if (hash) {
    token.value = DEMO_ACCESS_TOKEN;
    hashBeforeLogin.value = hash;
    sessionStorage.removeItem(VG_BEFORE_LOGIN_HASH);
  }
});

// Dummy metoder til at teste dataopsamling events. Disse events vil blive håndteret af Virksomhedsguiden.
const onPiwikPageView = () => {
  // eslint-disable-next-line no-console
  console.log(`${LOG_PREFIX}EVENT page view`);
};

function onPiwikDownloadEvent() {
  // eslint-disable-next-line no-console
  console.log(`${LOG_PREFIX}EVENT: download`, arguments);
}

function onPiwikCTAClickEvent() {
  // eslint-disable-next-line no-console
  console.log(`${LOG_PREFIX}EVENT: CTA`, arguments);
}

function handlePiwikStartEvent() {
  // eslint-disable-next-line no-console
  console.log(`${LOG_PREFIX}EVENT: Start`, arguments);
}

function handlePiwikSlutEvent() {
  // eslint-disable-next-line no-console
  console.log(`${LOG_PREFIX}EVENT: Slut`, arguments);
}

const onRequestToken = () => {
  // eslint-disable-next-line no-console
  console.log(`${LOG_PREFIX}Request token er blevet kaldt`);
  // Simulér login flow hvis bruger ikke er logget ind når der anmodes efter token
  if (!token.value) {
    const { location } = window;
    sessionStorage.setItem(VG_BEFORE_LOGIN_HASH, location.hash);
    location.reload();
  }
};

// Simulerer at brugeren logger helt ud af Virksomhedsguiden.
const onRequestLogout = () => {
  // eslint-disable-next-line no-console
  console.log(`${LOG_PREFIX}Request logout er blevet kaldt`);
  // Simulér login flow hvis bruger ikke er logget ind når der anmodes efter token
  if (token.value) {
    token.value = '';
  }
};
</script>

<style scoped lang="scss">
@use 'styles/_app.scss';
</style>
