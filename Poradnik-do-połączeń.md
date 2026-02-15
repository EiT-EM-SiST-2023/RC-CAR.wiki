# Schemat elektryczny układu

<img alt="image" src="https://github.com/user-attachments/assets/081cafd4-546e-4748-a6e2-5ecd979da68c" />

### Główne części układu:
- Na lewo moduł zasilający płytkę arduino wraz z detektorem podczerwieni
- Na prawo zasilanie mostków H i stabilizatory napięciowe

## UWAGA
Pomiędzy masą `BMS` a `Arduino` włączono rezystor **220 Ω**, **nie jest to konieczne do działania układu**
- Zamiast 220 Ω można dać rezystor o innej wartości np. 50,100 lub 400 Ω itp. 
Rezystor ten ogranicza prądy wyrównawcze w obwodzie masy.

## Zasilanie
Całe urządzenie zasilane jest z 4 akumulatorów litowo-jonowych 13400 podłączonych do stabilizatora `LM7812`.
## Płytka
Płytka jest zasilana ze stabilizatora napięcia `LM7805` podłączonego na `output 5V` `Arduino`
> Wykonawca nie zaleca takiego rozwiązania, płytkę powinno zasilać się poprzez pin `V_in` z wbudowanym stabilizatorem.
### Mostki H
Zasilane bezpośrednio ze stabilizatora napięcia LM7812 i działają w zakresie `6 - 27 V`
- Sterowane są PWM o wypełnieniu 35% by z 12V otrzymać 5V RMS, które zasila silniki działające w zakresie `4 - 6 V`.

Na pin `Enable` na mostkach podłączone jest 5V ze stabilizatora `LM7805`, w rozwiązaniu przemysłowym logika mostka byłaby zasilana z pinu "5V" na płytce arduino.

## IR NEC reciever 
Wyjście z odbiornika ma podłączony rezystor podciągajacy o wartości 20kΩ. Odbiornik pracuje w **odwrotnej logice** gdzie stan spoczynkowy to 5V na wyjściu.


