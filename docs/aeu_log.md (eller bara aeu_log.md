# Assumptions, Evidence & Unknowns Log (MediNova)

* **Team:** ITSX26
* **Week / Sprint:** Vecka 2 – Preparation II
* **Date:** 2026-12-14
* **Review status:** Draft

---

## 1. Masterlogg

| ID | Typ | Påstående / Fråga | Källa eller grund | Koppling | Säkerhet | Påverkan om fel / obesvarad | Ägare | Nästa steg | Status / datum |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **E-001** | Evidence | MediNova hanterar patientinloggning och digital visning av laboratoriesvar. | Studieguide Prep II, avsnitt 4 | Flow 1, Flow 2 | Hög | Grundförutsättning för hela systemmodellen. | Team ITSX26 | Bekräftad i systemöversikten. | Verified · 2026-12-14 |
| **E-002** | Evidence | IT-drift är outsourcad och Microsoft 365 används i verksamheten. | MediNova klientunderlag / A/E/U-mall | System Overview / IAM | Medel | Oklar ansvarsfördelning vid incidenter och åtkomststyrning. | Team ITSX26 | Komplettera med RACI och MediNova Fact Sheet. | Open · 2026-12-14 |
| **A-001** | Assumption | `Lab Results Service` verifierar att `patient_id` i token matchar ägaren till begärt provsvar innan data hämtas. | Systemdiagram v1 (linje utan kontrollsteg) | Flow 2 / TB-03 | Låg | Obehörig patient kan läsa andras provsvar (IDOR / Information Disclosure). | Team ITSX26 | Verifiera auktorisationslogik mot MediNova Fact Sheet / klient. | Open · 2026-12-14 |
| **A-002** | Assumption | All extern kommunikation mellan patient och API Gateway sker över krypterad HTTPS (TLS 1.2+). | Branschpraxis / avsaknad av protokolldetaljer | Flow 1, Flow 2 / TB-01 | Medel | Credentials och provsvar kan avlyssnas eller manipuleras i transit. | Team ITSX26 | Kontrollera transportkryptering och certifikathantering. | Open · 2026-12-14 |
| **A-003** | Assumption | Sessionstoken/JWT har begränsad livslängd och lagras säkert i webbläsaren (`HttpOnly`, `Secure`). | Avsaknad av token-livscykel i diagram v1 | Flow 1 / Auth Service | Låg | Stulna tokens kan återanvändas länge vid XSS eller session hijacking. | Team ITSX26 | Ta reda på token-livslängd, lagring och utloggningsflöde. | Open · 2026-12-14 |
| **U-001** | Unknown | Var och hur sker behörighetskontrollen (authorisation) mot enskild patientjournal vid hämtning av labbsvar? | Modelllucka i Flow 2 | Flow 2 / Lab Results Service | Låg | Blockerar säker slutsats kring Elevation of Privilege och Information Disclosure. | Team ITSX26 | Granska MediNova Fact Sheet och formulera klientfråga. | Open · 2026-12-14 |
| **U-002** | Unknown | Använder patientinloggningen extern e-legitimation (t.ex. BankID/OIDC) eller lokalt konto med lösenord? | Modelllucka i Flow 1 | Flow 1 / Auth Service | Låg | Avgör vilka Spoofing-scenarion och kontroller (t.ex. MFA) som är relevanta. | Team ITSX26 | Kontrollera autentiseringsmetod inför STRIDE på onsdag. | Open · 2026-12-14 |
| **U-003** | Unknown | Hur överförs laboratoriesvar från externa labb till MediNovas databas, och vilka tredjeparter har åtkomst? | Modelllucka i Systemdiagram v1 | Lab / EHR Database | Låg | Påverkar Tampering-risker, scope och regulatoriska krav (personuppgiftsbiträden). | Team ITSX26 | Kartlägg leverantörsgränssnitt i Asset Inventory. | Open · 2026-12-14 |

---

## 2. Evidenslogg

| Evidence ID | Observation | Källa / plats | Insamlad av / datum | Tillförlitlighet | Relaterade ID | Kommentar |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **E-001** | Systemet omfattar flöden för patientinloggning och visning av laboratoriesvar. | Kurs 3 Studieguide Preparation II, avsnitt 4 | Team ITSX26 · 2026-12-14 | Hög | U-001, U-002 | Utgör basen för de två valda analysflödena. |
| **E-002** | IT-drift är outsourcad och Microsoft 365 används i verksamheten. | MediNova klientunderlag / A/E/U-mall | Team ITSX26 · 2026-12-14 | Medel | A-002, U-003 | Behöver kompletteras med exakt gränsdragning mellan MediNova och driftleverantör. |

---

## 3. Antagandelogg

| Assumption ID | Antagande | Grund / relaterad evidens | Säkerhet | Konsekvens om fel | Verifieringsmetod | Ägare / status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **A-001** | `Lab Results Service` kontrollerar ägarskap (`patient_id`) för varje enskilt provsvar innan svar returneras. | E-001 + modelllucka i diagram v1 | Låg | En inloggad patient kan manipulera ID-parametrar (IDOR) och läsa andra patienters provsvar. | Granska MediNova Fact Sheet / ställ klientfråga om API-authorisation. | Team ITSX26 · Open |
| **A-002** | All trafik över publika nätverk (TB-01) skyddas med TLS. | Branschstandard (saknas i diagram v1) | Medel | Inloggningsuppgifter och hälsodata kan läsas eller ändras i klartext. | Kontrollera infrastrukturunderlag och leverantörskrav. | Team ITSX26 · Open |
| **A-003** | Tokens signeras kryptografiskt och invalideras vid utloggning eller timeout. | E-001 + avsaknad av token-detaljer | Låg | Kapade sessioner kan utnyttjas obegränsat. | Kontrollera IAM-/sessionhantering i arkitekturunderlaget. | Team ITSX26 · Open |

---

## 4. Unknowns-logg

| Unknown ID | Fråga / informationslucka | Varför svaret behövs | Prioritet | Informationsägare / källa | Deadline | Utfall / relaterad evidens |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **U-001** | Var och hur kontrolleras behörighet (authorisation) till en specifik patients laboratoriesvar? | Utan detta går det inte att avgöra om systemet skyddar mot obehörig journalåtkomst (IDOR). | **Hög** | MediNova / Systemarkitekt | 2026-12-16 | Öppen (kopplad till A-001) |
| **U-002** | Sker patientinloggning via extern e-legitimation (BankID/OIDC) eller lokala inloggningsuppgifter? | Styr vilka hot mot autentisering (Spoofing, credential stuffing) som är plausibla i STRIDE. | **Hög** | MediNova / Fact Sheet | 2026-12-16 | Öppen (kopplad till E-001) |
| **U-003** | Vilka externa labb eller leverantörer skriver data till `Lab / EHR Database`, och över vilket gränssnitt? | Behövs för att bedöma dataintegritet (Tampering) och tredjepartsberoenden. | **Medel** | MediNova / IT-leverantör | 2026-12-17 | Öppen (kopplad till E-002) |
