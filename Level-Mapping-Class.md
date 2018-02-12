The following pages shows the functionalities supported by the LevelMapping class. LevelMapping class is a data structure that helps you construct LevelMapping hashmap in non painful way. The class support the following function:

| LevelMapping functions | Description |
| --- | --- |
| void addCharacterMapping(Character c, ArrayList<String> list) | Register a certain character with a list of sprites |
| Character getCharacter(ArrayList<String> data) | Return the corresponding character to a list of the sprites |
| ArrayList<String> getArrayList(Character data) | Return the list of sprites registered with the input character |
| HashMap<Character, ArrayList<String>> getCharMapping() | Return the constructed hashmap |
| void clearLevelMapping() | Clear the whole hashmap |