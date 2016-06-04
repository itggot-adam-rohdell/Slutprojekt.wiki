**Målgruppsanalys:**
Kundens mål är att göra det så lätt som möjligt att hjälpa många elever med tekniska problem som t.ex. deras datorer eller annan hårdvara, ev. mjukvara.
___
**Målgrupp:**
ITG - Helpdesk riktar sig mot elever på IT-gymnasiet, både elever som är kunniga inom IT såväl som alla andra elever som helt enkelt har problem med sin hård- eller mjukvara. Den riktar sig mot de som behöver hjälp med sina datorer. Dessutom är den riktad till IT-ansvarig, vaktmästare såväl som olika typer av lärare.

___

**Personas:**

Julia, 18 år pluggar design på IT-gymnasiet. Går i skolan fem dagar i veckan och är en allmänt glad tjej. Inte direkt den skarpaste när det kommer till mjukvara, använder en macbook och gillar att browsa internet utan att bekymra sig över sin dator. Så fort det minsta problem uppstår på hennes dator försöker hon fixa det genom att fråga vänner eller ignorera det för hon kan inte fixa det själv. Hon tycker att det kan vara jobbigt att gå igenom processen att fråga IT-teknikern för det tar tid.

Yusif, 19 år och studerar IT-civil på IT-gymnasiet Göteborg. Är en programmerare och webbutvecklare på fritiden, stora intressen i spelutveckling och fotografi även stort fan av longboarding. Om Yusif stöter på problem med sin hård- eller mjukvara löser han det i första hand själv eller gör research på nätet. Men ibland så möter han ett problem som han måste lösa med hjälp av IT-teknikern, Yusif väntar ofta länge med att lösa sådana här problem eftersom att han anser att det är krångligt och tar lång tid att få kontakt med IT-teknikern.

___

**Scenarios:**

***F.a.Q.:***
Julia kommer fram till IT-gymnasiet Göteborg efter en stressig morgon med att hon har försenat sig och har fått springa till både buss och spårvagn. När hon kommer fram och sätter sig ner i klassrummet så plockar hon fram datorn och märker att den tar längre tid än vanligt att starta. Hon försöker att logga in men efter att hon har gjort det så fryser datorn och lyssnar inte på något kommando. Hon tvångsstartar om den men den upprepar beteendet flera gånger samma dag. Hon blir irriterad eftersom att det stör hennes fokus under arbete och bestämmer sig för att kontakta IT-teknikern och blir rådgiven att använda deras nya helpdesk.
Hon klickar sig in på hemsidan och ser rutan “F.a.Q” i denna läser hon om sitt problem då det verkar vara en vanlig företeelse. Hon följer stegvis lösningen som fanns på problemet och löser på detta sätt sitt eget problem och kan gå tillbaka till att arbeta som vanligt.

***Skapa ett ärende:***
Yusif the fgt, kommer hem från skolan och har fått idéen att installera Debian Linux på skoldatorn. Under installationen sker något oväntat och datorn stänger av sig och kan inte längre hitta något operativsystem på datorn. Yusif kan inte själv lösa problemet så han går in på skolans helpdesk och letar efter svar i F.A.Q men hittar inget. Därför tänker han att han ska ställa en egen fråga, han klickar sig in på “Gör en Support Ticket” där han måste logga in med sin ITG-got mail och lösenord eller göra ett nytt konto med den mailen. Han väljer att göra ett nytt konto och får ett lösenord mailat till honom och en länk med hur han byter det. Sedan beskriver han utförligt sitt problem. Snart senare så kan IT-ansvarig öppna “Ticketen” och läsa om problemet. Efter att ha läst igenom och kommit fram på en bra lösning så svarar på Yusifs problem med en lösning, som i detta fallet är att lämna in datorn för närmare inspektion.

___


**ER-Diagram:**

https://drive.google.com/a/itggot.se/file/d/0B68q5RQU3nqLWGNiRWs2WlBHS00/view?usp=sharing

___



**User:**

| id | name            | mail                    | pwd          | admin    |
|----|-----------------|-------------------------|--------------|----------|
| 0  | Kappa Kappasson | kappa@keepo.com         | kappa123     | t        | 
| 1  | Yusif Yusifsson | yusif@alohasnackbar.com | keepo123     | f        |
| 2  | Adam Rondell    | adamrondell@google.com  | josefisking1 | f        |
| 3  | Berg Danielsson | bergetdanne@swag.com    | berg123      | f        |


**Info:**

| id | title           | text        | date                | user_id |
|----|-----------------|-------------|---------------------|---------|
| 0  | Uppdatering!    | lorem ipsum | 2016-04-20 21:09:20 | 1       |
| 1  | Välkommen       | lorem ipsum | 2016-03-19 02:29:01 | 1       |
| 2  | Användarvillkor | lorem ipsum | 2016-09-28 08:20:29 | 2       |


**Session:**

| id | rack-sess | last_renew          | user_id |
|----|-----------|---------------------|---------|
| 0  | ABC       | 2016-04-20 21:40:20 | 1       |
| 1  | DEF       | 2016-09-09 14:21:20 | 0       |
| 2  | GHI       | 2016-10-21 11:02:09 | 3       |


**Category:**

| id | name         |
|----|--------------|
| 0  | inloggning   |
| 1  | dator        |
| 2  | användarnamn |


**Question:**

| id | title              | text        | category_id |
|----|--------------------|-------------|-------------|
| 0  | Kan inte logga in  | lorem ipsum | 0           |
| 1  | Datorn statar inte | lorem ipsum | 1           |
| 2  | Datorn laddar inte | lorem ipsum | 1           |


**Question_files:**

| id | hash       | path               |  size   | question_id |
|----|------------|--------------------|---------|-------------|
| 0  | 1290310923 | ./q_files/img.jpg  | 12MB    | 1           |
| 1  | 9885042112 | ./q_files/gif.gif  | 17MB    | 2           |
| 2  | 4311901002 | ./q_files/file.jpg | 20MB    | 1           |


**Ticket:**

| id | title                | text        | date                | user_id | category_id |
|----|----------------------|-------------|---------------------|---------|-------------|
| 0  | Datorn fungerar inte | lorem ipsum | 2016-04-20 18:28:08 | 1       | 0           |
| 1  | Datorn startar inte  | lorem ipsum | 2016-02-28 15:15:28 | 0       | 0           |
| 2  | Kan inte logga in    | lorem ipsum | 2016-06-06 07:30:29 | 2       | 1           |


**Ticket_files:**

| id | hash     | path             | size | ticket_id |
|----|----------|------------------|------|-----------|
| 0  | 85209121 | .t_files/img.jpg | 12KB | 0         |
| 1  | 32789172 | .t_files/img.jpg | 23MB | 1         |
| 2  | 78912378 | .t_files/gif.jpg | 12MB | 2         |
___

# Mockups:
https://drive.google.com/file/d/0B68q5RQU3nqLVEFEYXR0cm1lcjQ/view?usp=sharing