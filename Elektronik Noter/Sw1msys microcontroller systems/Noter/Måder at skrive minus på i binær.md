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