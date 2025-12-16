# Biblioteka1

# License
Projekt udostępniony na licencji MIT!

# Opis
Projekt BibliotekaV1 to bardzo prosta aplikacja napisana w Node.js która pozwala na zarządzanie
własną biblioteką książek. Po zalogowaniu za pomocą podania loginu i hasła użytkownik ma pełny dostęp do biblioteki.
Posiada możliwosc dodawac,edytować, usuwać ksiązki, zaznaczac ich status oraz możliwość dodania opisu tej książki.

# Funkcjonalność
Logowanie użytkownika (dostęp do danych jest dopiero po zalogowaniu),
Dodawanie książek,
Edycja książek,
Usuwanie książek,
Wyświetla szczegóły ksiażki,
Możliwość filtrowania książek po statusie,
Możliwość sortowania po tytule lub po dacie dodania,
Obsługa blędu 404 i mozliwość powrotu do index,

# Technologie
Node.js, 
Express.js, 
MongoDB, 
Mongoose, 
EJS, 
express-session, 
Docker (MongoDB), 

# Instrukcja instalacji i uruchomienia
Sklonuj projekt, 
w konsoli wprowadż npm install, 
utwórz plik .env w katologu glównym, 
MONGO_URI=mongodb://localhost:27017/biblioteka, 
LOGIN=Zenia, 
PASSWORD=123@!, 
wprowadć tam to, 
nastepnie wprowadż npm start, 
i otworz przeglądarke na odpowiednim localhost:
! Wymagane: Node.js oraz Docker.

# Lista endpointów
GET /
Wyświetla listę książek zalogowanego użytkownika

GET /login
Wyświetla formularz logowania

POST /login
Loguje użytkownika

GET /logout
Wylogowuje użytkownika 

GET /books/add
Wyświetla formularz dodawania nowej książki

POST /books/add
Dodaje nową książkę do biblioteki użytkownika

GET /books/edit/:id
Wyświetla formularz edycji wybranej książki

POST /books/edit/:id
Zapisuje zmiany w edytowanej książce

POST /books/delete/:id
Usuwa wybraną książkę z biblioteki użytkownika

# Autor
Żenia Kutepova 4f gr2
