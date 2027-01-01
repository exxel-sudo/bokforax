# BokföraX

**Bokföring för svenska enskilda firmor, aktiebolag, handels- och kommanditbolag och föreningar** — webbplats:
**[bokforax.se](https://bokforax.se)** — byggd efter svenska regler: bokföringslagen, moms med alla rutor, SIE 4 och
filerna till Skatteverket.

> **Gratis och gjort på fritiden.** BokföraX är gratis att använda i den egna verksamheten, och för redovisningsbyråer
> även för kundernas bokföring. Programmet görs av en person på fritiden: det finns ingen support, och felrättningar och
> nya funktioner kan ta tid. Berätta gärna vad som fungerar och vad som kan bli bättre — se
> [Synpunkter och felrapporter](#synpunkter-och-felrapporter). Programmets källkod är inte publik.

![Hem](bilder/hem.png)

## Vad BokföraX gör

- **En inkorg för allt** — kvitton, kontoutdrag och rapporter hamnar i Inkorgen med ett färdigt förslag. Du godkänner
  med **Enter**, ändrar med **F2**. Regler lär sig av dina val.
- **Riktig bokföring** — verifikationer i serier, rättelser i stället för radering, låsta perioder, revisionslogg,
  huvudbok och kontoplan (BAS).
- **Moms** — momsdeklarationen med alla rutor, periodisk sammanställning, omvänd moms, OSS, och filen till
  Skatteverket.
- **Fakturor** — kundfakturor med egen logotyp, kreditfakturor, anstånd och betalningsplan, en egen sida där kunden ser
  sina fakturor, leverantörsfakturor och betalningar.
- **Affiliate och e-handel** — Amazon Associates (utbetalningar per marknadsplats, valutakurser från Riksbanken) och
  import från Shopify, Stripe och PayPal.
- **Deklaration och bokslut** — NE, INK2, INK3 och INK4 med SRU-filer, K10, bokslut med periodiseringsfond och
  överavskrivningar, årsredovisning enligt K2 eller K3 (även för BRF och stiftelse), koncernredovisning och SIE 4-export
  till din revisor.
- **Lön** — Skatteverkets skattetabeller, arbetsgivardeklaration (AGI), semester, sjuklön, förmåner, traktamente,
  kollektivavtal och lönebesked.
- **Automatisering** — bankavstämning, OCR-nummer och avprickning av betalningar, betalfil till banken, påminnelser,
  återkommande fakturor, offerter och order, lager, budget, e-postinkorg för kvitton, och rapporter från Klarna,
  Zettle, SumUp, Swish, Etsy och WooCommerce.
- **Alla bolagsformer** — enskild firma, handels- och kommanditbolag, aktiebolag, ekonomisk och ideell förening.
- **Säkerhetskopior** — dagliga kopior som kontrolleras och kan krypteras, och återställning med ett klick.
- **Flera bolag och datorer** (från 5.0) — byt mellan bolagen med ett klick, dela bokföringen mellan datorerna på
  kontoret utan server, och arbeta vidare med kvitton och tidrader när servern inte svarar.
- **Nå bokföringen via webben** (från 5.7.0) — öppna bokföringen i en webbläsare med lösenord och engångskod. Avstängt
  tills du slår på det, och din egen dator eller server är servern: ingenting går via BokföraX.

| | |
|---|---|
| ![Inkorg](bilder/inkorg.png) | ![Verifikationer](bilder/verifikationer.png) |
| ![Moms](bilder/moms.png) | ![Affiliate](bilder/affiliate.png) |
| ![Kundfakturor](bilder/kundfakturor.png) | ![Mörkt tema](bilder/hem-morkt.png) |

## Dina uppgifter stannar hos dig

Bokföringen sparas **på din egen dator**. Ingenting skickas till BokföraX:s utvecklare — inga konton, ingen molntjänst,
ingen spårning. Det enda programmet hämtar på egen hand från nätet är valutakurser (Riksbanken/ECB). Allt annat sker bara
om du själv slår på det eller klickar. Ta gärna säkerhetskopior
till ett USB-minne under **Inställningar → Säkerhetskopiering**.
Hela integritetspolicyn: [INTEGRITET.md](INTEGRITET.md).

## Kan jag lita på programmet?

Källkoden är inte publik, så här är det du behöver veta — och hur du själv kan kontrollera det.

**Vad BokföraX gör med nätet.** På egen hand kontaktar programmet bara två adresser: **Riksbanken** (`api.riksbank.se`) och
**Europeiska centralbanken** (`data-api.ecb.europa.eu`) för valutakurser. Det finns ingen inloggning, inget konto, ingen
statistik och ingen spårning.

Det här sker bara om **du själv** slår på det:

- **E-post:** fakturor skickas med **din** e-post, och kvitton hämtas från **din** e-postinkorg.
- **Försäljning och betalningar:** Shopify, WooCommerce, Stripe, PayPal, Zettle och SumUp hämtas med **din egen** nyckel.
- **E-faktura via Peppol:** skickas och hämtas genom **ditt eget** konto hos en operatör (Qvalia eller e-invoice.be).
- **Egen server, flera datorer och webben:** bokföringen delas mellan **dina** egna datorer, telefoner och webbläsare.
- **Webhooks och API:** skickar det du väljer till adresser **du** anger.
- **Nya versioner:** programmet tittar en gång om dagen på GitHubs offentliga sida (finns inte i butiksversionerna).
- **AI-assistenten:** Claude från Anthropic eller ChatGPT från OpenAI med **din egen** API-nyckel, eller AI på datorn (Apple
  Intelligence på Mac eller en lokal modell), som inte skickar något.

Och det här hämtas bara när du **klickar**: företagsuppgifter från Bolagsverket (med din egen nyckel), kontroll av momsnummer
i EU:s register VIES, nya skattetabeller från Skatteverket, branschsiffror från SCB och FN:s sanktionslista. Vad som skickas
i varje fall står i [INTEGRITET.md](INTEGRITET.md).

*Kontrollera själv:* koppla bort datorn från internet — BokföraX fungerar fullt ut, bara utan nya valutakurser.

**Var dina uppgifter ligger.** Allt sparas på din dator i `%AppData%\BokforaX` (Microsoft Store-versionen från 5.6.0 i
`%USERPROFILE%\BokforaX`, på Mac i `~/Library/Application Support/BokforaX`).
Säkerhetskopiorna hamnar i samma mapp, och du kan välja en extra plats, till exempel ett USB-minne. Med **Molnbackup**
(från 4.9.0) sparas också daterade, krypterade kopior i din egen Dropbox, Google Drive, OneDrive eller iCloud — själva
bokföringen ligger kvar på datorn. Avinstallerar du programmet ligger bokföringen kvar.

**Skannad efter virus.** Varje installationsfil skannas med Microsoft Defender innan den läggs upp här (5.26.0: inga
fynd). 4.2.0 kontrollerades också på VirusTotal (51 av 52 rena, ett maskininlärningsfalsklarm — se nedan).

**Säkerhetsgranskad.** Hela koden har granskats i flera omgångar med AI-verktyg, senast i december 2026. Säkerheten
(inloggningar, filer, nätverk) har också granskats för sig. De allvarliga säkerhetsbrister som hittades är rättade. Inget
utomstående säkerhetsföretag har granskat programmet. Hittar du en brist: rapportera privat enligt [SECURITY.md](SECURITY.md).

**Testat.** Varje version testas automatiskt med över 14 000 tester (moms, bokföring, SIE, filer, säkerhet) innan den
släpps, och startas på riktigt innan installationsfilen byggs.

**Så provas BokföraX.** Påhittade företag körs genom hela året, från första fakturan till bokslutet, och siffrorna jämförs med ett
facit som räknats fram för sig ur reglerna. Proven görs med hjälp av AI-verktyg. Hittas ett fel rättas det, och rättningen
står i versionshistoriken.

**Vem står bakom.** BokföraX utvecklas av en privatperson i Sverige, Nader, som själv använder programmet för sin
bokföring. Frågor och synpunkter tas emot under [Issues](../../issues).

## Bra att veta innan du installerar

**"Windows skyddade datorn"** — installationsfilen på GitHub är inte kodsignerad. Därför känner Windows inte igen
utgivaren och varnar. Klicka **Mer info → Kör ändå**, eller installera från **Microsoft Store** (se *Installera*), där
varningen inte visas.

**Är filen säker?** Det är förståeligt att vara försiktig med en .exe-fil från nätet. Så här kan du kontrollera den:

- **Antivirus:** installationsfilen för 5.26.0 är skannad med Microsoft Defender (virusdefinitioner 1.469.70.0) utan
  fynd. Du kan själv högerklicka på filen → **Skanna med Microsoft Defender**.
- **VirusTotal** (ett 50-tal antivirusprogram på en gång): **51 av 52 hittar ingenting** —
  [se resultatet för 4.2.0](https://www.virustotal.com/gui/file/f5d04367fe20d6c4db36db44d3642eabdf22b3724f14cd68e2bab76f5f8ca04e). Ett enda program (Trapmine) ger en
  maskininlärningsgissning, *"Malicious.moderate.ml.score"* — ingen känd virussignatur, utan en gissning utifrån hur
  filen är byggd. Sådana falsklarm är vanliga för nya installationsprogram som inte är kodsignerade ännu.
  VirusTotal körde också filen i en provmiljö (CAPE Sandbox): **inga misstänkta beteenden och ingen nätverkstrafik** —
  den packar bara upp sina egna installationsfiler. De 100 programfiler som ingår (bland annat Microsofts .NET-filer)
  har 0 träffar. Utvecklarens kommentar om filen finns under
  [Community på VirusTotal](https://www.virustotal.com/gui/file/f5d04367fe20d6c4db36db44d3642eabdf22b3724f14cd68e2bab76f5f8ca04e/community).
- **Att filen är oförändrad:** kör i PowerShell `Get-FileHash .\BokforaX-Setup-5.26.0.exe` — svaret ska vara
  `88BBD7000B828A2CB59BF9169EDE21F27F05AFF9D4A23717BB04DE418568D2C5` (står också under Releases).
- **Hämta bara härifrån.** BokföraX sprids inte någon annanstans.

**Prova först med ett exempelföretag.** **Hjälp → Prova med exempelföretag…** öppnar det påhittade företaget
*Nordljus Digital* i ett eget fönster. Exemplet ligger i en egen mapp och påverkar aldrig din riktiga bokföring.

## Installera

### Från Microsoft Store (rekommenderas)

**[BokföraX i Microsoft Store](https://apps.microsoft.com/detail/9PD1DB9QQFGM)**: klicka **Hämta**, så installeras
BokföraX och uppdateras sedan av sig själv. Ingen varning från Windows, eftersom Microsoft har kontrollerat och signerat
programmet.

### Från GitHub

1. Gå till **[Releases](../../releases/latest)** och ladda ner `BokforaX-Setup-<version>.exe`.
2. Kör filen. Visar Windows **"Windows skyddade datorn"**: klicka **Mer info → Kör ändå** (se ovan).
3. Följ installationen. Första gången frågar en kort guide vad som gäller för dig (enskild firma eller aktiebolag,
   moms, vad du gör).

Installera bara på ett av sätten. Store-versionen och GitHub-versionen är samma program.

### Rättningar kommer först här på GitHub

När ett fel rättas läggs den nya versionen upp här på GitHub samma dag – installationsfilen för Windows och .dmg-filen för
Mac. Microsoft Store och Apples App Store måste granska och godkänna varje ny version innan den kommer ut där, och det brukar
ta från någon dag upp till en vecka. Samma rättning kommer alltså till Store-versionerna, men några dagar senare.

- **Vill du alltid ha rättningarna direkt:** installera från GitHub. Så får du veta när en ny version finns:
  - i programmet: **Hjälp → Sök efter uppdateringar…**, eller slå på **Sök efter nya versioner automatiskt** under
    **Inställningar → Utseende** (av från början; BokföraX tittar då en gång om dagen på GitHubs offentliga sida om senaste
    versionen och skickar inga uppgifter om dig eller bokföringen), eller
  - på GitHub: **Watch → Custom → Releases** överst på den här sidan, så mejlar GitHub när en ny version kommer.

  Installera sedan den nya filen ovanpå den gamla – bokföringen ligger kvar.
- **Har du Store-versionen:** den uppdateras av sig själv när Microsoft har godkänt versionen. Installera inte GitHub-versionen
  ovanpå den – de två versionerna sparar bokföringen på olika ställen.
- **Vilken version du har** står längst ned till höger i programmet. Vad som är rättat i varje version står under
  **[Releases](../../releases)**.

**Krav:** Windows 10 eller 11 (64-bitars). Inget annat behöver installeras.

### På Mac (från 5.6.0)

1. Gå till **[Releases](../../releases/latest)** och ladda ner `BokforaX-<version>-mac.dmg`.
2. Öppna filen och dra **BokföraX** till **Program**. Appen är signerad och notariserad av Apple, så macOS öppnar den
   utan varning.
3. Har du bokföringen i Windows: **Arkiv → Flytta bokföringen från en annan dator** i Mac-appen.

**Krav:** macOS 14 eller senare, Apple Silicon eller Intel. Appen finns också i **[Mac App Store](https://apps.apple.com/se/app/id6826922405)**.

### iPhone-appen

**[BokföraX i App Store](https://apps.apple.com/se/app/bokf%C3%B6rax/id6818613018)**: fota kvitton, se översikten och
godkänn i mobilen. Appen kopplas till BokföraX på din dator (eller till en egen BokföraX-server) med en engångskod
under **Inställningar → Mobilkoppling** i Windows- eller Mac-programmet. Från version 1.15 kan ett litet företag också
bokföra direkt i telefonen, utan dator. Vill du bara titta först: tryck **Prova med demodata**
i appen, så visas ett påhittat företag utan koppling. **Krav:** iPhone med iOS 18 eller senare.

### Flyttar du från ett annat program?

Jämför resultat- och balansrapporten i BokföraX med rapporterna från ditt gamla program innan du bokför vidare. De ska visa
samma siffror. Behåll det gamla programmet tills du har kontrollerat det. Hittar du en skillnad får du gärna skriva till oss.

## Synpunkter och felrapporter

Allt är välkommet — fel, konstiga siffror, otydliga texter och idéer.

1. Öppna **[Issues](../../issues)** → **New issue**.
2. Välj **Felrapport** eller **Förslag** och fyll i fälten.

Skriv versionen (**Hjälp → Om BokföraX**) och hur felet går att upprepa. **Bifoga aldrig riktig bokföring, riktiga
kvitton, personnummer eller kontonummer** — använd påhittade uppgifter. Mer i
[FEEDBACK.md](FEEDBACK.md). En **säkerhetsbrist** rapporteras privat enligt [SECURITY.md](SECURITY.md).

## Licens

BokföraX är gratis att använda — även för din riktiga bokföring i din egen verksamhet — men får **inte säljas, hyras ut
eller spridas vidare**. Hämta alltid programmet härifrån. Villkoren på vanlig svenska: [LICENS.md](LICENS.md); det är
licenstexten i [LICENSE](LICENSE) (PolyForm Internal Use 1.0.0 med ett tillägg för redovisningsbyråer) som gäller.

**Redovisningsbyråer**, redovisningskonsulter och revisorer får använda BokföraX gratis för sina kunders bokföring, även
när de tar betalt av kunderna för sitt arbete. Byråvyn ingår i programmet; det finns ingen separat byrålösning och inget
att köpa. Programmet får inte säljas, hyras ut eller erbjudas som en tjänst åt andra än byråns egna kunder.

**Gjort på fritiden, utan ansvar.** BokföraX görs gratis av en person på fritiden. Det finns ingen support, och
felrättningar och nya funktioner görs när det finns tid — det kan ta tid, och det finns inga löften om när eller om.
Programmet levereras i befintligt skick, utan garantier och utan ansvar för fel eller följderna av dem, så långt lagen
tillåter. Ansvaret för bokföringen och deklarationerna är alltid ditt (och för en byrå byråns) — kontrollera siffrorna
innan du skickar något till Skatteverket.

BokföraX hette tidigare BokföraPro (till och med version 4.1).
