## Budowa projektu

#### Spis treści
- [Środowisko](#env)
- [Biblioteka](#lib)
- [Zawartość katalogów gry](#dirs)

---

<a name="env"/>

### Środowisko

Wybraliśmy język c++, gdyż był większości nam najlepiej znany oraz łatwo w nim znaleźć materiały edukacyjne w razie problemów w trakcie prac. Prace prowadziliśmy w Visual Studio 2022, a jako domyślną platformę naszej aplikacji wybraliśmy system Windows 10. Do zbudowania projektu potrzebny jest kompilator c++ np. Microsoft Visual C++. Oprócz kompilatora potrzebny jest również program CMake. Aby upewnić się, że program CMake jest zainstalowany należy wykonać w termnalu polecenie "cmake --version". Jeśli polecenie nie zostanie znalezione należy zmienić zmienne środowiskowe i do zmiennej PATH dodać ścieżkę do pliku cmake.exe. Do budowania projektu stworzyliśmy plik "build.bat", który automatycznie wywołuje odpowiednie komendy i tworzy odpowiednie pliki w katalogu build.

---

<a name="lib"/>

### Biblioteka

Zdecydowaliśmy się na zastosowanie biblioteki c++ o nazwie „raylib” (oficjalna strona projektu-https://www.raylib.com/). Powodem, dla którego ją wybraliśmy jest jej prostota oraz liczne przykłady zastosowania jej dostępne na stronie w zakładce „example”. Pozwoliło nam to na możliwie szybkie nauczenie się korzystania z niej. Biblioteka jest bogata w funkcję, które pozwoliły nam na zaoszczędzenie wiele czasu, gdyż nie musieliśmy tworzyć wszystkiego w pełni od zera.

---

<a name="dirs"/>

### Zawartość katalogów gry

W głównym katalogu gry znajdują się
```sh
│
┣━ 📁 raylib - katalog z plikami zastosowanej biblioteki.
┣━ 📁 Pang - katalog z grafikami, dźwiękami zastosowanymi w grze oraz z pliki z programem samej gry.
│   ┣━ 📁 saves - katalog z zapisami rozgrywek gracza
│   ┣━ 📁 res - grafiki i dźwięki
│   ┗━ 📁 Debug - ???
┣━ 📁 Debug - plik wykonywalny
┗━ 📄 CMakeLists.txt - plik do budowania programu
```
