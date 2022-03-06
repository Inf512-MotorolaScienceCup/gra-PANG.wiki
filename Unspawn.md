## Unspawn
Usuwa wszystkie Sprite’y z tablicy oraz czyści mapę.

```cpp
void Game::Unspawn() {
    std::for_each(begin(sprites), end(sprites), [](Sprite *s) {
        delete s;
    });
    sprites.clear();
    spriteMap.clear();
}
```