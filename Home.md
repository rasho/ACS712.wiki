# ACS712 biblioteka

Dobrodošli na wiki stranicu za ACS712 biblioteku! Ovde ćete pronaći detaljne informacije o korišćenju biblioteke za ACS712 strujne senzore u vašim Arduino projektima.

## Sadržaj

1. [Instalacija](#instalacija)
2. [Upotreba](#upotreba)
    - [Kreiranje objekta senzora](#kreiranje-objekta-senzora)
    - [Kalibracija senzora](#kalibracija-senzora)
    - [Očitavanje trenutne vrednosti struje](#očitavanje-trenutne-vrednosti-struje)
3. [Primer koda](#primer-koda)
4. [Prilagođavanje osetljivosti senzora](#prilagođavanje-osetljivosti-senzora)

## Instalacija

1. Preuzmite biblioteku: kliknite na zeleno dugme "Code" na GitHub stranici biblioteke i izaberite "Download ZIP" opciju.
2. U Arduino IDE, idite na "Sketch" -> "Include Library" -> "Add .ZIP Library" i izaberite preuzeti ZIP fajl biblioteke.
3. Biblioteka će se dodati u vašu Arduino IDE.

## Upotreba

### Kreiranje objekta senzora

Da biste koristili ACS712 biblioteku, prvo trebate kreirati objekat senzora sa odgovarajućim parametrima. Na primer:

```cpp
ACS712 sensor(A0, ACS712_20A);
```
Ovde je `A0` analogni pin na koji je senzor povezan, a `ACS712_20A` je model senzora.
### Kalibracija senzora
Pre nego što počnete koristiti senzor, preporučuje se kalibracija za postizanje tačnih rezultata. Biblioteka pruža dve metode za kalibraciju senzora:
* Za kalibraciju offset napona, koristite `calibrateOffset(numSamples)` metodu. numSamples predstavlja broj uzoraka koje želite koristiti za kalibraciju.
* Za kalibraciju osetljivosti senzora, koristite `calibrateSensitivity(knownCurrent, numSamples)` metodu. `knownCurrent` je poznata struja koju koristite za kalibraciju, a numSamples predstavlja broj uzoraka koje želite koristiti za kalibraciju.
### Očitavanje trenutne vrednosti struje
Da biste očitali trenutnu vrednost struje, koristite `getCurrent()` metodu. Na primer:
```
float current = sensor.getCurrent();
```
Metoda `getCurrent()` vraća trenutnu vrednost struje izmerenu senzorom.

## Primer koda
```cpp
#include <ACS712.h>

ACS712 sensor(A0, ACS712_20A);

void setup() {
  Serial.begin(9600);
  
  // Kalibracija senzora
  sensor.calibrateOffset(250);
  sensor.calibrateSensitivity(10.0, 250);
}

void loop() {
  float current = sensor.getCurrent();
  
  // Ispisivanje trenutne vrednosti struje na serijski monitor
  Serial.print("Trenutna vrednost struje: ");
  Serial.print(current);
  Serial.println(" A");
  
  delay(1000);
}
```
## Prilagođavanje osetljivosti senzora
U biblioteci su podržani različiti modeli senzora ACS712. Možete prilagoditi osetljivost senzora za određeni model koristeći metodu `setModel()`. Na primer: `sensor.setModel(ACS712_30A)`;. Molimo vas da proučite dokumentaciju ili specifikacije vašeg konkretnog modela senzora ACS712 kako biste pravilno postavili osetljivost.