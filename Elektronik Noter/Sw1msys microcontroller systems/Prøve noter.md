![[Pasted image 20261211174714.png|596]]
![[Pasted image 20261211174727.png|582]]


![[Pasted image 20261211130609.png]]
for at løse sådan en opgave skal man gå ind og finde ud af hvad divison factor vi skal bruge:
![[Pasted image 20261211130839.png|325]]
i eksmeplet er det en cpu med 6mhz, det må atlså sige at vi skal dividere det med 64:
![[Pasted image 20261211131145.png]]
og det var heldighvis også en af mulighederne :=)
![[Pasted image 20261211131119.png|368]]
______________________

![[Pasted image 20261211131401.png]]

![[Pasted image 20261211131340.png|434]]

![[Pasted image 20261211131904.png]]
Starter med at skrive 59 i min lommregenger, og den regner det om til binær for mig: 
![[Pasted image 20261211131925.png|402]]
så ser jeg at der skal stå 
11000100 +1, og det er det svar jeg har valgt altså: 11000101

![[Pasted image 20261211132357.png]]
jeg indsætter i regnearket:
![[Pasted image 20261211132413.png|557]]
cirka 10%
clear at bottom betyder at den sættes til low når den bliver 0. Det vil atlså sige at den kun er high mellem 230 Og 255, altså cirka 10% af tiden.

![[Pasted image 20261211132836.png|487]]
Jeg skrev koden i mikrochip studio, den siger det tager virka 1170 microsekunder.
![[Pasted image 20261211132828.png|632]]

![[Pasted image 20261211133316.png]]
Her er det rigtige svar der ikke, det burde være:
![[Pasted image 20261211133340.png|343]]
63 ms, men det svar er der ikke haha.

![[Pasted image 20261211135734.png]]
![[Pasted image 20261211135746.png|543]]
JMP funktionen tager 3 clock cycles så de skal trækkes fra :), så 765

![[Pasted image 20261211140254.png|478]]
Her skal man lige vide hvad SBIS gør, det slår jeg op:
SBIS
![[Pasted image 20261211140322.png]]
Altså hvis knappen er high, som den er når den ikke er trykket ned, så skip næste instruction, det vil sige at den gør noget nå SW1 også kendt som PINA,1 er trykket ned (sat til 0, skipper ikke næste instruction) kør koden under (out portB R21 = 0xFF tænd lortet) og det modstatte ved SW0 (PINA,0)

![[Pasted image 20261211140648.png]]
LOwkey den enste som giver mening.


![[Pasted image 20261211164814.png]]

![[Pasted image 20261211164805.png]]
som også er 
![[Pasted image 20261211164828.png]]

![[Pasted image 20261211164845.png]]

![[Pasted image 20261211165201.png]]
Det står i hex 
![[Pasted image 20261211165212.png|456]]
37 er svaret

![[Pasted image 20261211165429.png]]
Man starter med at initerer DDRB og sætter alle bits registret HIGH, det skal til ellers virker lys dioderne ikke :)

Og så sætter vi bare bitten high i register PORTB, som vi gerne vil have til at lyse, her LED3 

![[Pasted image 20261211165936.png]]
![[Pasted image 20261211165846.png|445]]
![[Pasted image 20261211165856.png|483]]
tja jeg sætter data ind og den giver mig et svar som er rigtigt.

![[Pasted image 20261211170729.png|667]]

![[Pasted image 20261211170714.png|480]]
Den er lidt tricky, vi skal se at det er ADC0 som er den den køre på, vises af register ADCSRB
og siden at denne bit: 
![[Pasted image 20261211170851.png|301]]
ikke er sat til high,  så starter adc'en automatisk af timer 0 overflow. 

![[Pasted image 20261211171241.png|535]]

![[Pasted image 20261211171729.png|554]]
![[Pasted image 20261211171719.png]]
Registrene ville være røde hvis de blev brugt, og det blev de ikke, de er begge 0 


![[Pasted image 20261211172030.png|545]]

![[Pasted image 20261211172003.png|519]]
Men man kan også se at timer 1 ligger over timer 0, derfor udføres den først. 

![[Pasted image 20261211172319.png|624]]
Vi vil gerne have at den bliver reset, så siden den lige er blevet sat, så sætter vi high igen på bitten, og den bliver 0, hermed er den nulstillet, derfor skal koden være EIFR= 0b00010000;
![[Pasted image 20261211172248.png|532]]

![[Pasted image 20261211172605.png|509]]
jeg kiggede i noget gammelt kode jeg har skrevet, her ser den sådan ud, jeg har bare sammenlignet den med det. 
![[Pasted image 20261211172459.png]]


![[Pasted image 20261211173747.png]]
Her skal man bare vide at i en subrutine må man ikke push noget hvis man ikke også pop, det tilbage ellers ender man et tilfædigt sted i memory, når RET bliver kaldt 
Lad os kigge på de 3 første muligheder:

1. **Første mulighed:** Gemmer `R18` og `R17`, laver udregningen, og popper dem tilbage i omvendt rækkefølge (`R17` og derefter `R18`). Dette er en **helt korrekt** måde at gøre det på.
    
2. **Anden mulighed:** Gemmer `R18`, laver udregningen, og popper `R18` tilbage. Dette er også **helt korrekt** (den ændrer ikke R17, så den behøver ikke gemmes).
    
3. **Tredje mulighed (Det rigtige svar):** Her laves der et `PUSH R18`, men der mangles et `POP`!  
    Når `RET` udføres, vil CPU'en forsøge at hente returadressen fra stakken. Men fordi der mangler et `POP`, ligger den gemte `R18`-værdi stadig øverst på stakken. CPU'en tror fejlagtigt, at det er returadressen, og springer derfor ud til et tilfældigt sted i hukommelsen. Programmet vil derfor **"gå ned" (eksekvere uforudsigeligt)**.
    
4. **Fjerde mulighed:** Her er der hverken `PUSH` eller `POP`, kun `RET`. Det er teknisk set en "gyldig" (dog ubrugelig) subrutine, og stakken vil være fuldstændig i balance.

![[Pasted image 20261211174658.png]]

![[Pasted image 20261211174400.png]]

![[Pasted image 20261214173112.png]]

det er det samme som står her faktisk jeg skriver bare ikke "!=0" (obsidian kan ikke lide dobbelt =)
![[Pasted image 20261214170315.png|493]]


![[Pasted image 20261214173247.png]]