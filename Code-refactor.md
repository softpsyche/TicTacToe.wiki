### Problem

Some persnickety architect type has done a code review on the main solution. This individual noticed that the there is duplicate code in three places of the TicTacToe solution. Specifically they were in MoveEvaluator.FindMoveIndex, BruteForce.SelectBestMovesForPlayer and OmniscientGod.MakeMove. This person noticed that all three classes are basically doing the same thing when trying to select the optimum move for a given player.

### What happened next...

This individual notified the business unit that this code had some tech debt in the form of duplicate code. Then the business did what all business units typically do when they receive this sort of information: they immediately understood the negative side effects of having too much technical debt in their product and prioritized the fix appropriately. Shortly thereafter, this task was assigned to you.

### Task

The solution laid out for you was to refactor the code so that all three classes were instead delegating the work of finding the best move to some single place, preferably a new class. Do so and then also fix all the necessary tests. This change should not affect any behavior and the business expects the change to be invisible to them, except for the warm feeling they will get knowing their system is a bit more maintainable.

### Conclusions
You can see the result of this refactor on the code base in the existing [pull request](https://github.com/softpsyche/TicTacToe/pull/1/files). As you can see, a great deal of effort was required to fix all the broken low level unit tests whereas the DSL tests required 0 changes. That is right....zero. Say it with me...  Z  E  R  O. An astute observer may ask the following valid questions however:

* **Sure, no changes were required but is that just because the tests suck? Are they good enough to catch a bug had it been introduced?** _I think the answer is yes. In fact, I tried to introduce bugs myself (see this [branch](https://github.com/softpsyche/TicTacToe/compare/bug_attempts))and was actually astonished to find that the DSL tests were BETTER at catching most bugs i could think of than the low level unit tests.  But you should try it yourself and be the judge.._
* **Ok, maybe it could catch a bug but would it be as easy to track down the code that caused the bug?** _I think the answer here is probably no. It would be slightly more difficult to track a bug down, but i believe we are talking about a difference in minutes vs seconds with the unit tests at worst. This trade off is well worth it in my opinion considering how much more time was spent actually fixing the low level tests._
* **Whatever, maybe the tests are good and maybe they are even good enough to allow bug fixing in a fast enough amount of time. But how fast are these tests compared to low level unit tests? I do not need yet another suite of 'wait until tomorrow to see if you broke something' tests.** _Ok, well the tests DO run a bit slower. However, the difference here should only be in the milliseconds range (say 2ms vs 1ms). This is still more than fast enough for a developer to run all tests before a check in. So again, I submit that the tradeoff is worth it. _
* **Yeah, well, aren't these tests overlapping? I mean, A small change in one component can break multiple tests and isn't this kind of bad?** _Yes, there will be overlap because these tests will be more 'holistic'. Many components will be invoked in tests that may have nothing to do with said component. However, once we remember that the tests shouldn't care about our particular implementation, it makes sense that they would behave this way. And since they are bound to a true domain behavior, the trade off is particularly worthwhile because the domain is less likely to change than the implementation. And if the domain changes, the tests have to change anyways, regardless of what approach was used. As far as the performance hit goes for overlapping execution of code, see the above bullet as to why that is worth it. _



