## Testy

Skorzystaliśmy z testów w Visual Studio 2022.

### Testy jednostkowe

Deklaracje testów jednostkowych znajdują się w pliku "Tests.h". Funkcje noszą nazwy "Test + nazwa testowanej funkcji". Same testy znajdują się w pliku Tests.cpp. Aby przeprowadzić test należy wywołać jedną z przygotowanych funkcji testujących w pliku "Pang.cpp" tuż po stworzeniu obiektu game. Na przykład:

```cpp
#include "Game.h"
#include "Tests.h"

int main()
{
    Game game;
    
    // TUTAJ WYWOŁYWAĆ TESTY np. wywołać funkcję
    // TestDraw();
    // żeby przetestować funkcję Draw

    TestDraw();

    
    return game.MainLoop();
}
```
