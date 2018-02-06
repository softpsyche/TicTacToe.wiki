### Introduction

Some persnickety architect type has done a code review on the main solution. This individual noticed that the there is duplicate code in three places of the TicTacToe solution. Specifically they were in MoveEvaluator.FindMoveIndex, BruteForce.SelectBestMovesForPlayer and OmniscientGod.MakeMove. This person noticed that all three classes are basically doing the same thing when trying to select the optimum move for a given player.

### Solution

When the individual notified the business unit that this code was 
