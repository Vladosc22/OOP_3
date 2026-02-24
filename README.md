🏋️ FitZone Premium — Gym Management System (C++ OOP + Validation + Menus)
📖 Project Overview

FitZone Premium is a C++ console application that simulates a small gym management system.
It manages clients, their subscriptions (abonamente), account balance (sold), authentication (phone + password), and administrative actions such as applying special offers.

The project demonstrates OOP concepts (classes, encapsulation, enums, friend functions/classes), input validation with std::regex, and menu-driven program flow.

✅ Features
👤 Client Management

✅ Register new clients with validation
✅ Authentication (login) using phone + password
✅ Update personal data (name, age)
✅ Show profile with full subscription details
✅ Unique phone number enforcement
✅ Capacity limit (max 100 clients)

💳 Balance (Sold)

✅ Add money to account
✅ Automatically deduct subscription price on activation
✅ Admin can apply “special offer” bonus (adds money)

🎟️ Subscription (Abonament) Lifecycle

✅ Subscription types (Standard / Premium / VIP / Nelimitat / Part-Time)
✅ Status workflow using enum StareAbonament:

NEPROCURAT → not purchased

PROCURAT → purchased

ACTIV → activated

EXPIRAT → expired

✅ Store important dates:

purchase date

activation date

expiry date
✅ Date validation format: YYYY-MM-DD

🧮 Discounts

✅ Discount calculation based on age + extra percent
✅ Maximum discount capped at 50%

🧑‍💼 Admin Tools

✅ View all registered clients
✅ Apply special offer bonus to a client by phone

🏗️ Core Components
enum StareAbonament

Represents subscription status:

NEPROCURAT, PROCURAT, ACTIV, EXPIRAT

class Abonament

Fields:

tip, durata (months), pret

stare

dataProcurarii, dataActivarii, dataExpirarii

Key methods:

procura(data)

activeaza(dataActivare, dataExpirare)

expira()

validation setters + afiseazaDetalii()

class Client

Fields:

nume, telefon, parola, varsta

sold

Abonament abonament

Key methods:

adaugaSold(suma)

procuraAbonament(abonament, data)

activeazaAbonament(dataA, dataE) (checks state + balance)

schimbaParola(old, new)

afiseazaProfil()

Includes:

friend double calculeazaReducere(...)

friend class Sala

class Sala

Stores up to 100 clients in a fixed array:

Client clienti[MAX_CLIENTI]

numarClienti

numeSala

Key methods:

inregistreazaClient(...) (validates phone/age/unique phone)

autentificare(telefon, parola) → returns Client*

afiseazaTotiClientii()

ofertaSpeciala(telefon, procentReducere) → adds bonus to sold

🧾 Input Validation
Phone validation (std::regex)

Accepted formats:

+373XXXXXXXX (8 digits after +373)

0XXXXXXXX (0 + 8 digits)

Regex:

(\+373\d{8}|0\d{8})

Date validation

Format required:

YYYY-MM-DD

Regex:

\d{4}-\d{2}-\d{2}

🖥️ Menus
Main Menu
1. Înregistrare client nou
2. Autentificare
3. Afișează toți clienții
4. Ofertă specială (admin)
5. Ieșire
Client Menu (after login)
1. Vizualizează profil
2. Adaugă sold
3. Procură abonament
4. Activează abonament
5. Calculează reducere
6. Schimbă parolă
7. Modifică date personale
8. Deconectare



Laboratorul 3 – Particularități: clase și obiecte. Funcții și clase friend. 
Acces la date prin getteri și setteri.


În Laboratorul 2, au fost definite primele clase ale aplicației (Client și Abonament) și s-a realizat un meniu minimal.
În acest laborator, sistemul trebuie să evolueze către un scenariu mai realist:
-	datele interne ale claselor nu vor mai fi accesibile direct, ci doar prin metode controlate (încapsulare),
-	utilizatorii vor putea să se autentifice și să își gestioneze profilul,
-	toți clienții vor fi gestionați de o clasă centrală (Sala), folosind un array static,
-	se vor introduce mecanisme speciale de colaborare (funcții și clase friend), pentru a calcula reduceri sau pentru a permite acces direct la anumite date private.
Astfel, aplicația devine un prim pas spre un sistem real de management al unei săli de sport.
 
Obiective

