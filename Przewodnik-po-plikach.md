## [main.c](https://github.com/EiT-EM-SiST-2023/RC-CAR/blob/main/main.c)
Tutaj znajdują się zmienne ``komend pilota``
```C
#define CMD_FORWARD   0x40
#define CMD_BACKWARD  0x41
#define CMD_LEFT      0x07
#define CMD_RIGHT     0x06
#define CMD_STOP      0x44
```
które **trzeba** zmienić na komendy swojego pilota. 
- Proces został opisany w ReadMe.md [Co jak nie zna się własnych komend pilota?](https://github.com/EiT-EM-SiST-2023/RC-CAR#idk_subsection)

### Zmiana prędkości autka
```C
#define SPEED_PERCENT  35
```
Zwiększenie lub zmniejszenie wartości `SPEED_PERCENT` odpowiednio zmieni prędkość jazdy autka

## [motor_control.h](https://github.com/EiT-EM-SiST-2023/RC-CAR/blob/main/motor_control.h)
### Zmiana tempa przyśpieszania Autka
```C
#define MOTOR_RAMP_STEP_PERCENT   5u   // o ile % zmieniamy przy jednym kroku (chodzi o soft start żeby nie było tego spike prądu)
#define MOTOR_RAMP_INTERVAL_MS    10u  // co ile ms wykonujemy krok rampy (chodzi o soft start żeby nie było tego spike prądu)
#define MOTOR_TIMEOUT_MS          250u // po ilu ms bez komendy -> stop (coast) (żeby auto nie odjechało wpizdu jak zgubi pilota)
```
```
dla jasności, 5u nie oznacza "5 mikro" ani "5 mikrosekund". To tylko sposób zapisu int'a
```
Pierwsze dwie linijki odpowiadają za tempo przyśpieszania
- Pierwsza linijka opisuje stopniowe zwiększanie prędkości (przyśpieszenie). Im większa wartość tym większe skoki prędkości co każdą ramkę i zwiększenie przyśpieszenia
  - Ale równocześnie zwiększa to ryzyko przepięć
- Druga linijka opisuje co ile `ms` wykonuje się zwiększenie prędkości. Im większa wartość tym bardziej oddalone są od siebie ramki i tym wolniejsze przyśpieszenie

> Najlepiej stosować ***większy*** interwał ramki `MOTOR_RAMP_STEP_PERCENT` i ***małą*** wartość zwiększania prędkości `MOTOR_RAMP_INTERVAL_MS` z każdą ramką. To powinno dać najgładsze przyśpieszenie

### Zamiana kierunku jazdy Autka
```C
#define MOTOR_LEFT_INVERT         0u
#define MOTOR_RIGHT_INVERT        0u
```
Jeżeli autko zamiast do przodu jedzie do tyłu, to zamień wartości `0u` na `1u`

## [motor_control.c](https://github.com/EiT-EM-SiST-2023/RC-CAR/blob/main/motor_control.c)
Jeżeli autko ściąga w bok (lewo lub prawo) mimo że ma jechać prosto
```C
    if (new_left != g_left.current) {
        g_left.current = new_left;
        apply_side_left(g_left.current);
    }
    if (new_right != g_right.current) {
        g_right.current = new_right;
        apply_side_right(g_right.current);
```
To można ustawić przykładowo
```C
g_right.current = new_right * 0.95;
```
W celu zmniejszenia prędkości silników po `prawej` stronie autka, jeżeli np. ściąga je w prawo.
