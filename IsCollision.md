## IsCollision
Funkcja znajdująca się w Sprite.cpp, odpowiada za sprawdzanie typów otrzymanych obiektów (czy jest to prostokąt (rectangle) czy koło (circle)) i uruchomienie odpowiedniej funkcji z biblioteki Raylib do sprawdzania kolizji. Zwraca ona True, gdy wykryta została kolizja lub False, gdy kolizja nie nastąpiła.
```cpp
bool IsCollision(const Sprite *s1, const Sprite *s2) {
    bool collision = false;

    if (s1->state == Sprite::State::ACTIVE && s2->state == Sprite::State::ACTIVE) {
        if (s1->position.type == Position::Type::RECTANGLE) {
            if (s2->position.type == Position::Type::RECTANGLE) {
                collision = CheckCollisionRecs(s1->position.hitBox(), s2->position.hitBox());
            }
            else {
                collision = CheckCollisionCircleRec(s2->position.center, s2->position.radius, s1->position.hitBox());
            }
        }
        else {
            if (s2->position.type == Position::Type::RECTANGLE) {
                collision = CheckCollisionCircleRec(s1->position.center, s1->position.radius, s2->position.hitBox());
            }
            else {
                collision = CheckCollisionCircles(s1->position.center, s1->position.radius, s2->position.center, s2->position.radius);
            }
        }
  }
  return collision;
}
```