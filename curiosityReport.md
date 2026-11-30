# Curiosity Report: Mutation Testing

## What Is Mutation Testing
Mutation testing is a supplementary tool to help coverage testing. The idea is that after getting to your desired level of code coverage you change various things around your code to see if your tests now fail due to the functionality being wrong. These changes are called "Mutations".

One example of a Mutation is that you might change 
```if (a >= b){...}``` into ```if (a < b){...}``` or ```if (true){...}```

You should have tests that fail for the 2 changed code sets, if you don't then you now know that even though you are covering that line you are not properly testing the functionality of it.

### Why I Was Curious


## Research
## State of the Art
## Experiment
### Reproduction Path
## Conclusion
