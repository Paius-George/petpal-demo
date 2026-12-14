[← PetPal](../README.md) · [Ghid tehnic](ghid-tehnic.md) · [Teste API](https://github.com/Paius-George/Tamagochi/blob/master/server/api-tests/README.md)

# Cerințele proiectului

Cele 28 de cerințe din „Tamagotchi Virtual Pet — Specificație extinsă și task-uri” sunt grupate după identificatorii din enunț. Fiecare rând indică implementarea și o metodă de verificare.

## Backend

| ID | Implementare | Verificare |
| --- | --- | --- |
| BE-01 | [Server Express](https://github.com/Paius-George/Tamagochi/blob/master/server/src/index.js) și [configurare](https://github.com/Paius-George/Tamagochi/blob/master/server/src/config.js) | [Starea serverului](https://github.com/Paius-George/Tamagochi/blob/master/server/test/health.test.js) la `GET /api/health` |
| BE-02 | [Modele Sequelize](https://github.com/Paius-George/Tamagochi/blob/master/server/src/db/models.js), SQLite și [date pentru prezentare](https://github.com/Paius-George/Tamagochi/blob/master/server/src/db/demoData.js) | [Validări și relații](https://github.com/Paius-George/Tamagochi/blob/master/server/test/models.test.js) |
| BE-03 | [Autentificare](https://github.com/Paius-George/Tamagochi/blob/master/server/src/routes/auth.js) și [sesiuni](https://github.com/Paius-George/Tamagochi/blob/master/server/src/middleware/session.js) | [Cont nou, cont existent și logout](https://github.com/Paius-George/Tamagochi/blob/master/server/test/auth.test.js) |
| BE-04 | [Erori JSON](https://github.com/Paius-George/Tamagochi/blob/master/server/src/middleware/errors.js) și [jurnal HTTP](https://github.com/Paius-George/Tamagochi/blob/master/server/src/middleware/logger.js) | Trimite un nume invalid și verifică răspunsul `400` și durata cererii în terminal. |
| BE-05 | [Reguli pure](https://github.com/Paius-George/Tamagochi/blob/master/server/src/game/rules.js) și [constante](https://github.com/Paius-George/Tamagochi/blob/master/server/src/game/constants.js) | [Acțiuni, relații între statistici și praguri](https://github.com/Paius-George/Tamagochi/blob/master/server/test/rules.test.js) |
| BE-06 | [Timpul serverului](https://github.com/Paius-George/Tamagochi/blob/master/server/src/game/loop.js) și [sincronizarea pe pui](https://github.com/Paius-George/Tamagochi/blob/master/server/src/game/petLock.js) | [Timp scurs, pauză și schimbări de viteză](https://github.com/Paius-George/Tamagochi/blob/master/server/test/loop.test.js) |
| BE-07 | [Adopție, listare, modificare și ștergere](https://github.com/Paius-George/Tamagochi/blob/master/server/src/services/petService.js) | [Sortare, validări și separarea conturilor](https://github.com/Paius-George/Tamagochi/blob/master/server/test/pets.test.js) |
| BE-08 | [Acțiunile puiului](https://github.com/Paius-George/Tamagochi/blob/master/server/src/routes/pets.js) | [Cererile HTTP](https://github.com/Paius-George/Tamagochi/blob/master/server/api-tests/pets.http) includ toate cele cinci acțiuni. |
| BE-09 | [Evenimente](https://github.com/Paius-George/Tamagochi/blob/master/server/src/game/events.js) și [istoric](https://github.com/Paius-George/Tamagochi/blob/master/server/src/services/notificationService.js) | [Praguri, alerte și marcarea mesajelor](https://github.com/Paius-George/Tamagochi/blob/master/server/test/notifications.test.js) |
| BE-10 | [Abonamente și livrare Web Push](https://github.com/Paius-George/Tamagochi/blob/master/server/src/services/pushService.js) | [Teste cu livrare simulată](https://github.com/Paius-George/Tamagochi/blob/master/server/test/push.test.js) și [probă în browser](ghid-tehnic.md#web-push) |
| BE-11 | [Specificație OpenAPI](https://github.com/Paius-George/Tamagochi/blob/master/server/src/docs/swagger.js) și descrieri în [rute](https://github.com/Paius-George/Tamagochi/tree/master/server/src/routes) | [Concordanța dintre Swagger și Postman](https://github.com/Paius-George/Tamagochi/blob/master/server/test/docs.test.js) |
| BE-12 | [Servirea interfeței React prin Express](https://github.com/Paius-George/Tamagochi/blob/master/server/src/middleware/client.js) | [Teste pentru resursele statice și rutele React](https://github.com/Paius-George/Tamagochi/blob/master/server/test/client.test.js) |
| BE-13 | [Colecție Postman](https://github.com/Paius-George/Tamagochi/blob/master/server/api-tests/PetPal.postman_collection.json) și [cereri IntelliJ](https://github.com/Paius-George/Tamagochi/blob/master/server/api-tests/README.md) | 23 de cereri Postman și 38 de verificări |

## Frontend

| ID | Implementare | Verificare în aplicație |
| --- | --- | --- |
| FE-01 | [Vite](https://github.com/Paius-George/Tamagochi/blob/master/client/vite.config.js) și [React Router](https://github.com/Paius-George/Tamagochi/blob/master/client/src/App.jsx) | Rulează `npm run dev` și reîncarcă pagina unui pui. |
| FE-02 | [Client HTTP comun](https://github.com/Paius-George/Tamagochi/blob/master/client/src/api/client.js) | Verifică încărcarea listei și mesajul de eroare când serverul este oprit. |
| FE-03 | [Autentificare](https://github.com/Paius-George/Tamagochi/blob/master/client/src/pages/LoginPage.jsx) și [rute protejate](https://github.com/Paius-George/Tamagochi/blob/master/client/src/components/ProtectedRoute.jsx) | Deschide `/pets` după logout și autentifică-te cu `paius`. |
| FE-04 | [Puii mei](https://github.com/Paius-George/Tamagochi/blob/master/client/src/pages/PetsPage.jsx) | Sortează după vârstă și selectează „Au nevoie de tine”. |
| FE-05 | [Adopție](https://github.com/Paius-George/Tamagochi/blob/master/client/src/pages/NewPetPage.jsx) | Alege una dintre cele trei specii și dă-i un nume. |
| FE-06 | [Fișa puiului](https://github.com/Paius-George/Tamagochi/blob/master/client/src/pages/PetPage.jsx) și [redenumire](https://github.com/Paius-George/Tamagochi/blob/master/client/src/components/PetNameEditor.jsx) | Schimbă numele, reîncarcă pagina și verifică valoarea salvată. |
| FE-07 | [Bare de stare](https://github.com/Paius-George/Tamagochi/blob/master/client/src/components/StatBar.jsx) | Apasă „Joacă” și urmărește modificările de energie, apă și fericire. |
| FE-08 | [Imaginea puiului](https://github.com/Paius-George/Tamagochi/blob/master/client/src/components/PetImage.jsx) și [habitatul](https://github.com/Paius-George/Tamagochi/blob/master/client/src/components/PetHabitat.jsx) | Compară puiul treaz cu cel adormit și apasă pe el pentru a-l mângâia. |
| FE-09 | [Butoane de îngrijire](https://github.com/Paius-George/Tamagochi/blob/master/client/src/components/ActionBar.jsx) | După o acțiune, urmărește cele două secunde de așteptare. |
| FE-10 | [Controlul vitezei](https://github.com/Paius-George/Tamagochi/blob/master/client/src/components/SpeedControl.jsx) | Schimbă viteza unui singur pui și apoi pune-l pe pauză. |
| FE-11 | [Actualizare periodică](https://github.com/Paius-George/Tamagochi/blob/master/client/src/hooks/usePolling.js) | Urmărește statisticile unui pui activ fără reîncărcare manuală. |
| FE-12 | [Clopoțel și notificări](https://github.com/Paius-George/Tamagochi/blob/master/client/src/components/NotificationBell.jsx) | Deschide o alertă și verifică fișa puiului indicat. |
| FE-13 | [Abonare](https://github.com/Paius-George/Tamagochi/blob/master/client/src/utils/push.js) și [service worker](https://github.com/Paius-George/Tamagochi/blob/master/client/public/sw.js) | Verifică [livrarea cu fila închisă](ghid-tehnic.md#web-push) și [testele pentru click](https://github.com/Paius-George/Tamagochi/blob/master/server/test/service-worker.test.js). |
| FE-14 | [In memoriam](https://github.com/Paius-George/Tamagochi/blob/master/client/src/components/Memorial.jsx) și [confirmarea ștergerii](https://github.com/Paius-George/Tamagochi/blob/master/client/src/components/ConfirmDialog.jsx) | Deschide-l pe Fluffy, apasă „Șterge” și anulează cu Esc. |
| FE-15 | [39 de imagini WebP](https://github.com/Paius-George/Tamagochi/tree/master/client/src/assets/pets) | Fiecare specie are un ou și patru etape cu câte trei expresii. |

## Verificări de predare

- **Aplicație** · `npm start` construiește interfața și pornește serverul. `npm run demo` încarcă date temporare pentru prezentare.
- **Teste automate** · 120 de teste trecute cu `npm test`. Verificarea interfeței cu `npm run lint` și construirea cu `npm run build` au trecut.
- **API** · Cele 38 de verificări Postman au trecut pe serverul demo. Livrarea Web Push se verifică separat de colecția HTTP.
- **Browser** · Capturile din [turul aplicației](../README.md#turul-aplicației) folosesc Chrome la 1280 px și un ecran mobil emulat la 375 px.
- **Notificări** · Primirea unei alerte de apă cu fila închisă a fost verificată în Chrome. Testele simulează apăsarea notificării. Deschiderea din centrul de notificări al sistemului rămâne de verificat manual.
