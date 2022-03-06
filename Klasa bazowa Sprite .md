## Klasa bazowa Sprite

```cpp
class Sprite {
public:
    enum class Type {
        PLAYER,
        BLOCK,
        ENEMY,
        WEAPON,
        LADDER,
        POWERUP,
        ICE,
        CRAB
    } type;

    enum class Direction {
        NONE,
        UP,
        DOWN,
        LEFT,
        RIGHT
    } direction = Direction::NONE;

    enum class State {
        ACTIVE,
        FINISHING,
        FINISHED
    } state;

    Position position;
    Game* game;

    Sprite(Game* game, const Position& position, Type type);
    virtual ~Sprite() {}

    virtual void Draw() = 0;

    virtual void Move() {}
    virtual void Collision(Sprite* sprite) {}
    virtual void Save(std::ofstream&) {}
};

Sprite::Sprite(Game *game, const Position &position, Type type)
    : game(game), position(position), type(type), state(State::ACTIVE) {
}
```