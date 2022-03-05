## Klasa Ladder
Odpowiada za drabinę w grze. Przy tworzeniu podaje się liczbę elementów z jakich się składa, a także zmienną distanceToGround. Odpowiada za ustalenie strefy przejściowej na drabinie. Gracz będąc w niej, jest w stanie przejść obok drabiny niezaczepiając się o nią lub na nią wejść. Gdy jesteśmy na drabinie strefa ta pozwala nam na łatwe zejście. Zmienna ta jest nieco błędnie nazwa, gdyż w rzeczywistości oznacza długość drabiny jaką gracz jest w stanie zasłonić swych HitBoxem w momencie znajdowanie się na ziemi. Rysowanie drabiny odbywa się w pętli, a tekstura jest rysowana dla każdego jej elementu.
```cpp
class Ladder : public Sprite {
public:
    Ladder(Game *game, float x, float y, int numElements, float distanceToGround);
    Ladder(Game* game, std::ifstream&);
    virtual void Draw();
    virtual void Save(std::ofstream&);
    float distanceToGround;

private:
    Texture2D* texture;
    int numElements;
};

Ladder::Ladder(Game *game, float x, float y, int numElements, float distanceToGround)
    : Sprite(game, Position(x, y, game->textures[LADDER].width, numElements * game->textures[LADDER].height), Type::LADDER), numElements(numElements),
      texture(&game->textures[LADDER]), distanceToGround(distanceToGround) {
}

Ladder::Ladder(Game *game, std::ifstream& s)
    : Sprite(game, s, Type::LADDER), texture(&game->textures[LADDER]) {
    Read(s, &numElements);
    Read(s, &distanceToGround);
}

void Ladder::Draw() {
    for (int i = 0; i < numElements; i++) {
        DrawTexture(*texture, position.rectangle.x, position.rectangle.y + i * texture->height, WHITE);
    }
}

void Ladder::Save(std::ofstream& s) {
    Write(s, &type);
    position.Save(s);
    Write(s, &numElements);
    Write(s, &distanceToGround);
}
```