<!--I kravspecifikationen beskriver du din applikations olika krav.-->

## 1. Funktionella krav

<!--Om du har ett behov av att skriva något eller några krav mer i ett sammanhang till exempel som användningsfall (use cases) kan det vara klumpigt att göra det i form av ”issues”. Om du vill kan du i så fall lägga in ett eller flera funktionella krav i kravspecifikationen. Delar av ditt krav kan då länkas till respektive issue i din backlog.-->

### 1. Registrering

1. Användare som är 18 år eller äldre ska kunna registrera sig med email och lösenord. Efter en lyckad registrering ska användaren bli redirected till inloggningssidan
2. Användare som är under 18 år ska inte kunna registrera sig
3. En och samma email address ska inte kunna vara kopplad till två konton
4. Det ska inte gå att registrera sig om något av födelsedatum, användarnamn eller lösenord saknas
5. Vid misslyckad registrering ska användaren stanna kvar på registreringssidan
6. Lösenord ska inte kunna läsas tillbaka efter registrering

### 2. Inloggning

1. En registrerad användare som fyller i korrekt email och lösenord ska kunna logga in i applikationen
2. En användare som fyllt i felaktigt lösenord eller email address som inte finns registrerad, altrnativt missat att fylla i något av fälten ska inte kunna logga in i applikationen
3. En icke-autentiserad användare som försöker komma åt home-vyn ska bli redirectad till inloggningssidan

### 3. Tokenhantering

1. Access token ska gälla två timmar.
2. Refresh token ska gälla två dygn.
3. Återanvändning av refresh-token är inte tillåten och tokenrotation samt token chaining ska användas som säkerhetsmkanismer
4. För att minska antal anrop ska kontroll av återstående tid och nödvändig refresh av access token ske i frontend före anrop till data-server

### 4. Livsmedelsdata

1. Applikationen ska komma förprogrammed med livsmedelsdata
2. Livsmedelsdata ska innehålla information om:
   * kcal per 100g
   * g protein per 100g
   * g kolhydrater per 100g
   * g socker per 100g
   * g fett per 100g
   * g mättat fett per 100g
   * g salt per 100g
   * g fiber per 100g

     Samt unik identifierare, och namn. Livsmedel kan optionellt också innehålla varumärke samt representativ bild
3. Applikationen ska innehålla livsmedel som saknar fullständig data. Dessa ska ej gå att använda innan saknad information har kompletteras. En autentiserad användare ska kunna komplettera saknad data, som då kommer att sparas för framtida användning av samtliga användare.
4. En användare ska kunna spara portionsstorlek av en matvara i gram och nästa gång kunna välja mellan gram och portion i dropdown listan för enhet. Portionsstorlek ska sparas individuellt per användare och olika användare ska kunna definiera olika portionsstorlek för en och samma matvara.
5. Extra: Livsmedelsdata ska även innehålla information om innehåll av vitaminer och mineraler per 100g
6. Användaren ska även kunna skapa kombinerade matvaror utifrån de befintliga

### 5. Individuellt schema

1. En inloggad användare ska kunna fylla i sina uppgifter och målvikt i ett formulär och automatiskt få beräknad rekommendation på kcal per dag samt ett estimerat datum för när målvikten kommer nås om schemat efterföljs
2. En användare ska kunna uppdatera sin data, t ex vikt, och då får uppdaterad rekommendation på kcal och uppskattad target-date
3. Formuläret för beräkning av schemat ska inte kunna skickas iväg till server om inte alla fält är ifyllda
4. En användare som inte fyllt i formuläret ska bli uppmanad att göra så via meddelande som visas på skärmen
5. Användaren ska bli påmind om att uppdatera sin vikt i formuläret dagligen, via meddelande som visas på skärmen samt via symbol vid profil-ikonen i navigationsbaren
6. Historik över vikt, lägd och ålder ska sparas för att användaren ska kunna följa sin utveckling
7. Rekommenderat intag av olika näringsämnen i gram per dag baserat på de indivduella förutsättningarna

### 6. Måltidslog

