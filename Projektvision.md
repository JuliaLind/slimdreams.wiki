
# Title
 
|              |                                          |
|--------------|------------------------------------------|
| Namn         | Julia Lind                                 |
| Användarnamn | jl225vf                                  |
| Studieform   | Distans                     |
| Projektnamn  | SlimDreams                          |
| Tekniker     | Vue eller Vanilla Js (custom components), MongoDB, Nginx, Express, CSS (eventuellt Tailwind ramverk), Mocha/Chai, Cypress |

## Bakgrund och problembeskrivning

För att kunna gå ner i vikt på ett hälsosamt och hållbart sätt behöver man inte bara hålla koll på sitt kaloriintag, utan även säkerställa att man får i sig tillräckligt med näringsämnen. Det är lätt hänt att man får i sig för mycket kalorier utan att inse det – särskilt om man småäter ofta.

Många likställer också att äta nyttigt med att gå ner i vikt, men mycket av den mat som anses nyttig är faktiskt mer kaloririk än det som klassas som onyttigt – till exempel mörk choklad eller jordnötssmör. På samma sätt kan man äta sig "mätt" på tomma kalorier, utan att få i sig det som kroppen faktiskt behöver.

Att försöka gå ner i vikt genom att helt enkelt minska mängden mat kan dessutom leda till att man äter för lite, vilket i sin tur kan göra att man blir så hungrig att man överäter – eller, i värsta fall, att man på sikt utvecklar näringsbrist och relaterade hälsoproblem.

Applikationen ska hjälpa användaren att planera utifrån individuella förutsättningar (t.ex. aktivitetsnivå, ålder, längd) och mål, samt följa sin utveckling över tid med hjälp av grafer. Den ska även ge feedback på hur man ligger till i förhållande till sina mål (över/under mål), och bidra till motivation genom att dela ut badges vid uppnådda mål och delmål. Om användaren exempelvis fått i sig för lite protein ena dagen kan appen påminna en att äta mer proteinrik kost nästa dag, eller att användaren får en badge efter första dagen eller första veckan som denne hållit sig till kost-schemat. Beroende på vilken näringsdata jag kan få tillgång till skulle appen även kunna hjälpa användaren att hålla reda på hur de ligger till i intag av vitaminer och mineraler via kosten, jämfört mot vad som är rekommenderat.

## Användar/mål-grupper

Målgruppen är vuxna över 18 år som vill gå ner i vikt på ett hälsosamt och hållbart sätt. Appen kommer att använda europeiska måttenheter, det vill säga kilogram, meter, gram och milliliter.
Applikationen kommer att vara tillgänglig på både svenska och engelska, men namnen på livsmedel kommer troligtvis att vara en blandning av språk – beroende på vilken datakälla som används.

## Marknad

Det finns redan flera liknande applikationer på app-store. Jag har testat att ladda ner och komma igång med några av dessa för att identifiera styrkor, svagheter och eventuella förbättringsområden.

Lifesum – Det var enkelt att komma igång tack vare ett fåtal inledande frågor. Dock fungerade inte registreringen, varken med Facebook eller e-post, vilket gjorde att jag inte kunde slutföra testet.

YAZIO – För att komma igång behövde man svara på ett stort antal frågor, till exempel om man tidigare försökt räkna kalorier, om något förändrats sedan sist, om man känner någon som lyckats gå ner i vikt, och varför man tror att de lyckats. Många av dessa frågor kändes irrelevanta för att kunna börja använda appen rent praktiskt. Efter ett bra antal steg hade jag fortfarande inte kommit till själva registreringen och valde därför att avbryta.

MyFitnessPal – Registreringen var enkel och antalet frågor hanterbart (även om vissa kunde ha ställts efter registrering). Dock krävdes det att man valde en prisplan direkt för att kunna testa appen, vilket gjorde att jag inte gick vidare.

