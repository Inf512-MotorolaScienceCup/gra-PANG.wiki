## AddWeapon
Tworzenie odpowiedniej broni i odgrywanie dźwięku.
```cpp
void Game::AddWeapon(float x, float y, int type) {
    switch (type) {
    case 1:
        weapon = new Weapon(this, x, y, Weapon::Kind::WEAPON1);
        spriteMap[Sprite::Type::WEAPON].push_back(weapon);
        sprites.push_back(weapon);
        PlaySound(audio[HARPUN]);
        break;
    case 2:
        if (laserCooldown)
            return;
        laserCooldown = 15;
        weapon = new Weapon(this, x, y, Weapon::Kind::WEAPON2);
        spriteMap[Sprite::Type::WEAPON].push_back(weapon);
        sprites.push_back(weapon);
        PlaySound(audio[LASER]);
        break;
    case 3:
        weapon = new Weapon(this, x, y, Weapon::Kind::WEAPON3);
        spriteMap[Sprite::Type::WEAPON].push_back(weapon);
        sprites.push_back(weapon);
        PlaySound(audio[HARPUN]);
        break;
    case 4:
        weapon = new Weapon(this, x, y, Weapon::Kind::WEAPON4);
        spriteMap[Sprite::Type::WEAPON].push_back(weapon);
        sprites.push_back(weapon);
        PlaySound(audio[MINE]);
        break;
    }
}
```