1. Inloggade användare ska kunna se en översikt över sina egna måltider på specifikt datum
2. Måltidsloggen ska innehålla 6 måltider: frukost, snack, lunch, snack, middag, snack
3. Översikten ska innehålla totalt antal kcal i respektive måltid samt totalt kcal för dagen
4. Användare med personligt schema ska i denna översikt se rekommenderat kcal per dag samt rekommenderat kcal för de måltider som ännu inte innehåller några matvaror
5. Om en användare har använt marvaror från listan tidigare ska dessa presenteras högst upp i den initiala matvarulistan.
6. Inlagda måltider ska sparas som mallar och kunna återanvändas

### 7. Lägga till matvara i måltid

1. Användare ska kunna välja en matvara ur en lista och lägga till den i (egen) måltid med vald vikt och enhet (minst gram)
2. Användare ska kunna göra fritext sökning i listan och få förslag där söksträngen är en delsträng i namn eller varumärke
3. Användaren ska presenterats med 7 förslag åt gången och kan klicka på en knapp för att ladda in ytterligare 7 förslag
4. Kcal för måltiden samt för dagen ska dynamiskt uppdateras efter att matvaran blivit tillagd
5. Användaren ska kunna lägga till flera instanser av samma matvara, med samma eller olika vikter

### 8. Ta bort livsmedel ur en måltid

1. Användare ska kunna ta bort en tillagd matvara från en (egen) måltid
2. Efter att matvaran tagits bort från måltiden ska kcal för måltiden respektive för dagen dynamiskt uppdateras

### 9. Ändra vikt tillagt livsmedel

1. Användare ska kunna justera vikt för en tillagd matvara (i egen matlogg) i efterhand
2. Kcal för måltiden samt för dagen ska dynamiskt justeras efter att mängden av matvaran blivit ändrad

### 10. Radera konto

1. En inloggad användare ska kunna radera sitt konto genom att fylla i giltig email och lösenord
2. En användare som fyllt i ogiltig email eller lösenord kan inte radera sitt konto
3. Att användaren raderar sitt konto innebär i praktiken att:
   * Alla måltider som användaren har skapat raderas
   * All personlig data som har registrerats på data-server raderas
   * Användarens konto raderas på auth-server
   * Samtliga aktiva refresh-tokens som användaren har på auth-server avaktiveras så att inga nya access tokens kan genereras från dessa

### 11. Logga ut

1. En användare ska kunna logga ut från applikationen. Vid utloggning ska användren blir redirectad till ingloggningssidan
2. När användaren loggar ut raderas access/refresh token från local storage, och refresh-token för nuvarande session avaktiveras i auth-server.

### 12. Statistik och visuell presentation

Användare ska bli presenterade med statisk över:

1. Intag av de olika näringsämnena per gram för vald dag
2. Användare med kostschema ska kunna se punkt 1 i förhållande till de rekommenderade mängderna
3. Diagram över intag av olika näringsämnen för vald dag
4. Användare med individuellt schema ska kunna se diagram över sin historiska viktutveckling
5. Användare med individuellt schema ska få feedback kring intag av mineraler och vitaminer och tips på relevanta kosttillskott
6. Appen kommer att följa användarens framsteg och dela ut badges vid uppnådda mål eller milstolpar

### 13. Badges

1. Användaren ska belönas med badges för framsteg (tex hållit sig till rek kcal x dagar i sträck, öppnat appen x- dagar i sträck, x-dagar utan socker osv)

### 14. Återställning lösenord

1. Användaren ska kunna få återställningslänk via email vid glömt lösenord

