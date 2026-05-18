# CEO Dashboard — OAuth Bridge

Statische pagina die de OAuth2-callback van Exact Online doorstuurt naar
een lokale Python-server.

## Waarom dit bestaat

Exact Online vereist een **publieke HTTPS-URL** bij app-registratie en
weigert `http://localhost`. Deze pagina is enkel een tussenstap: ze
ontvangt de OAuth-code van Exact en stuurt die door naar `localhost:8765`,
waar het CEO Dashboard-script luistert.

## Hoe het werkt

```
[Browser] ──login──> Exact Online
   │
   └── Exact redirect met ?code=ABC ──> https://dbdesignbuild.github.io/ceo-oauth/
                                             │
                                             └── JS-redirect ──> http://localhost:8765/callback?code=ABC
                                                                       │
                                                                       └── Python script vangt code op
```

## Veilig om publiek te zijn

Deze repo bevat **geen secrets**, **geen API-keys**, **geen tokens**. Enkel
statische HTML + JavaScript die een URL-parameter doorstuurt. De
eigenlijke OAuth-tokens worden nooit door deze pagina gezien — die gaan
rechtstreeks van Exact naar je lokale Python-server.

## Setup (al gedaan)

GitHub Pages staat aan voor de `main` branch, root folder.
