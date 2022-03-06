## Spawn
Funkcja odpowiadająca za tworzenie planszy, uruchamianie muzyki dla poziomu oraz ustawienia czasu końca poziomu. Wywołuje ona SpawnLevel, która w zależności od wybranego poziomu tworzy odpowiednie Sprite’y oraz ustawia muzykę, tło oraz czas na przejście poziomu.
Druga funkcja Spawn (przyjmująca argument) dodaje podanego Sprite’a do tablicy oraz do mapy.

```cpp
void Game::Spawn() {
    Spawn(new Block(this, 0, 0, screenWidth, wallThickness, Block::Kind::WALL));
    Spawn(new Block(this, 0, panelHeight + wallThickness, screenWidth, wallThickness, Block::Kind::WALL));
    Spawn(new Block(this, 0, screenHeight - wallThickness, screenWidth, wallThickness, Block::Kind::WALL));
    Spawn(new Block(this, 0, 0, wallThickness, screenHeight, Block::Kind::WALL));
    Spawn(new Block(this, screenWidth - wallThickness, 0, wallThickness, screenHeight, Block::Kind::WALL));

    weaponType = 1;
    shootingLeft = 0;
    speedBoost = 1;

    SpawnLevel();

    if (backMusic != NUM_MUSIC)
        PlayMusicStream(music[backMusic]);

    endLevelTime = std::time(nullptr) + levelTime;
}
```