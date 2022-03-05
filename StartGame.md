## StartGame
Zeruje wynik poziomu oraz ustawia liczbę żyć. Wywołuje także funkcję RestartLevel, która czyści i tworzy od nowa poziom, przy pomocy Unspawn i Spawn. Na końcu ustawia stan na ACTIVE.

```cpp
void Game::StartGame() {
    score = 0;
    lives = 5;
    RestartLevel();
}
```