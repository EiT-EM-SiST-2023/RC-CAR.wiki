# Schemat elektryczny układu

<img alt="Circuit Schematic" src="https://github.com/user-attachments/assets/9c9a2053-5da8-43d0-a635-9f1ff5b7316c" />

### Główne części układu:
- Na lewo moduł zasilający pilot
- Na prawo moduł `Mostków H`, `Zasilania` i `główne sterowanie układu` 

## UWAGA
Pomiędzy masą `BMS` a `Arduino` włączono rezystor **220 Ω**, **konieczny do działania układu.**
- Zamiast 220 Ω można dać rezystor o innej wartości np. 50,100 lub 400 Ω itp. 
Istotne jest to by nie było tam zwarcia.

## Zasilanie
### Mostki 
Mostki są zasilane BMS'em za pomocą PWM'a o wypełnieniu 35%**
Napięcie 16~V z BMS jest wtedy redukowane do 5V RMS.\
>Nie jest to dobre rozwiązanie jeżeli użyte silniki są bardzo wrażliwe na przepięcia.

na `Enable` na mostkach ma być podłączone `5V` ze stabilizatora `LM7805` płytki

## IR NEC reciever 
Ma podłączone napięcie 5V na pullup**

## Płytka
Płytka jest zasilana ze stabilizatora napięcia `LM7805` podłączonego na `output 5V` `Arduino`
> Nie zaleca się takiego rozwiązania i zmiast tego powinno się zasilić płytkę poprzez `input 7V` 
