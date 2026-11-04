# Topina Apps — community app store per UmbrelOS

Contiene l'app **Tech+ Study** (`topina-techplus-study`).

## Prima di usarlo

1. Pubblica l'immagine Docker dell'app (repository `techplus-study`, workflow *Build & push Docker image*)
   e rendi pubblico il package su GitHub Container Registry.
2. In `topina-techplus-study/docker-compose.yml` sostituisci `ghcr.io/CAMBIA-ME/techplus-study:1.0.0`
   con `ghcr.io/<tuo-utente-github>/techplus-study:1.0.0`.
3. (Facoltativo) compila `repo`, `website` e `support` in `topina-techplus-study/umbrel-app.yml`.

## Aggiungerlo a Umbrel

**App Store → ⋯ (in alto a destra) → Community App Stores → Add** → incolla l'URL GitHub di questo repository
(es. `https://github.com/<tuo-utente>/umbrel-app-store`). Poi installa *Tech+ Study*.

Alla prima apertura carica il PDF del corso dall'interfaccia: viene salvato in `${APP_DATA_DIR}/data` sul tuo Umbrel.
