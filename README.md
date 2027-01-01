# Home3D – Temi / Themes

![Home3D Temi](images/icon.png)

[![HACS Custom](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://hacs.xyz)
![Versione](https://img.shields.io/badge/versione-2.3.0-orange)
![Home3D](https://img.shields.io/badge/richiede%20%2F%20requires-Home3D%201.3.0-8a6d3b)
![License](https://img.shields.io/badge/license-MIT-green)

**🇮🇹 [Italiano](#-italiano) · 🇬🇧 [English](#-english)**

## 🇮🇹 Italiano

Tutti i temi per la card [Home3D](https://github.com/alfazulu77/Home3D) in un solo pacchetto. Lo installi una volta: i temi nuovi arrivano con gli aggiornamenti. Cambia solo l'aspetto, la tua casa e i comandi restano gli stessi.

| Tema | Com'è | `style` |
|---|---|---|
| 🏰 **Castello delle Lanterne** | pietra, torri, lanterne, mobili medievali, camini e carrozze | `castello` |
| 🍬 **Isola Gommosa** | cubi di gelatina pastello su un'isoletta, con i Gommini che saltellano tra le stanze | `gommosa` |
| 🔌 **Scheda Madre** | circuiti stampati, chip, condensatori e impulsi di luce che corrono tra le stanze | `scheda` |
| ⚙️ **Officina a Vapore** | steampunk: ottone, tubi, ingranaggi e un Inventore volante che ogni tanto passa a riparare qualcosa | `vapore` |
| 🧱 **Mattoncini** | casa, mobili e auto fatti di mattoncini: si costruisce da sola la prima volta che apri un piano, e due omini di mattoncini e un piccolo dinosauro girano tra le stanze | `mattoncini` |

![Castello delle Lanterne](images/castello.png)
![Isola Gommosa](images/isola-gommosa.png)
![Scheda Madre](images/scheda-madre.png)
![Officina a Vapore](images/officina-a-vapore.png)
![Mattoncini](images/mattoncini.png)

### Installazione con HACS o Marketplace

1. Installa o aggiorna **Home3D** alla 1.3.0 o successiva.
2. **⋮** → **Repository personalizzati**: incolla `https://github.com/alfazulu77/Home3D-Theme`, categoria **Dashboard / Plancia**.
3. Cerca **Home3D – Temi**, premi **Scarica** e ricarica la pagina.

Prima questo repository si chiamava **Home3D-Castello** e conteneva solo il castello. Se l'avevi installato, toglilo e aggiungi questo: il tema scelto resta valido.

### Installazione manuale

Copia `home3d-theme.js` in `/config/www/` e aggiungi la risorsa `/local/home3d-theme.js?v=2.3.0`, tipo **Modulo JavaScript**. A ogni aggiornamento cambia il numero dopo `?v=`.

### Come si usa

Apri Home3D da **amministratore**, tocca il **cubo** e scegli sotto **Tema**. Vale per tutti i dispositivi. **Originale** riporta la casa com'era. In alternativa, nella configurazione: `style: gommosa`.

I personaggi si creano, si cambiano e si nascondono da Home3D: **cubo → Personaggi**. Serve **Home3D 1.9.0** o successiva: con una versione precedente i temi funzionano, ma i Mattoncini restano senza personaggi.

Il tema Mattoncini c'è anche per la [Home3D Dashboard](https://github.com/alfazulu77/Home3D-Dashboard) (1.11.0 o successiva): **Aspetto → Temi → Mattoncini**.

---

## 🇬🇧 English

Every theme for the [Home3D](https://github.com/alfazulu77/Home3D) card in one package. Install it once: new themes come with updates. Only the look changes, your house and controls stay the same.

| Theme | What it is like | `style` |
|---|---|---|
| 🏰 **Lantern Castle** | stone, towers, lanterns, medieval furniture, fireplaces and coaches | `castello` |
| 🍬 **Gummy Island** | pastel jelly cubes on a little island, with Gummlings hopping around the rooms | `gommosa` |
| 🔌 **Motherboard** | printed circuits, chips, capacitors and light pulses running between rooms | `scheda` |
| ⚙️ **Steamworks** | steampunk: brass, pipes, gears and a flying Inventor who drops in now and then to fix something | `vapore` |
| 🧱 **Toy Bricks** | house, furniture and cars built from toy bricks: it builds itself the first time you open a floor, and two brick people and a little dinosaur wander the rooms | `mattoncini` |

### Install with HACS or Marketplace

1. Install or update **Home3D** to 1.3.0 or later.
2. **⋮** → **Custom repositories**: paste `https://github.com/alfazulu77/Home3D-Theme`, category **Dashboard**.
3. Search **Home3D – Temi**, press **Download** and reload the page.

This repository used to be called **Home3D-Castello** and held only the castle. If you had it installed, remove it and add this one: your chosen theme is kept.

### Manual install

Copy `home3d-theme.js` to `/config/www/` and add the resource `/local/home3d-theme.js?v=2.3.0`, type **JavaScript module**. Change the number after `?v=` on every update.

### How to use it

Open Home3D as an **administrator**, tap the **cube** and pick one under **Theme**. It applies to every device. **Original** brings the house back. Or in the configuration: `style: gommosa`.

Characters are created, changed and hidden from Home3D: **cube → Characters**. This needs **Home3D 1.9.0** or later: with an older version the themes still work, but Toy Bricks has no characters.

Toy Bricks is also available for the [Home3D Dashboard](https://github.com/alfazulu77/Home3D-Dashboard) (1.11.0 or later): **Look → Themes → Toy Bricks**.

---

### Versioni / Changelog

- **2.3.0** – Mattoncini: omini di mattoncini che evitano muri e mobili; anche i Gommini e le scie del Castello non attraversano più le cose; si nascondono con **Mostra i personaggi** (Home3D 1.9.0) / Toy Bricks: brick people that avoid walls and furniture; Gummies and Castle trails no longer go through things either; hide them with **Show the characters** (Home3D 1.9.0)
- **2.2.0** – nuovo tema Mattoncini / new Toy Bricks theme
- **2.1.0** – nuovi temi Scheda Madre e Officina a Vapore / new Motherboard and Steamworks themes
- **2.0.0** – diventa un pacchetto di temi; nuovo tema Isola Gommosa / now a theme pack; new Gummy Island theme
- **1.1.0** – Castello delle Lanterne / Lantern Castle

Build: `npm install && npm run build`. Not affiliated with Home Assistant or Nabu Casa.
