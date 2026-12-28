# Traseu de limbi

Aplicație React de învățat franceză, germană, spaniolă, italiană și engleză, pentru vorbitori de română.

## Varianta simplă

`npm run fisier` construiește `Traseu-de-limbi.html`: toată aplicația într-un singur fișier.
Se deschide cu dublu-clic, merge fără internet și păstrează progresul în browser.

## Pornire pentru dezvoltare

Ai nevoie de Node.js 22.13 sau mai nou.

```bash
npm install
npm run dev               # http://localhost:5173
```

Aplicația nu folosește inteligență artificială și nu are nevoie de chei sau servicii plătite.
Tot conținutul e în `src/content.js`, iar vocea e cea a browserului.

## Punere online

```bash
npm run build
npm start                 # servește aplicația și API-ul pe portul 3001
```

- Copiază `.env.example` ca `.env`, pune `COOKIE_SECURE=1` și folosește HTTPS. În spatele unui proxy, pune și `TRUST_PROXY=1`.
- Camera cere HTTPS (sau `localhost`). Pe o adresă simplă `http://`, browserul o blochează.
- Pe telefon, din meniul browserului alege „Adaugă pe ecranul principal”: se instalează ca aplicație.
- Fără server: poți urca folderul `dist/` pe orice găzduire statică. Progresul rămâne atunci în browser.
- Baza de date SQLite e în `data/`. Alege o găzduire cu disc persistent și fă copii de rezervă.
- Înainte de a primi alți utilizatori: resetarea parolei prin e-mail, confirmarea adresei,
  ștergerea contului și o politică de confidențialitate nu sunt incluse.

## Unde e fiecare lucru

| Loc | Ce conține |
| --- | --- |
| `src/content.js` | limbi, orașe, cuvinte, teste, lecții, texte, dialoguri |
| `src/lib/engine.js` | repetiția spațiată, planul zilei, kilometrii, nivelurile |
| `src/lib/platform.js` | salvarea pe server sau în browser |
| `src/lib/store.js` | starea aplicației |
| `src/components/Scene.jsx` | peisajele, clădirile și trenul, desenate în SVG |
| `src/lib/vision.js` | recunoașterea obiectelor cu camera, pe dispozitiv |
| `public/model/` | modelul YOLOX-Nano (Apache 2.0) și motorul ONNX Runtime Web (MIT), comprimate gzip |
| `src/screens/` | ecranele |
| `server/index.js` | conturi și progres |

Adaugi un cuvânt cu un rând nou la finalul listei `WORDS`. Nu schimba ordinea rândurilor existente:
progresul salvat e legat de poziția lor.
