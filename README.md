# Castello delle Lanterne · Lantern Castle

![Castello delle Lanterne](images/icon.png)

[![HACS Custom](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://hacs.xyz)
![Versione](https://img.shields.io/badge/versione-1.1.0-orange)
![Home3D](https://img.shields.io/badge/richiede%20%2F%20requires-Home3D%201.3.0-8a6d3b)
![License](https://img.shields.io/badge/license-MIT-green)

**🇮🇹 [Italiano](#-italiano) · 🇬🇧 [English](#-english)**

![Castello delle Lanterne](images/castello.png)

## 🇮🇹 Italiano

Un **tema per la card [Home3D](https://github.com/alfazulu77/Home3D)**: la casa che hai già disegnato diventa un castello, sempre in 3D. Da solo non mostra nulla: serve **Home3D 1.3.0 o successiva**.

- 🏰 **Castello**: muri di pietra con i merli, torri, lanterne, alberi scuri.
- 🛋️ **Mobili medievali**: letti con le tende, troni, panche, tavoli con candele, bauli, calderone e tinozza.
- 🔥 **Camini** al posto delle stufe: ardono quando la stufa è accesa.
- 🐎 **Carrozze con i cavalli** al posto delle auto.
- ✨ **Passaggi**: scie di luce che girano per le stanze con tre nomi inventati, ognuna in una stanza diversa.
- 🏷️ **Nomi delle stanze** da castello: Gran Salone, Sala dei Paioli, Torre dei Sogni…

Luci e dispositivi si comandano come prima. La tua casa non viene modificata: torni all'aspetto normale quando vuoi.

### Installazione con HACS

1. Installa o aggiorna **Home3D** alla 1.3.0.
2. **HACS** (o **Impostazioni → Marketplace**) → **⋮** → **Repository personalizzati**.
3. Incolla `https://github.com/alfazulu77/Home3D-Castello`, categoria **Dashboard / Plancia**, **Aggiungi**.
4. Cerca **Castello delle Lanterne**, premi **Scarica** e ricarica la pagina.

### Installazione manuale

1. Copia `home3d-castello.js` in `/config/www/`.
2. **Impostazioni → Plance → ⋮ → Risorse → Aggiungi risorsa**: `/local/home3d-castello.js?v=1.1.0`, tipo **Modulo JavaScript**.
3. Ricarica la pagina. Quando aggiorni il file cambia il numero dopo `?v=`.

### Come si usa

1. Apri la casa in Home3D da **amministratore** e tocca il **cubo** a destra.
2. Sotto **Tema** scegli **Castello delle Lanterne**. Vale per tutti i dispositivi.
3. Per tornare indietro scegli **Originale**.

In alternativa, nella configurazione della card:

```yaml
type: custom:home3d-card
style: castello
```

### Problemi comuni

- **Non vedo la sezione Tema**: aggiorna Home3D alla 1.3.0, controlla che la risorsa del tema ci sia e ricarica (nell'app chiudi e riapri). La vedono solo gli amministratori.
- **Le scie non si muovono**: sul dispositivo è attiva l'opzione che riduce le animazioni.

---

## 🇬🇧 English

A **theme for the [Home3D](https://github.com/alfazulu77/Home3D) card**: the house you have already drawn becomes a castle, still in 3D. It shows nothing on its own: you need **Home3D 1.3.0 or later**.

- 🏰 **Castle**: battlemented stone walls, towers, lanterns, dark trees.
- 🛋️ **Medieval furniture**: curtained beds, thrones, benches, tables with candles, chests, a cauldron and a wooden tub.
- 🔥 **Fireplaces** instead of stoves: they burn when the stove is on.
- 🐎 **Horse-drawn coaches** instead of cars.
- ✨ **Passages**: trails of light wander the rooms with three made-up names, each in a different room.
- 🏷️ **Castle names** for the rooms.

Lights and devices work as before. Your house is not changed: go back to the normal look whenever you like.

### Install with HACS

1. Install or update **Home3D** to 1.3.0.
2. **HACS** (or **Settings → Marketplace**) → **⋮** → **Custom repositories**.
3. Paste `https://github.com/alfazulu77/Home3D-Castello`, category **Dashboard**, **Add**.
4. Search **Castello delle Lanterne**, press **Download** and reload the page.

### Manual install

1. Copy `home3d-castello.js` to `/config/www/`.
2. **Settings → Dashboards → ⋮ → Resources → Add resource**: `/local/home3d-castello.js?v=1.1.0`, type **JavaScript module**.
3. Reload the page. After updating the file, change the number after `?v=`.

### How to use it

1. Open the house in Home3D as an **administrator** and tap the **cube** on the right.
2. Under **Theme** pick **Lantern Castle**. It applies to every device.
3. To go back, pick **Original**.

Or in the card configuration: `style: castello`.

### Troubleshooting

- **No Theme section**: update Home3D to 1.3.0, check that the theme resource is there and reload (close and reopen the app). Administrators only.
- **The trails do not move**: the device is set to reduce animations.

---

### Versioni / Changelog

- **1.1.0** – prima versione pubblica / first public release

Build: `npm install && npm run build`. Not affiliated with Home Assistant or Nabu Casa.
