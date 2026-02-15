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
### Mostki H
Mostki H są zasilane bezpośrednio z BMS ( 18650 Li-Ion x 4 ==> `16~V`) i działają w zakresie `6 - 27 V`
- Sterowane są PWM o wypełnieniu 35% by z 16V otrzymać 5V RMS, które zasila silniki działające w zakresie `4 - 6 V`.

na `Enable` na mostkach ma być podłączone `5V` ze stabilizatora `LM7805` płytki

## IR NEC reciever 
Ma podłączone napięcie 5V na pullup

## Płytka
Płytka jest zasilana ze stabilizatora napięcia `LM7805` podłączonego na `output 5V` `Arduino`
> Wykonawca nie zaleca takiego rozwiązania, zamiast tego powinno się zasilać płytkę poprzez pin `V_{in}` z wbudowanym stabilizatorem.
