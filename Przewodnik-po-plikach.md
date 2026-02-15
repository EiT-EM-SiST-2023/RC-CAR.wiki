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

### Autko ściąga na lewo lub prawo?
```C
            if (f.command == CMD_FORWARD) {
                motor_set_target(+SPEED_PERCENT, +SPEED_PERCENT);
            } else if (f.command == CMD_BACKWARD) {
                motor_set_target(-SPEED_PERCENT, -SPEED_PERCENT);
            } else if (f.command == CMD_LEFT) {
                // obrót w miejscu
                motor_set_target(-SPEED_PERCENT, +SPEED_PERCENT);
            } else if (f.command == CMD_RIGHT) {
                motor_set_target(+SPEED_PERCENT, -SPEED_PERCENT);
            } else if (f.command == CMD_STOP) {
                motor_set_target(0, 0);
```
Należy ustawić dla każdej komendy (poza `STOP`) po lewej lub prawej stronie (zależnie w jakim kierunku ściąga autko) mnożnik zmniejszający prędkość dla silników po danej stronie autka.

np.
```C
if (f.command == CMD_FORWARD) {
  motor_set_target(+SPEED_PERCENT, +SPEED_PERCENT * 0.95);
```
Sprawi, że jadąc prosto, autko będzie delikatnie skręcać w prawo.
> warto dać ten mnożnik w reszcie sterów po to by było równomierna prędkość silniczków po obu stronach.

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