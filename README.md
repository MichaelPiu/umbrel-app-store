# Topina Apps — community app store per UmbrelOS

Contiene l'app **Tech+ Study** (`topina-techplus-study`).

## Prima di usarlo

1. Nel repository `MichaelPiu/techplus-study` lancia il workflow *Build & push Docker image* (tab **Actions**) per pubblicare
   `ghcr.io/michaelpiu/techplus-study:1.2.0`, poi rendi pubblico il package (GitHub → Packages → impostazioni → visibilità).
2. Pubblica questo repository come `MichaelPiu/umbrel-app-store`.

## Aggiungerlo a Umbrel

**App Store → ⋯ (in alto a destra) → Community App Stores → Add** → incolla l'URL GitHub di questo repository
(es. `https://github.com/MichaelPiu/umbrel-app-store`). Poi installa *Tech+ Study*.

Alla prima apertura carica il PDF del corso dall'interfaccia: viene salvato in `${APP_DATA_DIR}/data` sul tuo Umbrel.
