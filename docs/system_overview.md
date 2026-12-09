# System Overview & STRIDE-scope (MediNova)

**Valda kritiska services:** `Identity / Authentication Service` samt `Lab Results Service` & `Lab / EHR Database`.  
**Valt STRIDE-scope:** `Patient` ↔ `Web App / API Gateway` ↔ `Auth Service` ↔ `Lab Results Service` ↔ `Lab / EHR Database`.  
**Motivering:** Flödena hanterar inloggning och känslig patientdata, vilket ger ett tydligt och hanterbart scope inför STRIDE-analysen.

## Dataflöden
* **Flow 1 (Patient login):** `Patient` → `API Gateway` (`credentials`) → `Auth Service` ↔ `Identity DB/IdP` (`verification`) → `Patient` (`token` + `confirmation`).
* **Flow 2 (View laboratory results):** `Patient` → `API Gateway` (`GET /lab-results` + `token`) → `Auth Service` (`token verification`) → `Lab Results Service` (`authorisation` av `patient_id`) ↔ `Lab / EHR Database` (`retrieval` → `display`).

## Trust Boundaries
* **TB-01:** Internet ↔ Web App / API Gateway (obetrodd extern trafik).
* **TB-02:** API Gateway ↔ Auth Service / Identity DB (skyddad identitetszon).
* **TB-03:** App-lager ↔ Lab / EHR Database (strikt behörighetskontrollerad journaldata).