1.	Să se aplice principiul încapsulării asupra claselor definite anterior.
2.	Să se implementeze un mecanism simplu de autentificare a utilizatorilor.
3.	Să se introducă funcții și clase friend pentru a permite accesul controlat la informațiile private.
4.	Să se creeze un meniu care să ofere atât funcționalități globale (gestionarea utilizatorilor), cât și funcționalități individuale (gestionarea unui profil după autentificare).
5.	Să se testeze sistemul prin scenarii reale (înregistrare, autentificare, procurare și activare abonament, gestionarea soldului).
 
 Sarcina laboratorului
Încapsularea datelor
1.	Toate atributele claselor trebuie să fie private.
2.	Accesul și modificarea se fac prin metode controlate, care includ validări (ex.: vârsta să fie pozitivă, numele să nu fie gol, prețul să fie >0).
Gestionarea utilizatorilor
1.	Se va crea o clasă Sala care păstrează toți utilizatorii într-un array dinamic și gestionează fluxul sistemului.
2.	Trebuie să existe o metodă prin care să fie adăugat un client nou, cu verificarea unicitații numărului de telefon.
3.	Să existe posibilitatea de afișare a listei de utilizatori și a detaliilor unui client ales.
Funcții și clase friend
1.	Va exista o funcție friend care calculează reducerea pentru un abonament, în funcție de vârsta clientului.
2.	Clasa Sala va fi declarată friend a clasei Client, pentru a putea accesa date private atunci când gestionează lista de clienți.
Clasa Abonament – atribute de tip dată
Abonamentul trebuie să aibă dimensiune temporală pentru statut. Prin urmare, clasa Abonament va conține atribute legate de:
-	data procurării abonamentului (când a fost achiziționat);
-	data activării (când abonamentul începe efectiv să fie folosit);
-	data expirării (calculată în funcție de tipul și durata abonamentului)
-	Aceste date trebuie gestionate prin getteri și setteri și validate conform unui format strict:
Fluxul aplicației
1.	Programul trebuie să ofere un meniu de bază, unde utilizatorii pot fi creați, listați sau autentificați.
2.	După autentificare, trebuie să existe un meniu principal, unde utilizatorul își poate vizualiza profilul, procura și activa un abonament, încărca soldul și modifica date personale.
3.	La procurarea unui abonament se aplică reducerea calculată prin funcția friend.
 
 Meniurile (orientativ)
Meniu de bază:
1.	Creare utilizator nou.
2.	Listă utilizatori (nume + telefon).
3.	Autentificare (după telefon).
4.	Ieșire.
Meniu principal (după autentificare):
1.	Vizualizare profil și abonament.
2.	Procurare abonament (cu reducere aplicată).
3.	Activare abonament (se ).
4.	Încărcare sold.
5.	Modificare date personale.
6.	Deconectare. Testează programul (scenarii de utilizare)

Creare utilizatori
1.	Creează câțiva utilizatori diferiți.
2.	Încearcă să creezi unul cu telefon duplicat → aplicația nu trebuie să permită.
Autentificare
1.	Autentifică-te cu un utilizator existent.
2.	Încearcă un telefon inexistent → programul trebuie să semnaleze eroarea.
Procurare abonament
1.	Încearcă să cumperi un abonament fără sold suficient → tranzacția trebuie refuzată.
2.	Încarcă sold și reîncearcă → abonamentul trebuie procurat.
3.	Verifică dacă reducerea este aplicată corect în funcție de vârsta clientului și tipul abonamentului.
Activarea abonamentului
După procurare, verifică dacă starea este afișată corect: „procurat”, „activ” sau „expirat”.
Gestionarea datelor
1.	Încarcă un sold valid și invalid, pentru a testa validările.
2.	Modifică numele și vârsta cu date corecte și incorecte.
Flux complet
Deconectează-te și autentifică-te cu alt client → verifică dacă profilul său afișează corect datele și abonamentul.
Validări de atribute
Toate datele introduse trebuie să respecte un format strict și uniform, astfel încât aplicația să nu accepte valori arbitrare.
Exemplu:
-	Telefon – trebuie să fie unic și să respecte formatul 0(6/7)XXXXXXX (9 cifre) sau format internațional +373(6/7)XXXXXXX. Ex.: valid → 069123456, invalid → 12345 sau abcd123.
-	Datele – format obligatoriu YYYY-MM-DD. Ex.: valid → 2025-03-06, invalid → 06/03/2025 sau 2025-13-40.


