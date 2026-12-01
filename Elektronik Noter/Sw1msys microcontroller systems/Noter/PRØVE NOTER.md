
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
PUSH R25 // Send R
INC R25 
ADD R25,R26 
PUSH R25 
ADD R25,R26 
POP R26
POP R25

1
2
0
3 