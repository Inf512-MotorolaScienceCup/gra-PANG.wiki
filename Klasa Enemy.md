## Klasa Enemy
Odpowiada za piłeczki do niszczenia. Wyróżnia się 4 typy piłeczek, każda o różnej wielkość, gdzie BALL1 jest największa a BALL4 najmniejsza. 
Tekstury ustawiane są statycznie dla klasy. Jest wyświetlana na środku kulki z korektą na rozmiary tekstury. 
Prędkości zależne są od typu piłeczek. Oprócz prędkości x i y, wyróżnia się także maxSpeedY. Zmienna ta odpowiada za prędkość nadawaną piłeczce po odbiciu się od Blocku. 
Dla bezpieczeństwa, w razie wylecenia piłeczki poza obręby planszy piłeczka jest niszczona.
Kolizja z Blockiem realizowana jest na zasadzie podobnej do tej w Player’rze. Dla kolizji z bronią uruchamiana jest funkcja duality, która tworzy dwie nowe kulki. Przy kolizji z graczem piłka jest niszczona (funkcja DrawFinish).
```cpp
class Enemy : public Sprite {
public:
    enum Kind {
        BALL1,
        BALL2,
        BALL3,
        BALL4,

        NUM_KINDS
    };
    static Enemy* create(Game *game, float x, float y, Kind kind, int heading);

    Enemy(Game *game, float x, float y, float radius, Kind kind, int heading);
    Enemy(Game* game, std::ifstream&);

    virtual void Draw();
    virtual void Move();
    virtual void Collision(Sprite*);
    virtual void Save(std::ofstream&);

    void DrawFinish();
    void duality(Sprite*);

private:
    Game * game;
    static Texture2D spriteSheet[NUM_KINDS];
    static Texture2D spriteExplode[NUM_KINDS];
    Rectangle stand;
    Rectangle standExplode;
    Color color;
    Vector2 speed = { 0, 0 };
    int cooldown = 0;
    float maxSpeedY;
    float gravity = 0.3f;
    float sizeX;
    float sizeY;
    Kind kind;
    int frameNumber = 0;
    bool collision = false;
};

Enemy* Enemy::create(Game* game, float x, float y, Kind kind, int heading) {
    if (!spriteSheet[BALL1].id) {
        spriteSheet[BALL1] = game->textures[BALL_1];
        spriteSheet[BALL2] = game->textures[BALL_2];
        spriteSheet[BALL3] = game->textures[BALL_3];
        spriteSheet[BALL4] = game->textures[BALL_4];
    }
    if (!spriteExplode[BALL1].id) {
        spriteExplode[BALL1] = game->textures[EXPLOSION];
        spriteExplode[BALL2] = game->textures[EXPLOSION];
        spriteExplode[BALL3] = game->textures[EXPLOSION];
        spriteExplode[BALL4] = game->textures[EXPLOSION];
    }


    switch (kind) {
        case BALL1:
            return new Enemy(game, x, y, spriteSheet[BALL1].height / 2.0f, BALL1, heading);
        case BALL2:
            return new Enemy(game, x, y, spriteSheet[BALL2].height / 2.0f, BALL2, heading);
        case BALL3:
            return new Enemy(game, x, y, spriteSheet[BALL3].height / 2.0f, BALL3, heading);
        case BALL4:
            return new Enemy(game, x, y, spriteSheet[BALL4].height / 2.0f, BALL4, heading);
        default: return 0;
    }
}

Enemy::Enemy(Game* game, float x, float y, float radius, Kind kind, int heading)
        : game(game), Sprite(game, Position(x, y, radius), Type::ENEMY), color(WHITE), sizeX(radius * 2), sizeY(radius * 2), kind(kind) {
    stand = { 0.0f, 0.0f, sizeX, sizeY };
    standExplode = { 0.0f, 0.0f, spriteExplode[kind].width / 12.0f, /*sizeY*/47 };
    switch (kind) {
    case BALL1:
        speed.x = 2.2f;
        maxSpeedY = 43 * gravity;
        break;
    case BALL2:
        speed.x = 1.8f;
        maxSpeedY = 39 * gravity;
        break;
    case BALL3:
        speed.x = 1.6f;
        maxSpeedY = 35 * gravity;
        break;
    case BALL4:
        speed.x = 1.4f;
        maxSpeedY = 32 * gravity;
        break;
    }
    speed.x *= heading;
    speed.y = -5;
}

Enemy::Enemy(Game *game, std::ifstream& s) 
    : game(game), Sprite(game, s, Type::ENEMY) {
    Read(s, &speed);
    Read(s, &kind);
    Read(s, &maxSpeedY);
    Read(s, &collision);
    
    if (!spriteSheet[BALL1].id) {
        spriteSheet[BALL1] = game->textures[BALL_1];
        spriteSheet[BALL2] = game->textures[BALL_2];
        spriteSheet[BALL3] = game->textures[BALL_3];
        spriteSheet[BALL4] = game->textures[BALL_4];
    }
    if (!spriteExplode[BALL1].id) {
        spriteExplode[BALL1] = game->textures[EXPLOSION];
        spriteExplode[BALL2] = game->textures[EXPLOSION];
        spriteExplode[BALL3] = game->textures[EXPLOSION];
        spriteExplode[BALL4] = game->textures[EXPLOSION];
    }
    
    sizeX = spriteSheet[kind].height;
    sizeY = spriteSheet[kind].height;

    standExplode = { 0.0f, 0.0f, spriteExplode[kind].width / 12.0f, 47 };
    stand = { 0.0f, 0.0f, sizeX, sizeY };
}

void Enemy::Draw() {
    if (state == State::ACTIVE)
            DrawTextureRec(spriteSheet[kind], stand, { position.center.x - sizeX / 2, position.center.y - sizeY / 2 }, WHITE);
    else if (state == State::FINISHING)
        DrawFinish();
}

void Enemy::Move() {
    if (state != State::ACTIVE || game->stopTime)
        return;

    if (position.center.x < 10 || position.center.x > game->screenWidth - 10 || position.center.y < 5 || position.center.y > game->screenHeight - 5)
        state = State::FINISHING;

    speed.y += gravity;

    position.center.x += speed.x;
    position.center.y += speed.y;
}

void Enemy::Collision(Sprite* sprite) {
    if (sprite->type == Sprite::Type::BLOCK) {
        collision = CheckCollisionCircleRec({position.center.x, position.center.y - speed.y}, position.radius, sprite->position.hitBox());
        if (collision) {
            if (speed.x > 0) {
                speed.x *= -1;
                position.center.x = sprite->position.rectangle.x - position.radius - 1;
            } else {
                speed.x *= -1;
                position.center.x = sprite->position.rectangle.x + sprite->position.rectangle.width + position.radius + 1;
            }
        } else {
            if (speed.y > 0) {
                speed.y = -maxSpeedY;
                position.center.y = sprite->position.rectangle.y - position.radius - 1;
            } else {
                speed.y = maxSpeedY / 3;
                position.center.y = sprite->position.rectangle.y + sprite->position.rectangle.height + position.radius + 1;
            }
        }
        if (!game->stopTime)
            PlaySoundMulti(game->audio[BALL_BOUNCE]);
    } else if (sprite->type == Sprite::Type::WEAPON) {
        duality(sprite);
    } else if (sprite->type == Sprite::Type::PLAYER) {
        DrawFinish();
    }
}

void Enemy::Save(std::ofstream& s) {
    Write(s, &type);
    position.Save(s);
    Write(s, &speed);
    Write(s, &kind);
    Write(s, &maxSpeedY);
    Write(s, &collision);
}

void Enemy::DrawFinish() {
    DrawTextureRec(spriteExplode[kind], standExplode, { position.center.x - sizeX / 2, position.center.y - sizeY / 2 }, WHITE);
    switch (kind) {
    case Kind::BALL1:
        DrawText("100", position.center.x, position.center.y, 20, WHITE);
        break;
    case Kind::BALL2:
        DrawText("200", position.center.x, position.center.y, 20, WHITE);
        break;
    case Kind::BALL3:
        DrawText("300", position.center.x, position.center.y, 20, WHITE);
        break;
    case Kind::BALL4:
        DrawText("400", position.center.x, position.center.y, 20, WHITE);
        break;
    }

    if (cooldown % 5 == 0)
        standExplode.x += standExplode.width;

    if (standExplode.x >= spriteExplode[kind].width)
        state = State::FINISHED;

    cooldown++;
}

void Enemy::duality(Sprite* sprite) {
    Kind newKind;
    switch (kind) {
        case Kind::BALL1:
            newKind = Kind::BALL2;
            game->Spawn(Enemy::create(game, sprite->position.rectangle.x + sprite->position.rectangle.width + position.radius + 1, position.center.y, newKind, 1));
            game->Spawn(Enemy::create(game, sprite->position.rectangle.x - position.radius - 1, position.center.y, newKind, -1));
            game->AddScore(100);
            break;
        case Kind::BALL2:
            newKind = Kind::BALL3;
            game->Spawn(Enemy::create(game, sprite->position.rectangle.x + sprite->position.rectangle.width + position.radius + 1, position.center.y, newKind, 1));
            game->Spawn(Enemy::create(game, sprite->position.rectangle.x - position.radius - 1, position.center.y, newKind, -1));
            game->AddScore(200);
            break;
        case Kind::BALL3:
            newKind = Kind::BALL4;
            game->Spawn(Enemy::create(game, sprite->position.rectangle.x + sprite->position.rectangle.width + position.radius + 1, position.center.y, newKind, 1));
            game->Spawn(Enemy::create(game, sprite->position.rectangle.x - position.radius - 1, position.center.y, newKind, -1));
            game->AddScore(300);
            break;
        default:
            game->AddScore(400);
            break;
        }
    state = State::FINISHING;
    cooldown = 0;
    PlaySound(game->audio[BALL_BREAKING]);
    game->AddPowerup(position.center.x, position.center.y);
}
```