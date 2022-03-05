## Player::Draw
Tekstura Playera jest podzielona na klatki. Wyświetlanie odpowiedniej klatki realizowane jest za pomocą Rayliba, który umożliwia wyświetlanie jedynie wycinka większej całości. To jak duży ma to być wycinek ustalane jest w konstruktorze przez zmienne moveRigthRec, moveLeftRec, standRec, MoveUpRec oraz hurtRec. Do pokazanie wycinka używane są stany (ACTIVE, FINISHING oraz FINISHED), podobnie jak w Game, a także przy pomocy Direction odziedziczonym od klasy Sprite. Klatka zmienia się co piątą klatkę, dla odpowiedniego efektu.
```cpp
void Player::Draw() {
    if (frameCounter) {
        if (timeLeft()) {
            color = WHITE;
            changeColor = 0;
        } else {
            if (changeColor <= 5)
                color = DARKGRAY;
            else
                color = WHITE;
            changeColor++;
            if (changeColor >= 10)
                changeColor = 0;
        }
    }

    if (state == State::FINISHING) {
        if (hurtRec.x < 64.0 * 5)
            DrawTextureRec(spriteSheet, hurtRec, {position.rectangle.x, position.rectangle.y}, color);
        if (hurtRec.x == 64.0 * 5 && cooldown % 5 == 0)
            DrawTextureRec(spriteSheet, hurtRec, {position.rectangle.x, position.rectangle.y}, color);

        if (cooldown % 5 == 0) {
            if (hurtRec.x < 64.0 * 5)
                hurtRec.x += 64;
        }
        cooldown++;
    }
    if (direction == Direction::RIGHT) {
        DrawTextureRec(spriteSheet, moveRightRec, { position.rectangle.x, position.rectangle.y }, color);
        if (cooldown % 5 == 0) {
            moveRightRec.x = (moveRightRec.x < 64.0 * 8) ? moveRightRec.x + 64 : 0;
        }
        cooldown++;
    } else if (direction == Direction::LEFT) {
        DrawTextureRec(spriteSheet, moveLeftRec, { position.rectangle.x, position.rectangle.y }, color);
        if (cooldown % 5 == 0) {
            moveLeftRec.x = (moveLeftRec.x < 64.0 * 8) ? moveLeftRec.x + 64 : 0;
        }
        cooldown++;
    } else if (direction == Direction::UP || direction == Direction::DOWN) {
        DrawTextureRec(spriteSheet, moveUpRec, {position.rectangle.x, position.rectangle.y}, color);
        if (cooldown % 5 == 0) {
            moveUpRec.x = (moveUpRec.x < 64.0 * 8) ? moveUpRec.x + 64 : 0;
        }
        cooldown++;
    } else if (climbing) {
        DrawTextureRec(spriteSheet, moveUpRec, { position.rectangle.x, position.rectangle.y }, color);
    } else {
        DrawTextureRec(spriteSheet, standRec, {position.rectangle.x, position.rectangle.y}, color);
        cooldown = 0;
    }
}

```