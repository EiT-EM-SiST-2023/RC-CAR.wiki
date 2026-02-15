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
- Proces został opisany w ReadMe.md [Co jak nie zna się własnych komend pilota?](https://github.com/EiT-EM-SiST-2023/RC-CAR/blob/main/README.md#co-jak-nie-zna-si%C4%99-w%C5%82asnych-komend-pilota)

## [motor_control.h](https://github.com/EiT-EM-SiST-2023/RC-CAR/blob/main/motor_control.h)
Tutaj można edytować tempo przyśpieszania autka
```C
#define MOTOR_RAMP_STEP_PERCENT   5u   // o ile % zmieniamy przy jednym kroku (chodzi o soft start żeby nie było tego spike prądu)
#define MOTOR_RAMP_INTERVAL_MS    10u  // co ile ms wykonujemy krok rampy (chodzi o soft start żeby nie było tego spike prądu)
#define MOTOR_TIMEOUT_MS          250u // po ilu ms bez komendy -> stop (coast) (żeby auto nie odjechało wpizdu jak zgubi pilota)
```
Pierwsze dwie linijki odpowiadają za tempo przyśpieszania
- Pierwsza linijka opisuje stopniowe zwiększanie przyśpieszenia. Im większa wartość tym większe skoki prędkości co każdą ramkę i zwiększenie przyśpieszenia
  - Ale równocześnie zwiększa to ryzyko przepięć
- Druga linijka opisuje co ile `us` wykonuje się zwiększenie przyśpieszenia. Im większa wartość tym bardziej oddalone są od siebie ramki zwiększające przyśpieszenie i tym wolniejsze przyśpieszenie

W praktyce dobrze jest mały interwał ramki i małą wartość zwiększania przyśpieszenia z każdą ramką. **To powinno dać najgładsze przyśpieszenie**