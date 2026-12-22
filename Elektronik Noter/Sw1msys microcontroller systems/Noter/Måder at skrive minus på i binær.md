## 1. **Tegn-størrelse (Sign-Magnitude)**

Det venstre bit er fortegnsbit (0 = positiv, 1 = negativ), resten er størrelsen.

**Eksempel med 4 bit:**

- `+5` = `0101`
    
- `-5` = `1101` (fortegnsbit 1 + 0101)
    

**Ulemper:** To repræsentationer af nul (`0000` og `1000`), og kræver separat logik til addition/subtraktion.

---

## 2. **Eners komplement (One's Complement)**

Man inverterer alle bits af det positive tal.

**Eksempel med 4 bit:**

- `+5` = `0101`
    
- `-5` = `1010` (alle bits vendt)
    

**Ulemper:** Stadig to nul-repræsentationer (`0000` og `1111`), og der skal lægges 1 til resultatet ved addition ("end-around carry").

---

## 3. **Toers komplement (Two's Complement)** ⭐

Man inverterer alle bits og lægger 1 til. Dette er **den mest brugte** metode i moderne computere.

**Eksempel med 4 bit:**

- `+5` = `0101`
    
- `-5` = `1011` (1010 + 1)
    

**Fordele:**

- Kun én nul-repræsentation (`0000`)
    
- Addition og subtraktion bruger samme kredsløb
    
- Interval: −2^(n−1) til +2^(n−1)−1 (fx −8 til +7 med 4 bit)
    

---

## 4. **Forskudt bias / Excess-K (Offset Binary)**

Man lægger et fast offset til, så intervallet bliver forskudt. Bruges fx i floating-point eksponenter.

**Eksempel med bias = 8 (4 bit):**

- `-8` = `0000`
    
- `0` = `1000`
    
- `+7` = `1111`
    

---

## Sammenligning (4 bit)

|Decimal|Sign-Magnitude|1's komplement|2's komplement|Excess-8|
|---|---|---|---|---|
|+7|0111|0111|0111|1111|
|+5|0101|0101|0101|1101|
|+1|0001|0001|0001|1001|
|0|0000 / 1000|0000 / 1111|0000|1000|
|−1|1001|1110|1111|0111|
|−5|1101|1010|1011|0011|
|−8|—|—|1000|0000|

---

## Kort opsummering

|Metode|Nul-repræsentationer|Bruges til|
|---|---|---|
|Sign-magnitude|2|Sjældent (ældre systemer, floating-point fortegn)|
|1's komplement|2|Sjældent (ældre systemer)|
|**2's komplement**|**1**|**Standard i stort set alle CPU'er**|
|Excess-K|1|Floating-point eksponenter, ADC-offsets|

**Konklusion:** I praksis (inkl. AVR-chips som ATmega) bruges **toers komplement** næsten altid, fordi det giver entydig nul, og addition/subtraktion kan køre i samme hardware.

## 2. 10's complement (BCD-komplement)

Svarer til 2-komplement, men i BCD:

**For n cifre:** negativ værdi = 10n−∣x∣10n−∣x∣

**Eksempel: −19 med 2 BCD-cifre (n=2):**  
102−19=100−19=81102−19=100−19=81  
→ BCD: `1000 0001` (81)

**Eksempel: −19 med 4 BCD-cifre (n=4):**  
104−19=10000−19=9981104−19=10000−19=9981  
→ BCD: `1001 1001 1000 0001` (9981)

## 3. 9's complement

Negativ værdi = 10n−1−∣x∣10n−1−∣x∣ (hvert ciffer trækkes fra 9)

**Eksempel: −19 med 2 cifre:**  
99−19=8099−19=80  
→ BCD: `1000 0000` (80)

## Sammenligning med eksamen-spørgsmålet

I eksamen (spørgsmål 9) var **−19 gemt som `0b10010011`** og svaret var **signed magnitude**:

- Bit 7 = `1` → negativt fortegn
    
- Bits 6–0 = `0010011` = 19
    
- → **−19 i signed magnitude** ✓
    

Det er altså **fortegnsbit + binær magnitude** (ikke BCD), men princippet "fortegnsbit + størrelse" er det samme som signed BCD.

## Kort opsummeret

|Format|−19 (8-bit)|−19 (BCD)|
|---|---|---|
|**Signed magnitude**|`1001 0011`|fortegnsbit + `0001 1001`|
|**2-komplement**|`1110 1101`|–|
|**1-komplement**|`1110 1100`|–|
|**10's complement BCD**|–|`1000 0001` (2 cifre)|
|**9's complement BCD**|–|`1000 0000` (2 cifre)|

**Vigtigt:** BCD bruges sjældent til negative tal i praksis – man bruger typisk et **separat fortegnsbit/byte** eller **10's complement**, hvis det skal være i samme BCD-format.