Lose It! – Det här är en app jag har använt tidigare och som jag upplever som mycket bra. Den verkar rikta sig till både de som vill gå ner i vikt och de som vill gå upp. Det går snabbt att komma igång, appen är väldigt intuitiv och utvecklas kontinuerligt. De senaste funktionerna inkluderar bland annat AI-baserad igenkänning av mat via kameran. En nackdel är dock att de flesta funktionerna är låsta bakom ett premiumabonnemang. I gratisversionen kan man i princip endast räkna ut sitt dagliga kaloriintag och registrera måltider för innevarande eller tidigare dagar – det går inte att planera framåt. En annan svaghet är att alla användare kan lägga in livsmedel utan någon tydlig kvalitetskontroll, vilket leder till många dubletter som blir synliga för samtliga användare. Exempelvis kan det finnas ett tiotal olika varianter av "Granny Smith"-äpplen i databasen.

Slutsats - Målet är att skapa en app liknande Lose It!, men som hanterar problemet med dubletter i livsmedelsdatabasen och även erbjuder samtliga funktioner utan kostnad för användaren. Därtill kommer användaren endast att behöva fylla i den information som är nödvändig för att komma igång. Eventuella frågor av mer statistisk karaktär (liknande de man får i exempelvis Yazio) kommer istället vid behov att skickas ut som frivilliga undersökningar vid senare tillfällen.

## Baskrav/Egenskaper/Features/Unique Selling Points

- Användaren ska kunna ange sina individuella förutsättningar (ålder, kön, längd, nuvarande vikt, aktivitetsnivå) samt målvikt, och få en uträkning av rekommenderat dagligt kaloriintag och ett uppskattat datum för när målet kan nås.
- Applikationen ska innehålla näringsinformation om enskilda matvaror (kcal, protein, kolhydrater, socker, fett m.m. per måttenhet). Om användaren saknar en viss matvara ska hen kunna lägga till den själv.
- Användaren ska kunna lägga till måltider genom att välja matvaror och specificera mängd. Måltiderna sparas och kan användas som mall för framtida måltider – både av användaren själv och av andra användare.
- Användaren ska även kunna skapa kombinerade matvaror utifrån de befintliga – till exempel hembakad lasagne eller kanelbullar.
- Appen kommer att visa kaloriintag och näringsinnehåll per måltid, per dag samt per vecka.
- Appen kommer att visualisera användarens data i form av grafer.
- Appen kommer att ge kontinuerlig feedback, exempelvis om användaren ligger över eller under sitt dagliga mål för energi- eller näringsintag.
- Appen kommer att följa användarens framsteg och dela ut badges vid uppnådda mål eller milstolpar.
- Applikationen kommer att utvecklas enligt principen mobile-first och som en PWA, för att öka sannolikheten att den faktiskt används i vardagen, och är primärt tänkt att användas från mobiltelefon och surfplatta.

## Teknik

Driftsättning kommer att ske på en CSCloud-server med Nginx som omvänd proxy – förutsatt förstås att vi får behålla tillgången till våra CSCloud-maskiner från "Webbprogrammering på serversidan"-kursen.

Frontend kommer att byggas i vanilla JavaScript med användning av custom components alternativt Vue. Testning av frontend kommer att genomföras med Cypress för "helheten" samt Vitest för enhetstester av komponenterna.

Om tiden tillåter kommer jag att försöka sätta mig in i och använda Tailwind, då de webbplatser jag besökt som har använt ramverket har sett mycket proffsiga och moderna ut. Det kommer troligtvis, som med andra tekniker, innebära en viss inlärningskurva eftersom jag inte har använt något CSS-ramverk tidigare, så reservplanen är att använda vanilla CSS.

Databasen kommer att vara i MongoDB.

Det initiala datat kommer att vara en kombination av data som hämtas mer hjälp av webscraping och data som kan hämtas mer tillgängliga APIer.

Backend kommer att byggas i Express och vara ett REST-api. Testning av backend kommer att genomföras i Chai, med Sinon för mockning. Autentisering av användare kommer att ske med hjälp av JWT.

Under utveckling kommer Postman att användas som komplement till de automatiska testerna.

