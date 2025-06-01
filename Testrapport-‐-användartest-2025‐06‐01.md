Målet med användartestet var att upptäcka eventuella navigationsproblem eller oklarheter kring interaktivitet.  
Användaren fick följande uppdrag, utan tydliga instruktioner:  

## 1. Skapa ett nytt konto
Användaren har mörkt läge som standardinställning. Under testningen upptäcktes att PrimeVue-komponenter anpassade sig automatiskt till detta, men egen kod gjorde inte det – vilket ledde till dålig kontrast på sidan. Användaren kunde bl.a. inte urskilja registreringslänken på inloggningssidan, och även länken till villkoren var svår att se. Därför missade användaren informationen om att appen har 18-årsgräns.  

## 2. Logga in på nya kontot
Inga konstigheter med inloggningen.  

## 3. Fylla i profildetaljer
Eftersom mörkt läge aktiverades blev bakgrunden bakom vissa element mörk, men textfärgen uppdaterades inte. Detta gjorde att delar av texten blev svåra att läsa.  

## 4. Registrera den senaste måltiden användaren ätit
Bortsett från färgsättningen upplevdes appen som användarvänlig. Användaren förstod enkelt var han skulle klicka för att registrera sin måltid.  
  
Överlag upplevdes appen som användbar och användarvänlig. Det var enkelt att registrera sig, och att navigera på sidan. Användaren gillade särskilt den direkta feedbacken kring näringsintag som man fick när man justerade vikt på matvara innan tilläggning i måltid.  

## Behöver åtgärdas
Antingen anpassa egen css/textfärg till användarens mode-preferens, eller overridea Primevues styling till att alltid visa samma bakgrundsfärger oavsett användarens preferens.