| Krav | Status | Kommentar |
|------|--------|-----------|
| 1.1.1 | Implementerat |  |
| 1.1.2 | Implementerat |  |
| 1.1.3 | Implementerat |  |
| 1.1.4 | Implementerat |  |
| 1.1.5 | Implementerat |  |
| 1.1.6 | Implementerat |  |
| 1.2.1 | Implementerat |  |
| 1.2.2 | Implementerat |  |
| 1.2.3 | Implementerat |  |
| 1.3.1 | Implementerat |  |
| 1.3.2 | Implementerat |  |
| 1.3.3 | Implementerat |  |
| 1.3.4 | Implementerat |  |
| 1.4.1 | Implementerat |  |
| 1.4.2 | Implementerat |  |
| 1.4.3 | Ej implementereat | pga tidsbrist. Icke-komplett data finns i jsonl format under data-server/data/excluded.jsonl |
| 1.4.4 | Ej implementerat | pga tidsbrist |
| 1.4.5 | Ej implementerat | fick ej tag i datat |
| 1.4.6 | Ej implementerat | tidsbrist |
| 1.5.1 | Implementerat |  |
| 1.5.2 | Implementerat |  |
| 1.5.3 | Implementerat |  |
| 1.5.4 | Implementerat |  |
| 1.5.5 | Implementerat |  |
| 1.5.6 | Implementerat |  |
| 1.6.1 | Implementerat |  |
| 1.6.2 | Implementerat |  |
| 1.6.3 | Implementerat |  |
| 1.6.4 | Implementerat |  |
| 1.6.5 | Ej implementerat | pga tidsbrist |
| 1.6.6 | Ej implementerat | pga tidsbrist |
| 1.7.1 | Implementerat |  |
| 1.7.2 | Implementerat |  |
| 1.7.3 | Implementerat |  |
| 1.7.4 | Implementerat |  |
| 1.7.5 | Implementerat |  |
| 1.8.1 | Implementerat |  |
| 1.8.2 | Implementerat |  |
| 1.9.1 | Implementerat |  |
| 1.9.2 | Implementerat |  |
| 1.10.1 | Implementerat |  |
| 1.10.2 | Implementerat |  |
| 1.10.3 | Implementerat |  |
| 1.11.1 | Implementerat |  |
| 1.11.2 | Implementerat |  |
| 1.12.1 | Implementerat |  |
| 1.12.2 | Implementerat |  |
| 1.12.3 | Implementerat |  |
| 1.12.4 | Implementerat |  |
| 1.12.5 | Ej implementerat | eftersom inte fick tag i det livsmedelsdatat |
| 1.12.6 | Ej implementerat |pga tidsbrist |
| 1.13.1 | Ej implementerat | pga tidsbrist |
| 1.14.1 | Ej implementerat | kravet tillkom sent + tidsbrist |
|  |  |  |
|  |  |  |
|  |  |  |

## 2. Ickefunktionella produktkrav (non-functional product requirements)

<!--Definiera de kvalitetskrav som finns i din applikation. Kvalitetskrav genomsyra ofta hela utvecklingen och påverkar systemet som en helhet. Det går därför oftast inte att hantera dem som ett enskilt ”issue”. Glöm inte bort att fundera över testbarhet när det gäller dina kvalitetskrav. Det kan också finnas en poäng i att ytterligare analysera ev. olika typer av användare i systemet.-->

1. För att bevara användarnas integritet ska datat lagras och hanteras på ett sätt som minimerar risken att koppla måltidsdata till en specifik person vid eventuell dataintrång.
2. Eftersom appen är tänkt att användas från portabla enheter ska den inte förbruka mer data än nödvändigt för sin funktionalitet. Detta innebär att appen ska optimeras för att minimera dataöverföring.
3. Appens användargränssnittet ska vara optimerad för enheter i storlek mobiltelefon/surfplatta.
4. För att appen ska upplevas som snabb av slutanvändare får inte landningstiden av innehåll överstiga 1,5 sekunder.
5. Testbarhet: För att systemet ska vara enkelt att underhålla och vidareutveckla, samt för kvalitetssäkring, ska det ha minst 90 % kodtäckning med enhetstester, kompletterat med tillräckligt många end-to-end tester för att säkerställa att helheten fungerar som den ska vid "normal" användning.
6. Appen ska passera Google lighthouse accessibility-check med 100% (tillräckligt kontrast mellan text och bakgrund, "rätt" ordning på element osv)

