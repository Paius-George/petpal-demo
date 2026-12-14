[← PetPal](../README.md) · [Cerințe](cerinte.md) · [Teste API](https://github.com/Paius-George/Tamagochi/blob/master/server/api-tests/README.md)

# Ghid tehnic

[Configurare](#configurare) · [Arhitectură](#arhitectură) · [Timpul și regulile jocului](#timpul-și-regulile-jocului) · [Web Push](#web-push) · [API](#api) · [Verificare](#verificare)

## Configurare

Proiectul folosește Node.js și npm. Versiunea testată este Node.js 24. Din rădăcina proiectului, rulează `npm install` o singură dată. Scriptul `postinstall` instalează și dependențele din `client/` și `server/`.

| Mod | Comandă | Date | O oră de joc la ×1 |
| --- | --- | --- | --- |
| Prezentare | `npm run demo` | SQLite în memorie, conturile `paius` și `demo` | 5 secunde |
| Joc cu salvare | `npm start` | Fișierul SQLite configurat | 60 de secunde implicit |
| Dezvoltare | `npm run dev` | Aceeași bază configurată ca la `npm start` | Valoarea `TICK_MS` |

În primele două moduri, Express servește interfața construită de Vite și API-ul la [localhost:8080](http://localhost:8080). Pentru dezvoltare, deschide [localhost:5173](http://localhost:5173). Vite redirecționează cererile către `/api` la serverul de pe portul 8080. Dacă schimbi portul, actualizează și [configurația proxy](https://github.com/Paius-George/Tamagochi/blob/master/client/vite.config.js).

### Demo pe GitHub Pages

Site-ul folosește rute cu `#`, stocare locală și aceleași reguli de îngrijire și evoluție ca serverul. Din rădăcina proiectului, construiește fișierele statice cu:

```bash
npm run build --prefix client -- --mode pages --base=/petpal-demo/
```

Publică fișierele din `client/dist/` la rădăcina ramurii `main` a repository-ului de prezentare, împreună cu `docs/PetPal-promo.mp4` și fișierul gol `.nojekyll`. [Repository-ul de prezentare](https://github.com/Paius-George/petpal-demo)

### Variabile de mediu

Modul demo funcționează fără fișier de configurare. Pentru a personaliza instalarea, creează `server/.env` pornind de la [exemplul inclus](https://github.com/Paius-George/Tamagochi/blob/master/server/.env.example). Păstrează fișierul existent dacă ai deja unul.

```bash
cp -n server/.env.example server/.env
```

În Windows Command Prompt poți folosi `if not exist server\.env copy server\.env.example server\.env`.

| Variabilă | Rol |
| --- | --- |
| `PORT` | Portul Express, implicit `8080` |
| `DB_FILE` | Calea bazei SQLite, implicit `petpal.sqlite` în directorul serverului |
| `TICK_MS` | Durata unei ore de joc în milisecunde la ×1, implicit `60000` |
| `SESSION_SECRET` | Șir aleator pentru semnarea sesiunii. Înlocuiește exemplul înainte de folosire. |
| `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY` | Perechea de chei generată pentru Web Push |
| `VAPID_SUBJECT` | Contactul expeditorului, de exemplu `mailto:echipa@example.com` |

Repornește serverul după modificări. Modul demo impune propria bază în memorie și propria durată de 5 secunde. Fișierul `.env` și baza locală sunt excluse din Git.

> [!WARNING]
> `npm run seed` reconstruiește baza configurată, șterge datele existente și pregătește contul `demo` cu Mochi, Bobo, Bunicu și Fluffy. Oprește serverul înainte de resetare. Pentru o demonstrație temporară este suficient `npm run demo`.

## Arhitectură

```mermaid
flowchart LR
    UI["React · Vite"] -->|HTTP| API["Express · Sesiuni"]
    API --> S["Servicii"]
    S --> G["Regulile jocului"]
    T["Ceasul serverului"] --> G
    S --> DB[("SQLite · Sequelize")]
    T --> DB
    G --> E["Evenimente"]
    E --> DB
    E --> P["Web Push"]
    P --> SW["Service worker"]
    SW -->|Deschide puiul| UI
```

| Zonă | Responsabilitate |
| --- | --- |
| [Pagini React](https://github.com/Paius-George/Tamagochi/tree/master/client/src/pages) și [componente](https://github.com/Paius-George/Tamagochi/tree/master/client/src/components) | Autentificare, galerie, adopție, îngrijire și notificări |
| [Client HTTP](https://github.com/Paius-George/Tamagochi/blob/master/client/src/api/client.js) și [hook-uri](https://github.com/Paius-George/Tamagochi/tree/master/client/src/hooks) | Cereri, sesiunea curentă, tema și actualizările periodice |
| [Rute](https://github.com/Paius-George/Tamagochi/tree/master/server/src/routes) și [middleware](https://github.com/Paius-George/Tamagochi/tree/master/server/src/middleware) | Sesiuni, validări HTTP, tratarea erorilor și servirea interfeței |
| [Servicii](https://github.com/Paius-George/Tamagochi/tree/master/server/src/services) | Acces la puii utilizatorului, acțiuni, istoric și abonamente Web Push |
| [Motor de joc](https://github.com/Paius-George/Tamagochi/tree/master/server/src/game) | Evoluție, timp, reguli și evenimente |
| [Modele](https://github.com/Paius-George/Tamagochi/blob/master/server/src/db/models.js) | `User`, `Pet`, `Notification` și `PushSubscription` |

Un utilizator poate avea mai mulți pui și mai multe abonamente. Fiecare alertă este asociată unui pui și proprietarului său. Ștergerea unui pui elimină și notificările legate de el.

## Timpul și regulile jocului

Serverul verifică puii activi la fiecare două secunde. O oră de joc se numește *tick*. Numărul de ore întregi scurse se calculează separat pentru fiecare pui.

```text
tick-uri datorate = floor((acum − ultima actualizare) × viteză / TICK_MS)
```

[Motorul de timp](https://github.com/Paius-George/Tamagochi/blob/master/server/src/game/loop.js) aplică cel mult 500 de tick-uri la o actualizare. Recuperează timpul scurs după o întrerupere și aduce starea la zi înainte de schimbarea vitezei. Pauza exclude timpul petrecut la viteza zero. [Blocarea pe pui](https://github.com/Paius-George/Tamagochi/blob/master/server/src/game/petLock.js) serializează operațiile concurente asupra aceluiași animal.

| Statistică | Valoare inițială | Evoluție de bază | Alertă |
| --- | ---: | --- | ---: |
| Hrană | 8 | −1 la două ore | ≤ 3 |
| Apă | 8 | −1 în fiecare oră | ≤ 3 |
| Energie | 10 | −1 la două ore când e treaz, +2 pe oră în somn | ≤ 2 |
| Fericire | 7 | −1 la trei ore | ≤ 2 |
| Sănătate | 10 | Depinde de celelalte valori și de vârstă | ≤ 3 |

Toate valorile rămân între 0 și 10. Când hrana ajunge la 2 sau mai jos, energia scade cu un punct suplimentar. Dacă hrana sau apa ajunge la cel mult 2, scade și fericirea. Fiecare valoare zero dintre hrană, apă și energie costă un punct de sănătate pe oră. Puiul recuperează un punct dacă primele trei valori sunt cel puțin 5 și fericirea este cel puțin 3.

Puiul adoarme la energie zero și se trezește la 10. Vârsta crește doar dacă hrana și apa depășesc 3. Pragurile etapelor sunt **0** pentru ou, **2** pentru bebeluș, **24** pentru copil, **72** pentru adult și **240** pentru bătrân. De la 240, sănătatea scade suplimentar cu un punct la fiecare 12 tick-uri. La sănătate zero, jocul se oprește pentru acel pui.

[Constantele](https://github.com/Paius-George/Tamagochi/blob/master/server/src/game/constants.js) definesc valorile, iar [regulile](https://github.com/Paius-George/Tamagochi/blob/master/server/src/game/rules.js) stabilesc ordinea aplicării lor. Interfața actualizează lista și fișa la 3 secunde, iar clopoțelul la 10 secunde. Efectul unei acțiuni reușite apare imediat.

## Web Push

Istoricul din aplicație funcționează și fără Web Push. Fiecare statistică generează o singură alertă la atingerea pragului. O nouă alertă devine posibilă după ce valoarea urcă peste prag.

1. Rulează `npm run vapid-keys` din rădăcina proiectului.
2. Completează cheile și adresa de contact în `server/.env`. Păstrează cheia privată doar pe server.
3. Pornește `npm run demo` și intră cu `paius` în Chrome pe [localhost:8080](http://localhost:8080).
4. Apasă „Activează notificările” și permite afișarea lor în browser.
5. Deschide-l pe Mochi, alege ×2 și închide fila. Lasă browserul și serverul pornite. De la 8 la 3 puncte de apă trec aproximativ 12,5 secunde, plus timpul necesar verificării și livrării.
6. Apasă notificarea pentru a deschide fișa lui Mochi. Pune jocul pe pauză și oferă-i apă. Verifică și istoricul din clopoțel.

Dacă nu primești mesajul, controlează permisiunea browserului, setările de notificare ale sistemului și răspunsul rutei `/api/push/public-key` după autentificare. Codul `503` indică lipsa configurării VAPID.

## API

Cu serverul pornit, deschide [Swagger UI](http://localhost:8080/api-docs) sau [specificația OpenAPI](http://localhost:8080/api-docs.json). În Swagger, începe cu `POST /api/auth/login` și trimite `{"username":"paius"}`. Browserul păstrează sesiunea pentru cererile următoare.

Autentificarea se bazează doar pe nume, conform cerinței proiectului. Oricine cunoaște numele poate deschide acel cont. Folosește date demonstrative. Numele acceptă 3–20 de litere latine fără diacritice, cifre și caracterul `_`.

### Sesiune și stare

| Metodă | Rută | Rezultat |
| --- | --- | --- |
| GET | `/api/health` | `200` și `{"status":"ok"}` |
| POST | `/api/auth/login` | `201` la creare sau `200` pentru cont existent |
| GET | `/api/auth/me` | Utilizatorul curent |
| POST | `/api/auth/logout` | Închide sesiunea, `204` |

### Pui

| Metodă | Rută | Parametri sau rezultat |
| --- | --- | --- |
| GET | `/api/pets` | `sort=name`, `age` sau `createdAt`. Prefixul `-` inversează ordinea. |
| POST | `/api/pets` | `{"name":"Mimi","species":"cat"}`. Speciile acceptate sunt `blob`, `dino` și `cat`. |
| GET | `/api/pets/:id` | Starea actualizată, inclusiv `stage`, `mood` și `stats` |
| PATCH | `/api/pets/:id` | `name`, `speed` sau ambele. Vitezele sunt `0`, `1`, `2`, `5` și `10`. |
| POST | `/api/pets/:id/actions` | `{"type":"water"}`. Acțiunile sunt `feed`, `water`, `play`, `sleep` și `wake`. |
| DELETE | `/api/pets/:id` | Șterge puiul și istoricul lui, `204` |

### Notificări și abonamente

| Metodă | Rută | Parametri sau rezultat |
| --- | --- | --- |
| GET | `/api/notifications` | Istoric de la cel mai recent mesaj. `?unread=true` selectează mesajele necitite. |
| PATCH | `/api/notifications/:id` | `{"read":true}` sau `{"read":false}` |
| GET | `/api/push/public-key` | Cheia publică VAPID |
| POST | `/api/push/subscriptions` | Salvează abonamentul browserului. Întoarce `201` la creare și `200` la actualizare. |
| DELETE | `/api/push/subscriptions` | Primește `endpoint` și șterge abonamentul, `204` |

Numai verificarea stării și autentificarea sunt publice dintre aceste operații. Restul răspund cu `401` în lipsa sesiunii. O resursă inexistentă sau care aparține altui utilizator întoarce `404`. Datele invalide duc la `400`, acțiunile incompatibile cu starea curentă la `409`, iar repetarea unei acțiuni în mai puțin de două secunde pe același pui la `429`.

```json
{
  "errors": [
    { "code": "PET_SLEEPING", "userMessage": "Mochi doarme. Trezește-l mai întâi." }
  ]
}
```

## Verificare

| Comandă din rădăcină | Ce verifică |
| --- | --- |
| `npm test` | Testele Node.js pentru reguli, API, persistență, documentație și service worker |
| `npm run lint` | Codul React cu Oxlint |
| `npm run build` | Generarea interfeței în `client/dist/` |
| `npx newman run server/api-tests/PetPal.postman_collection.json` | Colecția Postman pe serverul demo pornit în alt terminal |

Pentru verificarea manuală, urmează [scenariul din README](../README.md#pornire-rapidă) și [instrucțiunile pentru Postman sau IntelliJ](https://github.com/Paius-George/Tamagochi/blob/master/server/api-tests/README.md).
