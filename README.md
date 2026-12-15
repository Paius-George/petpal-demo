[![PetPal · Un pui virtual pe ecranul unei jucării retro. Deschide demo-ul video de 46 de secunde.](docs/readme-banner.png)](https://paius-george.github.io/petpal-demo/PetPal-promo.mp4)

<p align="center">
  <a href="#demo-video"><strong>Demo video</strong></a> ·
  <a href="#pornire-rapidă">Pornire rapidă</a> ·
  <a href="#turul-aplicației">Turul aplicației</a> ·
  <a href="docs/ghid-tehnic.md">Ghid tehnic</a> ·
  <a href="docs/cerinte.md">Cerințe</a>
</p>

# PetPal · Tamagotchi Virtual Pet

Adoptă un Blob, un Dino sau o Pisică și crește-l de la ou până la bătrânețe. Fiecare pui are propriul ritm. Când te joci cu el, devine mai fericit, dar consumă energie și apă. Dacă pleci, timpul continuă pe server, iar o notificare te poate aduce înapoi când are nevoie de tine.

**[Joacă demo-ul online](https://paius-george.github.io/petpal-demo/)**. Alege un nume, de exemplu `paius`. Versiunea GitHub Pages rulează în browser, păstrează progresul pe dispozitiv și afișează alertele în joc. Web Push și API-ul Swagger sunt disponibile când rulezi serverul separat.

## Demo video

**[▶ Pe cine adopți azi?](https://paius-george.github.io/petpal-demo/PetPal-promo.mp4)** · 46 de secunde · 1920 × 1080 · 60 fps · [Descarcă MP4-ul](PetPal-promo.mp4?raw=true)

În demo, `paius` adoptă un pui, îi schimbă numele din Milo în Mochi și vede cine are nevoie de îngrijire. Urmărește barele lui Bobo în timpul jocului și observă cum o alertă de apă te duce la Mochi.

| Moment | Ce vezi în clip |
| --- | --- |
| 00:00 | Autentificarea, alegerea speciei și redenumirea |
| 00:10 | Sortarea puilor și filtrul „Au nevoie de tine” |
| 00:14 | Hrana, apa, joaca, somnul, trezirea și mângâierea |
| 00:22 | Pauza, vitezele de joc, cele cinci etape de creștere și stările puiului |
| 00:30 | Notificarea push, istoricul alertelor și ecranul „In memoriam” |
| 00:38 | Swagger UI, modul întunecat și interfața pe telefon |

Clipul folosește capturi din aplicație și muzică originală. Montajul accelerează creșterea puiului și recreează grafic notificarea de sistem. Fișierul include 12 capitole pentru playerele compatibile.

## Pornire rapidă

Pentru instalarea locală și legăturile către cod ai nevoie de acces la [repository-ul sursă](https://github.com/Paius-George/Tamagochi).

Folosește **Node.js 24** și npm. Rulează comenzile din rădăcina proiectului.

```bash
git clone https://github.com/MrHusku/Tamagochi.git
cd Tamagochi
npm install
npm run demo
```

Deschide [localhost:8080](http://localhost:8080) și intră cu **`paius`**. Cei patru pui pornesc pe pauză. Modul demo păstrează datele în memorie și le resetează la repornire. Contul `demo` este separat pentru testele API.

**Încearcă primul traseu.** Alege „Au nevoie de tine”, deschide-l pe Bobo și apasă „Apă”. Urmărește cum hidratarea crește de la 2 la 5. După două secunde, apasă „Hrănește” și revino la listă. Selectează din nou filtrul și vei vedea că Bobo a ieșit din el.

### Joc cu salvare

După instalare, oprește modul demo și rulează `npm start`. Aplicația creează automat contul la prima intrare și păstrează progresul în SQLite. Pentru a modifica portul, durata unei ore de joc sau cheile Web Push, copiază [`server/.env.example`](https://github.com/Paius-George/Tamagochi/blob/master/server/.env.example) în `server/.env` la prima configurare. [Vezi ghidul de configurare](docs/ghid-tehnic.md#configurare).

> [!WARNING]
> `npm run seed` șterge datele din baza configurată și creează contul `demo` cu patru pui. Pentru prezentări poți folosi direct `npm run demo`.

## Turul aplicației

### 1 · Intră și alege un pui

| Autentificare | Adopție |
| :--- | :--- |
| [![Formularul de autentificare cu numele paius](docs/screenshots/login.png)](docs/screenshots/login.png) | [![Formularul de adopție cu Blob, Dino și Pisică](docs/screenshots/adopt.png)](docs/screenshots/adopt.png) |
| Introdu un nume de 3–20 de caractere. La următoarea vizită, același nume îți deschide colecția. | Alege specia și numele. Fiecare pui începe ca ou, iar numele se poate modifica ulterior. |

### 2 · Vezi cine are nevoie de tine

[![Puii lui paius cu starea, vârsta și statisticile fiecăruia](docs/screenshots/dashboard.png)](docs/screenshots/dashboard.png)

**Puii mei** grupează toate animalele într-un singur ecran. În captură, Bobo are hrana la 3/10 și apa la 2/10. Filtrul „Au nevoie de tine” afișează puii în viață cu cel puțin o valoare de 3/10 sau mai mică. Poți sorta după nume, vârstă sau data adopției.

### 3 · Îngrijește-l și urmărește cum crește

[![Bobo în etapa Copil, cu cinci bare de stare, acțiuni și controlul timpului](docs/screenshots/pet-detail.png)](docs/screenshots/pet-detail.png)

Barele arată hrana, apa, energia, fericirea și sănătatea. După fiecare acțiune vezi diferența față de valoarea anterioară. Apasă direct pe pui pentru a-l mângâia. Reacția este vizuală și păstrează valorile neschimbate.

| Acțiune | Efect |
| --- | --- |
| Hrănește / Apă | +3 hrană sau +3 apă, până la 10. Hrănirea unui pui deja sătul scade fericirea cu 1. |
| Joacă | +3 fericire, −2 energie, −1 apă |
| Culcă / Trezește | În somn, puiul recuperează 2 puncte de energie pe oră de joc. |
| Pauză / ×1 / ×2 / ×5 / ×10 | Schimbă ritmul doar pentru puiul selectat. |

Puiul crește când hrana și apa depășesc ambele 3/10. Sub peisaj poți urmări traseul **Ou → Bebeluș → Copil → Adult → Bătrân**.

### 4 · Revino la o alertă

| Notificări | In memoriam |
| :--- | :--- |
| [![Mochi are 3 din 10 la apă și o alertă necitită în clopoțel](docs/screenshots/notifications.png)](docs/screenshots/notifications.png) | [![Fișa lui Fluffy cu vârsta atinsă și opțiunile de adopție și ștergere](docs/screenshots/memorial.png)](docs/screenshots/memorial.png) |
| Mochi a ajuns la 3/10 la apă. Apasă alerta pentru a o marca drept citită și a deschide fișa lui. [Web Push](docs/ghid-tehnic.md#web-push) poate trimite mesajul și cu fila închisă. | Fișa lui Fluffy păstrează vârsta atinsă. „Adoptă din nou” deschide formularul pentru un alt pui. Ștergerea definitivă cere confirmare. |

### 5 · Pe telefon și în modul întunecat

[![Aceeași colecție în modul întunecat, cu peisaje nocturne](docs/screenshots/dark-mode.png)](docs/screenshots/dark-mode.png)

Butonul din bara de sus schimbă tema întregii aplicații. Când un pui adoarme, peisajul lui trece la noapte chiar și în tema luminoasă. Animațiile respectă preferința de mișcare redusă din sistem.

<details>
<summary><strong>Vezi cele două ecrane pe telefon la 375 px</strong></summary>

| Lista puilor | Fișa puiului |
| :--- | :--- |
| <img src="docs/screenshots/mobile-dashboard.png" width="270" alt="Lista de pe telefon cu câte un pui pe rând"> | <img src="docs/screenshots/mobile-pet.png" width="270" alt="Bobo pe telefon, cu statisticile și acțiunile sub peisaj"> |
| Cardurile se așază pe o coloană. Filtrele și sortarea rămân deasupra listei. | Starea, acțiunile și viteza apar sub pui, în ordinea interacțiunii. |

</details>

## Pentru dezvoltatori

Interfața folosește **React, Vite și React Router**. Serverul **Node.js și Express** calculează evoluția puilor, iar **Sequelize și SQLite** păstrează progresul.

| Resursă | Conținut |
| --- | --- |
| [Ghid tehnic](docs/ghid-tehnic.md) | Configurare, comenzi, reguli de joc, Web Push și cele 15 operații API |
| [Cerințele proiectului](docs/cerinte.md) | Cele 13 cerințe backend și 15 frontend, cu legături către implementare |
| [Testarea API](https://github.com/Paius-George/Tamagochi/blob/master/server/api-tests/README.md) | Colecția Postman, Newman și fișierele HTTP pentru IntelliJ |
| [Swagger UI](http://localhost:8080/api-docs) · [OpenAPI JSON](http://localhost:8080/api-docs.json) | Documentația interactivă disponibilă după pornirea serverului |

```bash
npm test
npm run lint
npm run build
```

<details>
<summary>Înregistrări anterioare</summary>

- [Turul interfeței, 55 de secunde](docs/ui-demo.mp4)
- [Prima demonstrație, inclusiv Swagger UI](docs/demo.mp4)

</details>
