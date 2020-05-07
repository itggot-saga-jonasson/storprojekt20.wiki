Welcome to the storprojekt20 wiki!

# 2020-05-07
Fick hjälp och påbörjade bättre validering och säkerhet för att se till att användare inte ska kunna göra saker de inte får (t.ex ta bort andra användare om de inte är admin). Påbörjade en sida där användare kan redigera sin användare (extra CRUD och REST). Förbättrade några mindre saker såsom ett nytt fält i users-tabellen som håller koll på om en användare är admin eller ej (tidigare jämfördes användares id för att veta om de är admin).

# 2020-04-30
Fick respons och utvecklade projektet efter det. Har än så länge gett admin möjligheten att radera andra användare och börjat utvecklat valideringen av indata i formulär (vad som är ett acceptabelt användarnamn, hur långt ett lösenord minst måste vara, osv).

# 2020-04-16
Rensade upp det sista i uppdelning mellan app.rb och model.rb. Gjorde det möjligt att få och förlora objekt genom val. Nästa steg blir dokumentation + eventuell addering av fler val och scenarion, bättre säkerhet och buggtestning.

# 2020-03-26
Började dela upp kod mellan app.rb (routes, sessions, logik) och model.rb (databasinteraktion, valideringar).

# 2020-02-27
Fixade igenkännandet av id i story progression så att detta nu fungerar. Städade upp i inventory så att tabellen håller koll på mängden objekt en användare har istället för att räkna dubletter. 

# 2020-02-27
Förbättrade tidigare kod så att användaren kan ta bort ett objekt åt gången från sitt inventory (innan tog den bort alla objekt av den sorten). Började på funktioner till story progression och ger användaren möjlighet att göra val och "uppleva" en berättelse. Fungerar inte än pga igenkännandet av id fungerar inte.

# 2020-02-20
Började på att implementera så att användaren kan ta bort objekt från sitt inventory. Fungerar inte helt perfekt än.

# 2020-02-06
Förbättrade loginsystemet så att det leder någonstans. Gjorde så att användare kan se en lista över sitt inventory och lägga till slumpmässiga objekt.

Nästa steg blir att skapa ett "spel", eller kunna ge val till användaren som påverkar vad som händer. Jag skulle också behöva städa upp mitt gränssnitt lite grann...


# 2020-01-30
Ritade upp ett enkelt ER-diagram (hälften av lektionen användes till att försöka förstå relationerna och [draw.io](https://www.draw.io/), och jag tror fortfarande jag inte riktigt förstår dem). Kommer bli mer komplext genom projektet.

Tillät skapandet av nya användare genom gränssnittet och lade till salt till lösenord. För tillfället leder inloggning ingenstans. Det blir nästa steg.

# 2020-01-23
Ordnade ett login-system som ännu inte är bundet till något. Lösenord är krypterade med BCrypt men saknar just nu salt. För att skapa nya användare måste man för tillfället in och peta i databasen, nästa steg blir att kunna göra det inom gränssnittet.

(om det verkar som lite avklarat var det för att jag hade problem med att få koden att fungera som önskat i minst 1h)


# 2020-01-17
Började projekt och kopierade lite kod från ett annat projekt (som ej fungerar än) för att börja skapa ett login-system. 

Projektet ska tillåta en användare att logga in på en profil som ger dem tillgång till ett spel som bygger på ett inventory-system, där olika val kan göras beroende på vilka items användaren har.
Ytterligare beskrivningar kommer senare.