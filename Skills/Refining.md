# Refining

Idea: Add Refining skill

Ore obtained through mining needs to be refined to become workable. Refining the raw ore makes it into "pure" ingots that can be worked in other skills. Refining ore also grants small quantities of other ores and can be an early way to get certain resources.


How would refining work:

Refining works by building a refining set up. Each part takes in the output of the last part and processes it in a certain way. By upgrading the refining building, more parts can be unlocked, which either grant new processes, or more efficient ways to do existing processes.


Parts:
- Crusher
    - What:
        - Crushes the input into smaller parts
    - Input:
        - Large Rocks
        - Ore Chunks
    - Output:
        - Ore Pebbles
- Pulverizer
    - What:
        - Pulverizes the input into fine dust
    - Input:
        - Ore Chunks
        - Ore Pebbles
    - Output:
        - Ore Dust
- Magnet
    - What:
        - Removes magnetic metal from dust
    - Input:
        - Ore Dust
    - Output:
        - Magnetic metal dust
        - Nonmagnetic metal dust
- Furnace
    - What:
        - Smelts input into liquid form
        - Can be set to different temperatures
    - Input:
        - Ore Chunks
        - Ore Pebbles
        - Ore Dust
    - Output:
        - Liquid Metal
- Blast Furnace
    - What:
        - Smelts input into liquid form
        - Can be set to different temperatures
        - Can be set to higher temperatures than the Furnace
    - Input:
        - Ore Chunks
        - Ore Pebbles
        - Ore Dust
        - Coal Source
    - Output:
        - Liquid Metal
- Sieve
    - What:
        - Allows for sifting input based on certain properties
    - Input:
        - Ore Chunks
        - Ore Pebbles
        - Ore Dust
    - Output:
        - Input type but sifted based on properties
- Caster
    - What:
        - Allows for casting liquid metal into ingot form
    - Input:
        - Liquid Metal
    - Output:
        - Metal Ingots
- Chemical Mixer
    - What:
        - Allows for mixing chemicals into the ore for filtering and processing.
    - Input:
        - Ore Chunks
        - Ore Pebbles
        - Ore Dust
        - Chemicals
    - Output:
        - Ore Chunks
        - Ore Pebbles
        - Ore Dust
        - Ore Sludge
        - Chemicals
- Chemical Washer
    - What:
        - Allows for washing chemical sludge to get pure metal dust
    - Input:
        - Ore Sludge
    - Output:
        - Pure metal Dust




Materials:
- Ore Chunks:
    - This is what is mined in the Mining skill. This can be either directly molten and cast into ingots, or processed to increase the gain.
- Ore Pebbles:
    - This is an intermediate product that allows for faster melting and can produce a higher yield as well. it also makes it easier to process it further
- Ore Dust:
    - This is an intermediate product that allows for faster melting and can produce a higher yield as well. It also allows for fine sifting into different products.
- Ore Sludge:
    - This is an intermediate product that can be further cleaned to get higher yields.
- Pure Metal Dust:
    - This is an intermediate product that allows for faster melting and can produce a higher yield as well. it cannot be further filtered.
- Liquid Metal:
    - This is an intermediate product that is the result of smelting. It can be casted into ingots. It cannot be filtered.
- Ingots:
    - The result object and what is put into the storage.


| Machine | Goal | 
| --- | --- |
| Crusher | Crush Ore |
| Pulverizer | Pulverize Ore | 
| Magnet | Filter magnetic Metals |
| Furnace | Melt Ore |
| Blast Furnace | Melt Ore |
| Sieve | Filter Ore |
| Caster | Create Ingots |
| Chemical Mixer | Filter Ore |
| Chemical Washer | Wash Sludge |






Comminution (Particle Size Reduction)
- Crushing (Large chunks)
- Grinding (Smaller chunks or slurries)

Sizing (Seperation of Particles by Classification)
- Screening
- Rotating Trommel

Concentration
- Gravity Seperation
- 

Dewatering (Solid/Liquid Seperation)