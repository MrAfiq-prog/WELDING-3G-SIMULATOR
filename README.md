# Welding Simulator 3D — SMAW 3G

Simulator kimpalan arka elektrod bersalut (SMAW / MMA) kedudukan **3G** dalam pelayar. Satu fail HTML sahaja, tiada pemasangan, tiada pergantungan luar.

![Kedudukan](https://img.shields.io/badge/posisi-3G-blue) ![Proses](https://img.shields.io/badge/proses-SMAW%20E6013-orange) ![Lesen](https://img.shields.io/badge/lesen-MIT-green)

## Cara guna

Buka `index.html` dalam mana-mana pelayar moden (Chrome, Edge, Safari, Firefox). Tiada `npm install`, tiada pelayan diperlukan.

### GitHub Pages

1. Push repo ini ke GitHub.
2. **Settings → Pages → Source: Deploy from a branch → `main` / root**.
3. Simulator akan hidup di `https://<username>.github.io/<nama-repo>/`.

Fail `.nojekyll` sudah disertakan supaya GitHub Pages tidak memproses fail secara Jekyll.

## Kemahiran yang dilatih

| # | Parameter | Julat sasaran (Sederhana) |
|---|-----------|---------------------------|
| 1 | Kelajuan gerak | 2.5 – 4.2 mm/s |
| 2 | Panjang arka | 2.0 – 4.0 mm |
| 3 | Sudut rod (gerak) | 5° – 20° |
| 3B | Sudut kerja | 80° – 100° |
| 4 | Laluan HAZ | dalam lorong ±2.5 mm |

## Kawalan

**Desktop (tetikus)**

- Gerak tetikus — pandu hujung elektrod
- Tahan klik kiri — cucuh / kekalkan arka
- Skrol — laras panjang arka
- Klik kanan atau tahan `Shift` — laras sudut rod
- `R` set semula · `Z` tukar zum · `M` bunyi on/off

**Mudah alih (skrin sentuh)**

- Satu jari atas kanvas — pandu elektrod
- Butang **CUCUH ARKA** — tekan & tahan untuk arka
- Slider kanan — panjang arka
- Pad kiri — sudut rod (gerak + kerja)

## Ciri

- Zum automatik ke *weld pool* / arka bila mula
- Bead terbentuk secara dinamik (lebar & tinggi ikut kelajuan dan panjang arka), riak bead, logam membara menyejuk
- Zon terjejas haba (HAZ) memerah, percikan, spatter melekat, asap
- Kilauan arka + kesan topeng auto-gelap, bunyi arka WebAudio
- Pengesanan kecacatan: lack of fusion, porositi, stubbing, undercut, burn-through, slag inclusion
- Laporan pemeriksaan visual (VT) hujung larian: markah, gred A–G, peratus dalam julat setiap parameter, senarai kecacatan, nasihat
- Tahap **Mudah / Sederhana / Pakar** (Pakar tanpa garis panduan HAZ)
- Mod demo auto
- Sokongan skrin 4K (DPR sehingga 2.5×), responsif desktop + telefon
- Semua teks antara muka dalam Bahasa Malaysia

## Nota teknikal

Enjin 3D ditulis sendiri di atas Canvas 2D: unjuran perspektif, susunan poligon *painter's algorithm*, pencahayaan Lambert dengan sumber cahaya titik dari arka. Pendekatan ini dipilih supaya keseluruhan projek kekal **satu fail luar talian** tanpa pergantungan CDN. Kalau anda mahu versi WebGL/three.js, gantikan lapisan `render()` — logik permainan dan pemarkahan terasing daripada lapisan lukisan.

## Struktur

```
.
├── index.html      # keseluruhan simulator (HTML + CSS + JS)
├── .nojekyll       # untuk GitHub Pages
├── .gitignore
├── LICENSE
└── README.md
```

## Lesen

MIT — lihat [LICENSE](LICENSE).

Cara push:

unzip welding-simulator-3g.zip

cd welding-simulator-3g-repo

git init

git add .

git commit -m "Welding Simulator 3D — SMAW 3G"

git branch -M main

git remote add origin https://github.com/<username>/welding-simulator-3g.git

git push -u origin main

​
Nak jadikan ia laman hidup: dalam repo → Settings → Pages → Source: Deploy from a branch → main / / (root). Sebab fail utama dinamakan index.html, simulator terus boleh dimain di https://<username>.github.io/welding-simulator-3g/ dalam beberapa minit.
