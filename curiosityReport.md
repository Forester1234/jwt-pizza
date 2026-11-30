# Curiosity Report: Mutation Testing

## What Is Mutation Testing
Mutation testing is a supplementary tool to help coverage testing. The idea is that after getting to your desired level of code coverage you change various things around your code to see if your tests now fail due to the functionality being wrong. These changes are called "Mutations".

One example of a Mutation is that you might change 
```if (a >= b){...}``` into ```if (a < b){...}``` or ```if (true){...}```

You should have tests that fail for the 2 changed code sets, if you don't then you now know that even though you are covering that line you are not properly testing the functionality of it.

### Why I Was Curious
I found Mutation testing when I was looking for ways to improve my tests. There have been multiple times when I had high test coverage and yet my project still didn't work properly. I am hoping that Mutation testing can help improve how effective my tests are.

## Research

## State of the Art
## Experiment
### Reproduction Path
## Conclusion
