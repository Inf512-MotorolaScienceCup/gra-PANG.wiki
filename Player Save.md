## Player::Save
Każda z klas pochodnych od Sprite korzysta z niej zapisując, odpowiedniej dla poszczególnych obiektów zmienne.
```cpp
void Player::Save(std::ofstream& s) {
    int t = static_cast<int>(type);
    Write(s, &t);
    position.Save(s);
    Write(s, &speed.x);
    Write(s, &speed.y);
    Write(s, &climbing);
    Write(s, &onIce);
    Write(s, &frameCounter);
}
```