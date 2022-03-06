## FindLoadFiles
Znajduję zapisy gry oraz zwraca tablicę dla menu odczytu.
```cpp
std::vector<std::string> Game::FindLoadFiles() {
    std::vector<std::string> fileNames;

    for (int i = 1; i < 5; i++) {
        if (FileExists(TextFormat("saves/s%d.psf", i)))
            fileNames.push_back(TextFormat("Save %d", i));
    }
    if (fileNames.size() == 0)
        fileNames.push_back("No saves");

    return fileNames;
}
```