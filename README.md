# Maxapps

Plancia nera con le icone delle app di Max. Tocchi l'icona:
- **Android**: si apre l'app se è installata, altrimenti parte il download dell'APK (se manca, si apre il web).
- **iPhone**: si apre la versione web.

## Aggiungere una app
1. Metti l'icona (quadrata, 192 px) in `icone/`.
2. In `apps.json` aggiungi una riga nell'elenco `apps`:
   `{ "nome": "...", "gruppo": "Lavoro", "icona": "icone/xxx.webp", "pkg": "it.xxx.app", "apk": "link all'APK", "web": "link web" }`
   - `pkg`: id dell'app Android (in `config.xml`, `widget id`). Vuoto se non ha APK.
   - `apk` / `web`: lasciali vuoti `""` se non esistono.
3. Per un gruppo nuovo, aggiungilo anche in `gruppi`.
Il codice (`index.html`) non si tocca.
