### Introduction

Most teams employ tests from all brackets of available testing strategies (unit, integration, UAT, etc). In some cases, less mature shops may be missing certain layers like performance or load testing. The ratio of tests is what we will be talking about here, that is, the number of unit tests relative to the number of integration tests etc. 

### Pyramid model
A lot of shops may employ a pyramid model. This is a common approach, maybe because unit tests tend to be an easy way to start up a test suite since they are relative cheap and easy to write.

![yo](https://github.com/softpsyche/TicTacToe/blob/master/images/PyramidModel.JPG)

Although this is a common approach and it has benefits, I do not believe it is an ideal approach. Specifically, I believe that the low level unit tests end up constraining architectural change in the system (and improvement via refactoring) because the cost of such refactors becomes prohibitive due to the number of tests that would need to be changed/fixed. This sentiment is echoed in the latest book on "Clean Architecture' by Robert Martin. He calls these tests 'structural tests' I prefer to call them implementation bound tests.

### Is there a better way? 
I believe so, I think we should instead move more to a 'diamond' model. In this model, low level tests become the exception rather than the rule. DSL based tests become the majority.

![yo](https://github.com/softpsyche/TicTacToe/blob/master/images/DiamondModel.JPG)




