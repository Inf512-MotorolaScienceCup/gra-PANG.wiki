## FindSaveFiles
Znajduję zapisy gry oraz zwraca tablicę dla menu odczytu.
```cpp
std::vector<std::string> Game::FindSaveFiles() {
    std::vector<std::string> fileNames;
    numFiles = 0;

    for (int i = 1; i < 5; i++) {
        if (FileExists(TextFormat("saves/s%d.psf", i))) {
            fileNames.push_back(TextFormat("Save %d", i));
            numFiles++;
        } else
            fileNames.push_back("Empty slot");
    }
    return fileNames;
}
```