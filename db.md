# HairMeet DB

## Stack
* Backend: **NestJS**
* Baza danych: **PostgreSQL**
* ORM: **Prisma**


## Tabele

### 1. `users`

| Pole | Typ | Opis |
| :--- | :--- | :--- |
| `id` | `Int` (PK) | ID użytkownika |
| `email` | `String` (Unique) | Adres e-mail |
| `passwordHash` | `String` | Hash hasła |
| `firstName` | `String` | Imię |
| `lastName` | `String` | Nazwisko |
| `phone` | `String` | Numer telefonu |
| `role` | `Role` (Enum) | Rola: `CLIENT`, `OWNER` |
| `registerDate` | `DateTime` | Data założenia konta |


### 2. `salons`

| Pole | Typ | Opis |
| :--- | :--- | :--- |
| `id` | `Int` (PK) | ID salonu |
| `ownerId` | `Int` (FK) | ID właściciela z tabeli `users` |
| `name` | `String` | Nazwa salonu |
| `description` | `String?` | Krótki opis salonu (opcjonalny) |
| `city` | `String` | Miasto, w którym znajduje się salon |
| `address` | `String` | Dokładny adres salonu |
| `phone` | `String` | Telefon kontaktowy salonu |
| `imageUrl` | `String?` | Link do głównego zdjęcia (Cloudinary) (opcjonalny) |


### 3. `opening_hours`

| Pole | Typ | Opis |
| :--- | :--- | :--- |
| `id` | `Int` (PK) | ID |
| `salonId` | `Int` (FK) | ID salonu z tabeli `salons` |
| `dayOfWeek` | `Int` | Dzień tygodnia (1 = poniedziałek [...] 7 = niedziela) |
| `openTime` | `String` | Godzina otwarcia |
| `closeTime` | `String` | Godzina zamknięcia |
| `isClosed` | `Boolean` | Czy salon jest zamknięty w ten dzień (default: `false`) |


### 4. `employees`

| Pole | Typ | Opis |
| :--- | :--- | :--- |
| `id` | `Int` (PK) | ID pracownika |
| `salonId` | `Int` (FK) | ID salonu z tabeli `salons` |
| `name` | `String` | Imię lub nick pracownika |
| `specialization` | `String` | Specjalizacja |
| `avatarUrl` | `String?` | Link do zdjęcia profilowego (Cloudinary) (opcjonalny) |


### 5. `services`

| Pole | Typ | Opis |
| :--- | :--- | :--- |
| `id` | `Int` (PK) | ID usługi |
| `salonId` | `Int` (FK) | ID salonu z tabeli `salons` |
| `name` | `String` | Nazwa usługi |
| `description` | `String?` | Opis usługi (opcjonalny) |
| `price` | `Decimal` | Cena usługi |
| `durationMinutes` | `Int` | Czas trwania w minutach |


### 6. `reservations`

| Pole | Typ | Opis |
| :--- | :--- | :--- |
| `id` | `Int` (PK) | ID wizyty |
| `clientId` | `Int` (FK) | ID klienta z tabeli `users` |
| `salonId` | `Int` (FK) | ID salonu z tabeli `salons` |
| `serviceId` | `Int` (FK) | ID wybranej usługi z tabeli `services` |
| `employeeId` | `Int` (FK) | ID wybranego pracownika z tabeli `employees` |
| `startTime` | `DateTime` | Data i godzina rozpoczęcia wizyty |
| `endTime` | `DateTime` | Data i godzina zakończenia wizyty |
| `status` | `ReservationStatus (Enum)` | Status: `PENDING`, `CONFIRMED`, `CANCELLED`, `COMPLETED` |
| `notes` | `String?` | Wiadomość od klienta (opcjonalna) |
| `createdAt` | `DateTime` | Data utworzenia rezerwacji |


### 7. `reviews`

| Pole | Typ | Opis |
| :--- | :--- | :--- |
| `id` | `Int` (PK) | ID opinii |
| `clientId` | `Int` (FK) | ID klienta z tabeli `users` |
| `salonId` | `Int` (FK) | ID salonu z tabeli `salons` |
| `reservationId` | `Int?` (FK - 1:1) | ID rezerwacji z tabeli `reservations` (opcjonalne) |
| `rating` | `Int` | Ocena w skali 1-5 |
| `comment` | `String?` | Treść opinii (opcjonalna) |
| `createdAt` | `DateTime` | Data dodania opinii |


### 8. `favorite_salons` (N:N)

| Pole | Typ | Opis |
| :--- | :--- | :--- |
| `userId` | `Int` (PK, FK) | ID klienta z tabeli `users` |
| `salonId` | `Int` (PK, FK) | ID salonu z tabeli `salons` |