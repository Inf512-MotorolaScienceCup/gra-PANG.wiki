## Player::TimeLeft 

Funkcja odpowiada za czas trwania niewrażliwości po uderzeniu w przeciwnika. Odbywa się to za pomocą zliczania klatek.
```cpp
bool Player::timeLeft() {
    if (frameCounter > 60 * 4) {
        frameCounter = 0;
        return true;
    }
    frameCounter++;
    return false;
}
```