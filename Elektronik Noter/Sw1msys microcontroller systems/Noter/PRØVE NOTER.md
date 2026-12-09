
#### Question 1
Den negative tal -27 er gemt i et 8-bit lager som 0b100011011. Hvilket talformat anvendes

2-komplement
BCD
Signed magnatude X
1-komplement

Det er sigend magnatude, når man bestemmer fortegn med det sidste intinger.

#### Questeion 2 
Ved udregning i programmet skrevet i C anvendes af og til "type casting" Hvad sker ved anvendelse af type casting? 

Det betyder at når man skal sammenligne to typer af ting som fx: int og double, så skal man lave den middlertidigt til samme type, og det skal man selv vælge, så svaret må være:

En variabels type konverteres midlertidigt til en type angivet af programmøren. 

#### Question 3
LDI R22, 0b00001111
IN R21, PINB 
INC R22
AND R21,R22
OUT PORTC,R21

PORTC = PINB && (0b00001111+1); 
PORTC = PINB & (0b00001111+1); X

PORTC = (PINB+1) | (0b00001111);
PORTC = (PINB+1) && (0b00001111);

Forskellen mellem && og & er at med en "&" i C, laver man bitvist sammenligning, altså man kigger på bit efter bit, som er det vi gør her med AND assembly kommandoen. 
&& i "C" er til logiske, og kigger kun på om værdien er sand "ikke nul" eller falsk "nul"

Vi læser koden således:
Load r22 med 0b00001111
lLoad R21, ind i PINB
+1 til R22
AND R21,R22 (det er kun i & fordi det er et bitvist sammenligning, og ikke noget and i start af en funktion)
smid R21, på port C

#### Question 4
![[Pasted image 20261201085342.png]]
Her skal koden læse således:
IN R24,PORTB
DEC R24
DEC R24
COM R24
OUT PORTC, R24
Så svar 2 må være korrekt

#### Question 5

CLR R25 //Clear 
CLR R26 //Clear
INC R26  //+1 til R26
PUSH R25 // Send R25 til stacken
INC R25  // +1 til R25
ADD R25,R26 // 1+1 = R25=2
PUSH R25 // Send 2 til stacken
ADD R25,R26  // 2+1 = R25 = 3
POP R26 //pop 2 til R26, fjernes fra stacken
POP R25 // nu ligger der kun et 0 i stacken, så den bliver poppet til R25

1
2
0X
3 

#### Question 6
Hvilket af følgende koder er skrevet frokert grundet syntax:
(husk man kan skrive koden i microchip studio)

LDI R25,21 X
IN R5, PINB 
PUSH R5
DEC R5

til LDI skal registeret være mellem 16, og 31. Så R5 er for lille, 

#### Question 7

LED 4 skal lyse, uden at de andre led ændre sig
PORTB = PINB | (1<<4);
PORTB = PINB | (~(1<<4));
PORTB = PINB &(~(1<<4));
PORTB = PINB & (1<<4);

Svaret må være 1, da vi skal sætte bit 4 high, og vi skal or med PINB, for ikke at ændre de andre bits. 

#### Question 8 

HVad sker der med følgende kode: 

IN R20, PINB
LDI R21, 0b11000000;
EOR R20,R21
OUT PORTB, R20

BIT 7 og bit 6 på PORTB toggles, fordi EOR toggler 

#### Question 9
Hvor mange CPU clock-cycles tager det at afvikle denne kode: 

LDI R17, 100 // 1 operation
Igen2:  LDI R16,50 // 1 op
IGEN1: DEC R16 // 1 op
brne Igen 1
NOP
DEC R17
BRNE IGEN 2

15300
15400
1024
500

Der står hvertfald $1+(1+(1+2)*50-1+1+1+2)*100-1=15400$
kan laves i assembly
#### Question 11

![[Pasted image 20261201094051.png|473]]
Jeg ville nok lave koden i microchip studio og så køre den timer ting der fortæller hvor hurtigt det går.
$\frac {(256-117)*64}{16000000hz}=556 µs$

#### Question 18

BAUD RATE 19200
8 data bit
None paritet
1 stopbit

Hvor mange 9 bit tegn kan der maksimalt overføres på 1 sekund ved den givne konfiguration?

1920 X
19200
2133,3
2400

Man skal indse at der er både et startbit og et slutbit, så altså der er 10 bit pr sekund. så man skal bare tage og 
$\frac {19200}{10}=1920$