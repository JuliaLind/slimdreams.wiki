Målet med användartestet var att upptäcka eventuella navigationsproblem eller oklarheter kring interaktivitet.  
Användaren fick följande uppdrag, utan tydliga instruktioner:  

## 1. Skapa ett nytt konto  
Användaren har mörkt läge som standardinställning. Under testningen upptäcktes att PrimeVue-komponenter anpassade sig automatiskt till detta, men egen kod gjorde inte det – vilket ledde till delvis dålig kontrast på sidan. Användaren kunde bl.a. inte urskilja registreringslänken på inloggningssidan, och även länken till villkoren var svår att se. Därför missade användaren informationen om att appen har 18-årsgräns.  
Inputfälten var det inga problem med då text-färgen var anpassad efter den mörka bakgrundsfärgen.  
<img src="https://github.com/user-attachments/assets/7ee99586-7bdd-46e8-a3cb-d0a0cb7eb4f9" width="400" alt="log in" />
<img src="https://github.com/user-attachments/assets/67b1f594-0787-472a-a482-440f829d80cc" width="400" alt="register" />



## 2. Logga in på nya kontot  
Inga problem vid inloggning - styligen såg lite "off" ut med mörk bakgrund i input fält, mot den annars vita sidan, men texten i inputfälten var justerad efter bakgrund och var i tydlig kontrast.

## 3. Fylla i profildetaljer  
Eftersom mörkt läge aktiverades blev bakgrunden bakom de flesta element mörk, men text-färgen blev bara anpassad på de element som inte jag explicit satt färg på - de senarenämnda är fortfarande synliga men med sämre kontrast vilket påverkar tillgängligheten.  
<img src="https://github.com/user-attachments/assets/01377461-2340-4658-8ebf-aaf2a879b23d" width="400" alt="" />
<img src="https://github.com/user-attachments/assets/2b1e356c-4c17-4611-865a-c824821ad2a7" width="400" alt="" />
<img src="https://github.com/user-attachments/assets/068f64f5-0d02-433b-a25a-b5d0b33a47bb" width="400" alt="" />






## 4. Registrera den senaste måltiden användaren ätit  
Bortsett från färgsättningen förstod användaren enkelt var han skulle klicka för att registrera sin måltid.  

<img src="https://github.com/user-attachments/assets/88da7bf6-61dd-4549-ac3e-1ec0903224d1" width="600" alt="" />

  
Överlag upplevdes appen som användbar och användarvänlig. Det var enkelt att registrera sig, och att navigera på sidan. Användaren gillade särskilt den direkta feedbacken kring näringsintag som man fick när man justerade vikt på matvara innan tilläggning i måltid.  

## Behöver åtgärdas
Alternativ 1: Antingen egen css/textfärg till användarens mode-preferens  
Alternativ 2: overridea Primevues styling till att alltid visa samma bakgrunds- respektive text-färger oavsett användarens preferens.