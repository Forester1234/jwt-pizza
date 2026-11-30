# Curiosity Report: Mutation Testing

## What Is Mutation Testing
Mutation testing is a supplementary tool to help coverage testing. The idea is that after getting to your desired level of code coverage you change various things around your code to see if your tests now fail due to the functionality being wrong. These changes are called "Mutations".

One example of a Mutation is that you might change 
```if (a >= b){...}``` into ```if (a < b){...}``` or ```if (true){...}```

You should have tests that fail for the 2 changed code sets, if you don't then you now know that even though you are covering that line you are not properly testing the functionality of it.

### Why I Was Curious
I found Mutation testing when I was looking for ways to improve my tests. There have been multiple times when I had high test coverage and yet my project still didn't work properly. I am hoping that Mutation testing can help improve how effective my tests are.

### Challenges
One thing that I found interesting is that you have to be careful when using Mutation Testing, because a lot of Mutants are considered "Unproductive" and you shouldn't make a test for. For example changing something in a log statement would break it, however making a new test to check that would create a fragile test that only checks implementation instead of checking that the behavior is working properly. "writing tests for those mutants would make the test suite worse"(Goran Petrovic).

There is also the problem of having too many mutants. If you are using a program to facilitate the testing, then it is easy for that program to make large amounts of redundant or otherwise unhelpful Mutants that need to be sifted through.

## State of the Art
There are many modern Mutation Testing softwares, one potential candidate for the best is Stryker.

This is partially because Stryker has solutions to some of the common problems in mutation testing.

### Unproductive Mutants
While Stryker cannot recognize unproductive mutants it does offer several ways to help to help you bypass them, including:
1. Exclude the mutator
   - You modify the Stryker configuration file to not use certain types of mutations if you find them frequently unhelpful
   - For example you could add
      ```
      {
        "mutator": {
          "excludedMutations": ["EqualityOperator"]
        }
      }
      ```
      Which would prevent Stryker from replacing ```return a < b ? b : a;``` with ```return a <= b ? b : a;```
      (Stryker Mutator: What is Mutation Testing)
2. Using a // Stryker disable comment
   - You add a single comment to prevent certain types of tests from running on a specific line


### Massive Amounts of Mutants
There is a part of the configuration file called coverageAnalysis. In its default configuration, perTest, "Stryker will determine which tests cover which mutant during the initial test run phase. Only the tests that cover a specific mutant are executed for each mutant"(Stryker Mutator). This makes the mutation tests run much faster.

## Experiment
### Reproduction Path
## Conclusion
## References
- [Stryker Mutator](https://stryker-mutator.io/docs/)
- [Mutation Testing by Goran Petrovic](https://testing.googleblog.com/2021/04/mutation-testing.html)
- [Practical Mutation Testing at Scale: A view from Google](https://ieeexplore.ieee.org/document/9524503)
- [Top 10 Best Mutation Testing Software of 2026](https://gitnux.org/best/mutation-testing-software/)
