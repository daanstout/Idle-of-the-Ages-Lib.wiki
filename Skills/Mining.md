# Mining

Mining is the act of mining ore from ore deposits.  
They way mining works is that you have a mine that goes down into the earth. The higher the mining level, the deeper you can go.  
Each ore has a depth and a range.
- The depth is how deep you need to be to get to the ore's optimal depth
- The range is how much you can deviate from the ore's depth value to still mine the ore.

When mining, you select two values. A depth and range value.
- The depth is how deep you mine.
- The range is how much you deviate from the depth in terms of ore you can find.

When determing which ore you can mine, the mining depth is compared to the ore's depth. Then, both the mining range and ore's range are compared. The ore's range is clamped to the mining range, and if the ore's range still falls within the mining range, that ore can be mined.

Examples:

Ore depth = 10, range = 5
This ore can be mined between depths 5 and 15, with an optimal depth of 10

| Mining Depth | Mining Range | Can ore be mined? | Effective Mine Range | Effective Ore Range |
| :-: | :-: | :-: | :-: | :-: |
| 5 | 5 | Yes | 0-10 | 5-15 |
| 5 | 3 | Yes | 2-8 | 7-13 |
| 5 | 1 | No | 4-6 | 9-11 |
| 10 | 0 | Yes | 10-10 | 10-10 |
| 9 | 0 | No | 9-9 | 10-10 |
| 14 | 2 | Yes | 12-16 | 8-12 |
| 15 | 2 | No | 13-17 | 8-12 |
| 16 | 7 | Yes | 9-23 | 5-15 |
| 25 | 12 | Yes |  13-37 | 5-15 |
