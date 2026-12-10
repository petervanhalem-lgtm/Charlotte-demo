# BEHEERDERSHANDLEIDING & SYSTEEMDOCUMENTATIE
## Productie Reizen & Digitaal Roadbook (v18)

Dit document bevat de complete beheerdershandleiding en operationele documentatie voor het **Productie Reizen & Digitaal Roadbook (v18)**. Bewaar deze handleiding in de beheerdersmap bij de Ontwikkelaarsmaster (`v18_FullEngine`) voor onderhoud, beheer en overdracht.

---

### 1. Systeemstructuur & Bestandsbeheer

| Bestand | Doelgroep | Kenmerken & Beveiliging |
| :--- | :--- | :--- |
| `Master_Productie_Ontwikkelaar_v18_FullEngine.xlsx` | Beheerder & Ontwikkelaars | Volledig ontgrendeld, alle formules bewerkbaar, backend-tabs (`System_Config`, `Landen_Lookup`) zichtbaar, inclusief 5-Hub engine. |
| `Productie_Reizen_Sjabloon_v18.xlsx` | Producers & Redactie | Formules geblokkeerd via *Data Validation Traps*, backend-tabs verborgen, voorzien van primair `🚨 START HIER` instructiescherm. |

---

### 2. Eenmalige Beheerders-Setup (Google Cloud)

Om te zorgen dat alle projectkopieën van producers zonder technische handelingen werken, richt de beheerder de master als volgt in:

1. **Google Sheet Aanmaken:** Upload `Productie_Reizen_Sjabloon_v18.xlsx` naar Google Drive en kies **Bestand ➔ Opslaan als Google Spreadsheets**.
2. **Apps Script Koppelen:** Ga naar **Extensies ➔ Apps Script**. Plak de nieuwste `Code.gs` (v15.3 Centrale Architectuur) in de editor en voeg het `Index.html` bestand toe.
3. **Web App Implementeren:** Klik op **Implementeren ➔ Nieuwe implementatie**:
   * **Type:** *Web-app*
   * **Uitvoeren als:** *Mij (Jouw account)*
   * **Wie heeft toegang:** *Iedereen*
4. **Master-URL Verankeren:** Kopieer de gegenereerde Web-app URL, plak deze op regel 6 van `Code.gs` (`const MASTER_WEB_APP_URL = "https://...";`) en sla het script op.
5. **Rechten Instellen:** Deel dit Master-bestand in Google Drive met collega's met de rechten **Lezer (Viewer)**.

---

### 3. Operationele Workflow (Producer & Redactie)

**Stap 1: Kopie Aanmaken**
* De producer opent het sjabloon in Drive en kiest **Bestand ➔ Een kopie maken**.
* **Cruciaal:** De kopie moet worden opgeslagen in de **Gedeelde Drive (Shared Drive)** van de redactie, zodat het beheerderaccount toegang heeft tot de data.

**Stap 2: Invoeren & Genereren**
* Vul op het `Invoerscherm` het onderwerp (`B2`), de startdatum (`C18`), en de overige reisgegevens in op de logistieke tabbladen.
* Klik bovenin het menu op **`🚀 Web App` ➔ `📱 Genereer Link & QR-code`**.

**Stap 3: Delen met Crew**
* Cel `B36` bevat de unieke web-app URL.
* Cel `E36` toont direct de scannbare QR-code (ook zichtbaar op het tabblad *Reisdocument*).

---

### 4. Foutopsporing & Beheerders-Audit

> **Eerste keer klikken (Autorisatie):**
> Bei de allereerste keer klikken op de menuknop vraagt Google om toestemming. Instructie voor producenten: *Klik op 'Doorgaan' ➔ Kies account ➔ 'Geavanceerd' ➔ 'Ga naar [Project] (onveilig)' ➔ 'Toestaan'*.

* **Probleem: "Geen toegang tot document" op de telefoon van de crew.**
  * *Oorzaak:* De producer heeft de kopie in zijn/haar privé Google Drive opgeslagen.
  * *Oplossing:* Verplaats de projectkopie naar de Gedeelde Drive van de organisatie.
* **Probleem: Formule of QR-code per ongeluk gewist.**
  * *Oplossing:* Klik opnieuw in het menu op **`🚀 Web App` ➔ `📱 Genereer Link & QR-code`**. Het script injecteert de URL en de QR-code formule automatisch opnieuw in cel `B36` en `E36`.
* **Auteursrecht & Credits:**
  * Cel `A2` op het tabblad *Reisdocument (Print_Mail)* bevat de vermelding `Documentontwerp: Peter van Halem`. Deze cel is voorzien van keiharde datavalidatie en kan niet worden overschreven.
