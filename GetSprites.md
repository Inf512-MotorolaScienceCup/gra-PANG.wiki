## GetSprites

```cpp
std::vector<Sprite*> Game::GetSprites(Sprite::Type type) {
    if (spriteMap.find(type) == spriteMap.end())
        return {};
    return spriteMap[type];
}
```