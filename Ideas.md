# Rough ideas that might not make it into the game:

## Mining

- Instead of providing ore, mining instead provides "Ore Chunks" which have a random disposition of ores based on the mining level and range.  
these chunks can:
    - Be broken up and sorted into pure ore chunks of their respective ore
    - Be smolten and fill up bars for each ore, providing a bar when it is filled


- Mined ores will have a purity level. This level is randomly decided, with influences from the range used in mining, meaning mining for specific ore with no range will yield purer ore.
    - To calculate the ore's purity, we can use a sigmoid function that returns a value between 0 and 1, so we can just combine values in the input and always have a percentage value. Rough estimates on what value becomes what purity:
        - 0-0.5 -> Poor
        - 0.5-0.75 -> Normal
        - 0.75-0.875 -> Good
        - 0.875-0.9375 -> Great
        - 0.9375-1 -> Perfect

## Smithing

- If ores have a purity level, this purity level can have an impact on the results of the bars, meaning each bar is slightly different. This would require a rethinking on how to store bars, as with the simplest solution, they won't stack, but we also don't want to have 10 different iron bars in the player's inventory.
    - Instead, we can see a bar as a container, containing the different bars within it. When smithing, we can eather just always use the most pure bar, or we can select specific bars.
    - We can also have a set number of purities. So intead of a purity percentage, it would be something like:
        - Poor
        - Normal
        - Good
        - Great
        - Perfect
    - This can simplify the storage solution, as we can use the metadata field to indicate how many of each purity we have. We can also expand the Item class with a Quality field, which can be used by other stuff as well.
- Giving bars different stats based on the purity of the ore (and maybe some other stuff), we can give another level to min-max the weapons.
- Ore purity can be improved before smelting it by combining multiple ores of the same purity to create an ore of the next purity. An example of requiring 5 ore to go to the nest level requires 625 poor ore for 1 perfect ore. This value can be tweaked.


## Raiding (combat skill)

- Raid other npc townships and get raided by them.