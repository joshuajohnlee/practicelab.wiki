## Connections

| Device      | Connected Device | Start Port   | End Port     | Cable            |
| ----------- | ---------------- | ------------ | ------------ | ---------------- |
| EdgeRouter  | Router01         | Serial 0/3/0 | Serial 0/3/0 | Serial           |
| Router01    | Switch01         | Gig 0/0      | Gig 0/1      | Copper Straight  |
| Router01    | Switch01         | Gig 0/1      | Gig 0/2      | Copper Straight  |
| Switch01    | Switch02         | Fa 0/23      | Fa 0/23      | Copper Crossover |
| Switch01    | Switch02         | Fa 0/24      | Fa 0/24      | Copper Crossover |
| Switch02    | Switch03         | Fa 0/20      | Fa 0/20      | Copper Crossover |
| Switch02    | Switch03         | Fa 0/21      | Fa 0/21      | Copper Crossover |
| Edge Router | (WAN)            | Serial 0/3/1 |              | Serial           |


