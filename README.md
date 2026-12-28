# Traseu de limbi

Aplicație React de învățat franceză, germană, spaniolă, italiană și engleză, pentru vorbitori de română. Interfața și traducerile sunt și în engleză (la franceză, germană, spaniolă și italiană).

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
- Înainte de a primi alți utilizatori: confirmarea adresei,
  ștergerea contului și o politică de confidențialitate nu sunt incluse.

## Resetarea parolei prin e-mail

Copiază `.env.example` ca `.env` și completează `SMTP_USER` și `SMTP_PASS`, apoi repornește serverul. La Gmail, `SMTP_PASS` e o
parolă de aplicație, creată în contul Google după ce pornești verificarea în doi pași. `APP_URL` e adresa la care deschid oamenii aplicația.
Fără aceste date, linkul de resetare apare doar în terminalul serverului. Linkul merge o singură dată, timp de 30 de minute.

## Unde e fiecare lucru

| Loc | Ce conține |
| --- | --- |
| `src/content.js` | limbi, orașe, cuvinte, teste, lecții, texte, dialoguri |
| `src/story.js` | poveștile pe episoade, câte una pentru fiecare limbă |
| `src/i18n.js`, `src/i18n/` | limba interfeței: dicționarul englez și conținutul de sprijin în engleză |
| `src/screens/Return.jsx` | rezumatul săptămânii, mementoul, concursul și traseul cu prieteni |
| `src/program.js` | lecțiile noi, ordinea programei A1 – B2 și ce poți face după fiecare |
| `src/placement.js` | testul de nivel: 32 de întrebări pentru fiecare limbă |
| `src/lib/engine.js` | repetiția spațiată, planul zilei, kilometrii, nivelurile |
| `src/lib/platform.js` | salvarea pe server sau în browser |
| `src/lib/store.js` | starea aplicației |
| `src/components/Scene.jsx` | peisajele, clădirile și trenul, desenate în SVG |
| `src/lib/vision.js` | recunoașterea obiectelor cu camera, pe dispozitiv |
| `public/model/` | modelul YOLOX-Nano (Apache 2.0) și motorul ONNX Runtime Web (MIT), comprimate gzip |
| `src/screens/` | ecranele |
| `server/index.js`, `server/mail.js` | conturi și progres, e-mailul de resetare |

Adaugi un cuvânt cu un rând nou la finalul listei `WORDS`. Nu schimba ordinea rândurilor existente:
progresul salvat e legat de poziția lor.

## Concursul cu prieteni

Merge doar în varianta cu server (`npm run build`, apoi `npm start`), pentru că rezultatele trebuie văzute de toți.
Pe același Wi-Fi, prietenii deschid `http://IP-ul-calculatorului:3001`. De oriunde altundeva, aplicația trebuie pusă pe o găzduire cu Node 22.13 sau mai nou și cu disc care păstrează folderul `data`; cu https, pornește serverul cu `COOKIE_SECURE=1`.
Scorul la provocare e trimis de aplicația fiecărui jucător, deci concursul se bazează pe încredere.

## Altă limbă pentru interfață

Copiază `src/i18n/en.js`, tradu valorile și adaugă dicționarul în `src/i18n.js`. Explicațiile lecțiilor și poveștile au nevoie de propriile traduceri, ca în `src/i18n/en-content.js`.
