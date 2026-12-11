	![[Pasted image 20261103082926.png]]
![[Pasted image 20261103082917.png]]
![[Pasted image 20261103082946.png]]
programmet hopper tilbage efter interruptet 

her er et eksempel:
![[Pasted image 20261103083007.png|343]]
![[Pasted image 20261103083320.png|428]]
![[Pasted image 20261103084054.png]]
det her skal skrives for at koden virker 
![[Pasted image 20261103084114.png]]![[Pasted image 20261103084208.png]]

her er alle timer interrupts 
![[Pasted image 20261103084246.png]]
vi har altså på ben 2 og 3 et interrupt 
![[Pasted image 20261103084648.png]]
for at få det til at virke skal vi sætte et register ved navn EIMSK til 1 på INT2 og INT3 
![[Pasted image 20261103084844.png|442]]

![[Pasted image 20261103085027.png]]
![[Pasted image 20261103085406.png|463]]
man kan se her hvilke interrupts der har højest prioritet, og man kan se at for timersne, er det timer 2 som har den højeste.
![[Pasted image 20261103091540.png]]![[Pasted image 20261103091619.png]]
![[Pasted image 20261211172241.png]]