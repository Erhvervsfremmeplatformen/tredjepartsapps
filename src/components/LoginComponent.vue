<template>
  <div>
    <h2 class="mt-5">Login:</h2>
    <p>
      Brugere kan være logget ind på Virksomhedsguiden. Hvis de er det, så kan leverandøren anmode om brugerens token, så leverandører-applikationen
      kan gemme data om brugeren i leverandørens eget system med reference til brugerens entitets ID.
    </p>
    <div>
      <h3>Forside</h3>
      <p>
        Når leverandør-applikationer anvender login featuren, skal der vises en forside med information om applikationen, hvor brugeren som minimum
        har mulighed for at logge ind igennem Virksomhedsguiden vha. en knap. Det vil sige, at der skal være en side i leverandør-applikationen som
        brugeren kan se uden at være logget ind.
      </p>
      <h3>Props</h3>
      <h4>Bruger</h4>
      <p>
        Model objekt med information om brugeren som fx. navn, entitets ID etc. Se <strong>src/models/bruger.model.ts</strong> for komplet liste af
        attributter
      </p>
      <h4>token</h4>
      <p>
        Er en <i>access token</i> fra <a href="https://en.wikipedia.org/wiki/JSON_Web_Token" target="_blank">JWT</a> som leverandør-applikationen kan
        bruge til at kalde Erhvervsstyrelsens beskyttede API'er. Den skal angives som bearer token i Authorization headeren i beskyttede API requests.
      </p>
      <pre>Authorization: Bearer &lt;token&gt;</pre>
      <h4>hashBeforeLogin</h4>
      <p>Leverandør-applikationens URL fragment før login flow. Denne prop kan bruges til at navigere til samme hash efter brugeren er logget ind.</p>
      <h3>Events</h3>
      <p>
        Hvis brugeren ikke er logget ind i Virksomhedsguiden, så kan applikationen anmode om et login. Dette gøres ved at emitte event
        <i>requestToken</i> til Virksomhedsguiden. Hvis brugeren ikke er logget ind, så vil denne event starte et login forløb i Virksomhedsguiden. Se
        eksempelbrug i <strong>LoginDemo.vue</strong>.
      </p>
      <pre>this.$emit('requestToken');</pre>
      <p>
        Hvis brugeren er logget ind, er det muligt for applikationen at anmode om, at få logget brugeren ud. Dette medvirker dog, at brugeren logges
        ud på hele Virksomhedsguidens platformen, samt andre systemer som brugeren kunne være logget ind i. Af denne grund må denne funktionalitet
        ikke benyttes, med mindre man har fået forretningsmæssig tilladelse af Erhvervsstyrelsen. Se eksempelbrug i <strong>LoginDemo.vue</strong>.
      </p>
      <pre>this.$emit('requestLogout');</pre>
    </div>
  </div>
</template>
