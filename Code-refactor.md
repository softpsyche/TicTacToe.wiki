### Problem

Some persnickety architect type has done a code review on the main solution. This individual noticed that the there is duplicate code in three places of the TicTacToe solution. Specifically they were in MoveEvaluator.FindMoveIndex, BruteForce.SelectBestMovesForPlayer and OmniscientGod.MakeMove. This person noticed that all three classes are basically doing the same thing when trying to select the optimum move for a given player.

### What happened next...

This individual notified the business unit that this code had some tech debt in the form of duplicate code. Then the business did what all business units typically do when they receive this sort of information: they immediately understood the negative side effects of having too much technical debt in their product and prioritized the fix appropriately. Shortly thereafter, this task was assigned to you.

### Task

The solution laid out for you was to refactor the code so that all three classes were instead delegating the work of finding the best move to some single place, preferably a new class. Do so and then also fix all the necessary tests. This change should not affect any behavior and the business expects the change to be invisible to them, except for the warm feeling they will get knowing their system is a bit more maintainable.