| Krav | Status | Kommentar |
|------|--------|-----------|
| 2.1 | Implementerat | I samma databas som innehåller måltidshistorik sparas ålder, kön, längd, vikt - information som inte kan identifiera en specifik person |
| 2.2 | Delvis implementerat | Kan optimeras ytterligare med lazy loading samt cachning på frontend sidan samt implementation av graphQL endpoint på dataserver. |
| 2.3 | Implementerat | Applikationen är designad enligt mobile first för att se bäst ut upp till surfplatta-storlek |
| 2.4 | Implementerat | Enligt browser developer tools är varaktigheten som max för inladdning av resurs 140 ms (fritext sökning på matvaror) |
| 2.5 | Delvis implementerat | Koden har hög testbarhet, men har i dagsläget inte 100% kodtäckning pga tidsbegränsning. Testmiljö är uppsatt och integrerad i gitlab ci, vilket gör att nya tester enkelt kan läggas till, både enhetsterster och e2e |
| 2.6 | Implementerat | Appen har OK score i Google lighthouse, de synpunkter som finns är pga felaktig användning av ARIA-labels som kommer från Primevue komponenter |

## 3. Organisationskrav (non-functional organizational requirements)

<!--Krav kring hur du ska arbeta och hur utvecklingen ska ske. Exempel på krav kan vara programspråk, utvecklingsmiljö, och/eller vilka plattformar systemet ska köras/levereras på.-->

1. Frontend kommer att implementeras i Vue
2. Backend kommer att vara uppdelad på två servrar. Båda servarna kommer att vara i Express
3. Servrarna kommer ha varsin MongoDB-databas, och Mongoose kommer att användas för objektmodellering för att integrera databasen i applikationen
4. Enhetstester samt scenario-tester på backend sidan kommer att genomföras i Chai med Sinon för mockning och C8 för att räkna ut kodtäckning
5. På frontendsidan kommer komponenttseter att göras med Vues inbyggda testverktyg
6. End-to-end tester kommer av hela systemet kommer att genomföras med Cypress
7. Styling av frontend kommer att göras antingen i vanilla CSS eller med hjälp av Tailwind ramverket
8. Trafik mellan användare och servrar ska endast ske via https trafik.
9. Applikationen ska vara en PWA

| Krav | Status | Kommentar |
|------|--------|-----------|
| 3.1 | OK |  |
| 3.2 | OK |  |
| 3.3 | OK |  |
| 3.4 | OK |  |
| 3.5 | OK |  |
| 3.6 | OK |  |
| 3.7 | OK | Initialt Tailwind, men i efterhand har arbete påbörjats med att konvertera till vanilla CSS för att få mer "clean" separation mellan html kod och styling, öka läsbarhet, samt för att få tydligare selektorer för att underlätta komponent- och e2e testning |
| 3.8 | OK |  |
| 3.9 | OK\* | \*Är installerbar i Chrome, Edge och Safari. Går ej att installera via Firefox |

### 3.1 Versionshantering

<!--Beskriv din versionshanteringsstrategi och om, och i så fall vilket arbetsflöde du tänker använda.-->

För att säkerställa att jag har en fungerande produkt att visa upp kommer jag att implementera features en i taget, parallellt i backend och frontend. Jag kommer att följa ett standardiserat versionshanteringsmönster: Om jag upptäcker och åtgärdar en bugg efter att ha versionsmarkerat koden, kommer jag att höja den sista siffran i versionsnumret med 1. Efter varje implementering av en ny feature kommer jag att höja den mellersta siffran i versionsnumret. Om jag efter versionsmarkering beslutar att ändra något av de publika gränssnitten så att bakåtkompatibilitet försvinner (dvs. till exempel om jag tar bort ett fält som returneras från en Rest API endpoint, men däremot inte om jag lägger till ett extrafält), höjer jag den första siffran.

| Krav | Status | Kommentar |
|------|--------|-----------|
| 3.1 | N/A | Versionshanteringen har fått prioriteras bort och kommer att påbörjas i samband med att projektet flyttas till Open Source repo på Github |

### 3.2 Kodstandard

<!--Beskriv vilken kodstandard du tänker använda och dokumentera vilka avsteg du kommer att göra från denna.-->

1. För Express applikationerna kommer Linnéuniversitetes kodstandard [beskriven här](https://gitlab.lnu.se/instructions/templates/coding-conventions/javascript) att följas med eslint för lintning.
2. För Vue applikationen kommer eslint att användas men tillsammans med prettier, och den föreslagna kodstandarden som kommer med initieringen av ny Vue app

| Krav | Status | Kommentar |
|------|--------|-----------|
| 3.2.1 | Implementerat |  |
| 3.2.2 | Implementerat |  |

### 3.3 Koddokumentation

<!--Beskriv hur du kommer att arbeta med dokumentation av din kod och om detta kommer att generera någon extern dokumentation av din applikation (exempelvis API-dokumentation).-->

1. Det ska innas dokumentation över API-endpoints på auth-servern och data-servern
2. Funktioner, metoder och klasser ska vara dokumenterade direkt i koden med hjälp av JSDoc. Mer komplexa koddelar ska innehålla extra "inline"-kommentarer.
3. Kompletterande diagram om behov finns och i mån av tid. Ett exempel på detta är ett high-level diagram för hur hela systemet hänger ihop, som redan finns i README för detta repo, samt ett detaljerat klassdiagram för auth-servern som också den redan finns i README för auth-server repot.

| Krav | Status | Kommentar |
|------|--------|-----------|
| 3.3.1 | Implementerat | Endpoint-förteckning för data-server är implementerat med swagger på api/v1/docs/. Endpoint förteckning för auth-server finns i README filen för auth-repot |
| 3.3.2 | Implementerat |  |
| 3.3.3 | Delvis implementerat | I detta repo finns ett high level diagram för den övergripande strukturen av hela systemet. Klassdiagram för auth-server respektive data-server finns i README för respektive repo. Draft på klassdiagram för web-server har påbörjats, men ej slutförts pga tidsbegräsning |

## 4. Externa krav (non-functional external requirements)

### 4.1 Etiska krav

<!--Vilka eventuella etiska förhållningsregler och krav har din applikation? Är det moraliskt försvarbart att skapa den applikation du tänker dig skapa? Finns det någon individ som kan komma till skada fysiskt eller känslomässigt av din applikation? Vad kan hända om applikationen brister i funktion eller säkerhet? Finns det miljö eller samhälleliga aspekter som bör beaktas?-->

Applikationen är inte safety-critical, men det finns ett par scenarion där den skulle kunna medföra skada:

1. Intrång i databasen och känsliga uppgifter om enskilda användares matvanor "läcker ut". Den risken kommer att minskas genom att data som kan identifiera användare (e-postadress och födelsedatum) kommer att lagras på en separat server med egen databas. Det skulle krävas ett lyckat intrång i båda databaserna för att kunna koppla enskild person med data. Om intrång görs på enbart data-servern kommer man endast få tag på anonymiserad data.
2. Negativ påverkan på personer som redan lider av ätstörningar. För att undvika att appen används av barn kommer den att ha en åldersgräns på 18 år. Jag anser att man som vuxen själv bör ta ansvar för sin hälsa och avgöra om appen är lämplig att använda. I samband med registrering kan användaren godkänna villkor där det bland annat framgår att man bör rådfråga sin läkare om man har någon sjukdom innan man börjar använda appen. Jag har inte riktigt kommit så långt än, men jag tänker att appen eventuellt också kan visa en varning om användaren anger en för låg målvikt. Det är redan planerat att användaren ska få feedback om den inte får i sig tillräckligt av något näringsämne.

   | Krav | Status | Kommentar |
   |------|--------|-----------|
   | 4.1.1 | Implementerat |  |
   | 4.1.2 | Delvis implementerat | Krav på att fylla i födelsedatum för registrering, registrering kan ej genomföras om användare är under 18. Feedback på hur användaren ligger till i förhållande till rekommenderade värden finns i tabellformat, men ej implementerat som notiser. Godkännande av villkor är inte heller implementerat än. |


### 4.2 Lagar & Standarder

Email och födelsedatum lagras på separat server från annan användardata. Email lagras endast på auth server och returneras aldrig tillbaka (tänkt att användas för lösenordsåterställning, om sådan feature skulle implementeras i framtiden). Användaren kommer ha möjlighet att radera sitt konto och all data som denne har lagt in genom front-end applikationens GUI - det kommer att vara ett tydligt formulär som användaren får fylla i. I samband med att användaren raderar sin information kommer samtliga aktiva refreshtokens som användaren har också sättas som expired så att dessa inte kan användas för att generera nya access tokens.

| Krav | Status |
|------|--------|
| 4.2 | Implementerat |

