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
To test the benefits of mutation testing as well as to learn how to use Stryker I made a basic JavaScript project that calculated grades for students.

### Reproduction Path
1. Make a new folder named mutationTesting
2. Open the terminal in mutationTesting and run the following commands
   * ```npm init -y```
   * ```npm install --save-dev jest @stryker-mutator/core @stryker-mutator/jest-runner @stryker-mutator/javascript-mutator```
3. In package.json change
   ```
   "scripts": {
      "test": "echo \"Error: no test specified\" && exit 1"
   }
   ```
   into
   ```
   "scripts": {
     "test": "jest",
     "test:coverage": "jest --coverage",
     "test:mutation": "stryker run"
   }
   ```
4. Make src/grades.js
   ```
   // 	Takes a list of grades and returns grade average
   function calculateAverage(grades) {
     const assignments = grades.length;
   
     if (assignments === 0) {
       return 0;
     }
   
     let total = 0;
   
     for (const grade of grades) {
       total += grade;
     }
   
     return total / assignments;
   }
   
   // 	Takes a numerical grade and returns a letter grade
   function findLetter(grade) {
     if (90 <= grade) {
       return "A";
     } else if (80 <= grade) {
       return "B";
     } else if (70 <= grade) {
       return "C";
     } else if (60 <= grade) {
       return "D";
     } else {
       return "F";
     }
   }
   
   // 	Takes a letter grade and determines if a student passed
   function passed(LGrade) {
     if (LGrade == "F") {
       return false;
     } else {
       return true;
     }
   }
   
   // 	Lists all passing students
   function findPassing(students) {
     let passingStudents = [];
   
     for (const student of students) {
       let grade = calculateAverage(student.grades);
       let LGrade = findLetter(grade);
   
       if (passed(LGrade)) {
         passingStudents.push({
           name: student.name,
           LGrade: LGrade,
         });
       }
     }
   
     return passingStudents;
   }
   
   // Print list of Students
   function listPassing(students) {
     const passingStudents = findPassing(students);
   
     if (passingStudents.length > 0) {
       console.log("Passing students:");
       for (const student of passingStudents) {
         console.log("- ", student.name, ": ", student.LGrade);
       }
     } else {
       console.log("No passing students");
     }
   }
   
   module.exports = {
     calculateAverage,
     findLetter,
     passed,
     findPassing,
     listPassing,
   };
   ```
5. make tests/grades.test.js
   ```
   const {
     calculateAverage,
     findLetter,
     passed,
     findPassing,
     listPassing,
   } = require("../src/grades");
   
   // calculateAverage
   test("finds grade average", () => {
     const grades = [95, 100, 105];
     const result = calculateAverage(grades);
     
     expect(typeof result).toBe("number");
   });
   
   test("no grades", () => {
     const grades = [];
     const result = calculateAverage(grades);
   
     expect(typeof result).toBe("number");
   });
   
   // findLetter
   test("finds A", () => {
     const grade = 100;
     const result = findLetter(grade);
   
     expect(typeof result).toBe("string");
   });
   
   test("finds B", () => {
     const grade = 89;
     const result = findLetter(grade);
   
     expect(typeof result).toBe("string");
   });
   
   test("finds C", () => {
     const grade = 79;
     const result = findLetter(grade);
   
     expect(typeof result).toBe("string");
   });
   
   test("finds D", () => {
     const grade = 69;
     const result = findLetter(grade);
   
     expect(typeof result).toBe("string");
   });
   
   test("finds F", () => {
     const grade = 59;
     const result = findLetter(grade);
   
     expect(typeof result).toBe("string");
   });
   
   // passed
   test("fails a grade", () => {
     const LGrade = "F";
     const result = passed(LGrade);
   
     expect(typeof result).toBe("boolean");
   });
   
   test("passes a grade", () => {
     const LGrade = "B";
     const result = passed(LGrade);
   
     expect(typeof result).toBe("boolean");
   });
   
   // findPassing
   const students = [
     { name: "Alice", grades: [100, 90, 95] },
     { name: "Bob", grades: [89, 80, 85] },
     { name: "Charlie", grades: [79, 70, 75] },
     { name: "David", grades: [69, 60, 65] },
     { name: "Frank", grades: [59, 50, 55] },
     { name: "Eve", grades: [100, 90, 80, 70, 60, 50] },
   ];
   
   test("finds passing students", () => {
     const result = findPassing(students);
   
     expect(Array.isArray(result)).toBe(true);
   });
   
   // listPassing
   test("prints the passing students", () => {
     const consoleSpy = jest.spyOn(console, "log");
   
     listPassing(students);
   
     expect(consoleSpy).toHaveBeenCalled();
   
     consoleSpy.mockRestore();
   });
   
   test("prints that there are no passing students", () => {
     const consoleSpy = jest.spyOn(console, "log");
   
     listPassing([]);
   
     expect(consoleSpy).toHaveBeenCalled();
   
     consoleSpy.mockRestore();
   });
   ```
6. In the terminal run the command ```npm run test:coverage```
7. Your response should include
   ```
   -----------|---------|----------|---------|---------|-------------------
   File       | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s 
   -----------|---------|----------|---------|---------|-------------------
   All files  |     100 |      100 |     100 |     100 |                   
    grades.js |     100 |      100 |     100 |     100 |                   
   -----------|---------|----------|---------|---------|-------------------
   ```
6. In the terminal run the command ```npx stryker run```
7. Your response should include
   ```
   All tests
     ✓ All tests (killed 15)
   
   [Survived] BlockStatement
   src/grades.js:11:31
   -     for (const grade of grades) {
   -       total += grade;
   -     }
   +     for (const grade of grades) {}
   
   [Survived] ConditionalExpression
   src/grades.js:5:7
   -     if (assignments === 0) {
   +     if (true) {
   
   [Survived] ConditionalExpression
   src/grades.js:5:7
   -     if (assignments === 0) {
   +     if (false) {
   
   [Survived] BlockStatement
   src/grades.js:5:26
   -     if (assignments === 0) {
   -       return 0;
   -     }
   +     if (assignments === 0) {}
   
   [Survived] AssignmentOperator
   src/grades.js:12:5
   -       total += grade;
   +       total -= grade;
   
   [Survived] EqualityOperator
   src/grades.js:5:7
   -     if (assignments === 0) {
   +     if (assignments !== 0) {
   
   [Survived] ArithmeticOperator
   src/grades.js:15:10
   -     return total / assignments;
   +     return total * assignments;
   
   [Survived] ConditionalExpression
   src/grades.js:20:7
   -     if (90 <= grade) {
   +     if (true) {
   
   [Survived] EqualityOperator
   src/grades.js:20:7
   -     if (90 <= grade) {
   +     if (90 < grade) {
   
   [Survived] StringLiteral
   src/grades.js:21:12
   -       return "A";
   +       return "";
   
   [Survived] ConditionalExpression
   src/grades.js:20:7
   -     if (90 <= grade) {
   +     if (false) {
   
   [Survived] EqualityOperator
   src/grades.js:20:7
   -     if (90 <= grade) {
   +     if (90 > grade) {
   
   [Survived] EqualityOperator
   src/grades.js:22:14
   -     } else if (80 <= grade) {
   +     } else if (80 < grade) {
   
   [Survived] ConditionalExpression
   src/grades.js:22:14
   -     } else if (80 <= grade) {
   +     } else if (true) {
   
   [Survived] ConditionalExpression
   src/grades.js:22:14
   -     } else if (80 <= grade) {
   +     } else if (false) {
   
   [Survived] EqualityOperator
   src/grades.js:22:14
   -     } else if (80 <= grade) {
   +     } else if (80 > grade) {
   
   [Survived] EqualityOperator
   src/grades.js:24:14
   -     } else if (70 <= grade) {
   +     } else if (70 < grade) {
   
   [Survived] EqualityOperator
   src/grades.js:24:14
   -     } else if (70 <= grade) {
   +     } else if (70 > grade) {
   
   [Survived] ConditionalExpression
   src/grades.js:24:14
   -     } else if (70 <= grade) {
   +     } else if (false) {
   
   [Survived] StringLiteral
   src/grades.js:23:12
   -       return "B";
   +       return "";
   
   [Survived] ConditionalExpression
   src/grades.js:24:14
   -     } else if (70 <= grade) {
   +     } else if (true) {
   
   [Survived] StringLiteral
   src/grades.js:25:12
   -       return "C";
   +       return "";
   
   [Survived] ConditionalExpression
   src/grades.js:26:14
   -     } else if (60 <= grade) {
   +     } else if (true) {
   
   [Survived] EqualityOperator
   src/grades.js:26:14
   -     } else if (60 <= grade) {
   +     } else if (60 > grade) {
   
   [Survived] EqualityOperator
   src/grades.js:26:14
   -     } else if (60 <= grade) {
   +     } else if (60 < grade) {
   
   [Survived] StringLiteral
   src/grades.js:27:12
   -       return "D";
   +       return "";
   
   [Survived] ConditionalExpression
   src/grades.js:26:14
   -     } else if (60 <= grade) {
   +     } else if (false) {
   
   [Survived] StringLiteral
   src/grades.js:29:12
   -       return "F";
   +       return "";
   
   [Survived] ConditionalExpression
   src/grades.js:35:7
   -     if (LGrade == "F") {
   +     if (true) {
   
   [Survived] ConditionalExpression
   src/grades.js:35:7
   -     if (LGrade == "F") {
   +     if (false) {
   
   [Survived] EqualityOperator
   src/grades.js:35:7
   -     if (LGrade == "F") {
   +     if (LGrade != "F") {
   
   [Survived] StringLiteral
   src/grades.js:35:17
   -     if (LGrade == "F") {
   +     if (LGrade == "") {
   
   [Survived] BooleanLiteral
   src/grades.js:36:12
   -       return false;
   +       return true;
   
   [Survived] BooleanLiteral
   src/grades.js:38:12
   -       return true;
   +       return false;
   
   [Survived] BlockStatement
   src/grades.js:46:35
   -     for (const student of students) {
   -       let grade = calculateAverage(student.grades);
   -       let LGrade = findLetter(grade);
   -       if (passed(LGrade)) {
   -         passingStudents.push({
   -           name: student.name,
   -           LGrade: LGrade,
   -         });
   -       }
   -     }
   +     for (const student of students) {}
   
   [Survived] ArrayDeclaration
   src/grades.js:44:25
   -     let passingStudents = [];
   +     let passingStudents = ["Stryker was here"];
   
   [Survived] ConditionalExpression
   src/grades.js:50:9
   -       if (passed(LGrade)) {
   +       if (false) {
   
   [Survived] ObjectLiteral
   src/grades.js:51:28
   -         passingStudents.push({
   -           name: student.name,
   -           LGrade: LGrade,
   -         });
   +         passingStudents.push({});
   
   [Survived] BlockStatement
   src/grades.js:50:25
   -       if (passed(LGrade)) {
   -         passingStudents.push({
   -           name: student.name,
   -           LGrade: LGrade,
   -         });
   -       }
   +       if (passed(LGrade)) {}
   
   [Survived] ConditionalExpression
   src/grades.js:50:9
   -       if (passed(LGrade)) {
   +       if (true) {
   
   [Survived] ConditionalExpression
   src/grades.js:65:7
   -     if (passingStudents.length > 0) {
   +     if (false) {
   
   [Survived] ConditionalExpression
   src/grades.js:65:7
   -     if (passingStudents.length > 0) {
   +     if (true) {
   
   [Survived] EqualityOperator
   src/grades.js:65:7
   -     if (passingStudents.length > 0) {
   +     if (passingStudents.length >= 0) {
   
   [Survived] EqualityOperator
   src/grades.js:65:7
   -     if (passingStudents.length > 0) {
   +     if (passingStudents.length <= 0) {
   
   [Survived] StringLiteral
   src/grades.js:68:19
   -         console.log("- ", student.name, ": ", student.LGrade);
   +         console.log("", student.name, ": ", student.LGrade);
   
   [Survived] StringLiteral
   src/grades.js:68:39
   -         console.log("- ", student.name, ": ", student.LGrade);
   +         console.log("- ", student.name, "", student.LGrade);
   
   [Survived] BlockStatement
   src/grades.js:67:44
   -       for (const student of passingStudents) {
   -         console.log("- ", student.name, ": ", student.LGrade);
   -       }
   +       for (const student of passingStudents) {}
   
   [Survived] StringLiteral
   src/grades.js:66:17
   -       console.log("Passing students:");
   +       console.log("");
   
   [Survived] StringLiteral
   src/grades.js:71:17
   -       console.log("No passing students");
   +       console.log("");
   
   Ran 1.00 tests per mutant on average.
   -----------|------------------|----------|-----------|------------|----------|----------|
              | % Mutation score |          |           |            |          |          |
   File       |  total | covered | # killed | # timeout | # survived | # no cov | # errors |
   -----------|--------|---------|----------|-----------|------------|----------|----------|
   All files  |  23.44 |   23.44 |       15 |         0 |         49 |        0 |        0 |
    grades.js |  23.44 |   23.44 |       15 |         0 |         49 |        0 |        0 |
   -----------|--------|---------|----------|-----------|------------|----------|----------|
   ```
8. Despite having total coverage, most of our tests aren't properly testing functionality
9. Change tests/grades.test.js to
   ```
   const {
     calculateAverage,
     findLetter,
     passed,
     findPassing,
     listPassing,
   } = require("../src/grades");
   
   // calculateAverage
   test("finds grade average", () => {
     const grades = [95, 100, 105];
     const result = calculateAverage(grades);
     
     expect(result).toBe(100);
   });
   
   test("no grades", () => {
     const grades = [];
     const result = calculateAverage(grades);
   
     expect(result).toBe(0);
   });
   
   // findLetter
   test("finds A", () => {
     const grade = 100;
     const result = findLetter(grade);
   
     expect(result).toBe("A");
   });
   
   test("finds B", () => {
     const grade = 89;
     const result = findLetter(grade);
   
     expect(result).toBe("B");
   });
   
   test("finds C", () => {
     const grade = 79;
     const result = findLetter(grade);
   
     expect(result).toBe("C");
   });
   
   test("finds D", () => {
     const grade = 69;
     const result = findLetter(grade);
   
     expect(result).toBe("D");
   });
   
   test("finds F", () => {
     const grade = 59;
     const result = findLetter(grade);
   
     expect(result).toBe("F");
   });
   
   // passed
   test("fails a grade", () => {
     const LGrade = "F";
     const result = passed(LGrade);
   
     expect(result).toBe(false);
   });
   
   test("passes a grade", () => {
     const LGrade = "B";
     const result = passed(LGrade);
   
     expect(result).toBe(true);
   });
   
   // findPassing
   const students = [
     { name: "Alice", grades: [100, 90, 95] },
     { name: "Bob", grades: [89, 80, 85] },
     { name: "Charlie", grades: [79, 70, 75] },
     { name: "David", grades: [69, 60, 65] },
     { name: "Frank", grades: [59, 50, 55] },
     { name: "Eve", grades: [100, 90, 80, 70, 60, 50] },
   ];
   
   test("finds passing students", () => {
     const result = findPassing(students);
   
     expect(result.length).toBe(5);
   });
   
   // listPassing
   test("prints the passing students", () => {
     const consoleSpy = jest.spyOn(console, "log");
   
     listPassing(students);
   
     expect(consoleSpy).toHaveBeenCalledWith("Passing students:");
     expect(consoleSpy).toHaveBeenCalledWith("- ", "Alice", ": ", "A");
     expect(consoleSpy).toHaveBeenCalledWith("- ", "Bob", ": ", "B");
     expect(consoleSpy).toHaveBeenCalledWith("- ", "Charlie", ": ", "C");
     expect(consoleSpy).toHaveBeenCalledWith("- ", "David", ": ", "D");
     expect(consoleSpy).toHaveBeenCalledWith("- ", "Eve", ": ", "C");
   
     consoleSpy.mockRestore();
   });
   
   test("prints that there are no passing students", () => {
     const consoleSpy = jest.spyOn(console, "log");
   
     listPassing([]);
   
     expect(consoleSpy).toHaveBeenCalledWith("No passing students");
   
     consoleSpy.mockRestore();
   });
   ```
10. In the terminal run the command ```npx stryker run```
11. Your response should include
      ```
      All tests
        ✓ All tests (killed 60)
      
      [Survived] EqualityOperator
      src/grades.js:20:7
      -     if (90 <= grade) {
      +     if (90 < grade) {
      
      [Survived] EqualityOperator
      src/grades.js:22:14
      -     } else if (80 <= grade) {
      +     } else if (80 < grade) {
      
      [Survived] EqualityOperator
      src/grades.js:24:14
      -     } else if (70 <= grade) {
      +     } else if (70 < grade) {
      
      [Survived] EqualityOperator
      src/grades.js:26:14
      -     } else if (60 <= grade) {
      +     } else if (60 < grade) {
      
      Ran 1.00 tests per mutant on average.
      -----------|------------------|----------|-----------|------------|----------|----------|
                 | % Mutation score |          |           |            |          |          |
      File       |  total | covered | # killed | # timeout | # survived | # no cov | # errors |
      -----------|--------|---------|----------|-----------|------------|----------|----------|
      All files  |  93.75 |   93.75 |       60 |         0 |          4 |        0 |        0 |
       grades.js |  93.75 |   93.75 |       60 |         0 |          4 |        0 |        0 |
      -----------|--------|---------|----------|-----------|------------|----------|----------|
      ```
    12. We have actual tests but there are some edge cases we are missing. Add the following tests
       ```
       test("finds lowest A", () => {
        const grade = 90;
        const result = findLetter(grade);
      
        expect(result).toBe("A");
      });
      
      test("finds lowest B", () => {
        const grade = 80;
        const result = findLetter(grade);
      
        expect(result).toBe("B");
      });
      
      test("finds lowest C", () => {
        const grade = 70;
        const result = findLetter(grade);
      
        expect(result).toBe("C");
      });
      
      test("finds lowest D", () => {
        const grade = 60;
        const result = findLetter(grade);
      
        expect(result).toBe("D");
      });
       ```
12. In the terminal run the command ```npx stryker run```
13. Your response should include
       ```
       -----------|------------------|----------|-----------|------------|----------|----------|
                 | % Mutation score |          |           |            |          |          |
      File       |  total | covered | # killed | # timeout | # survived | # no cov | # errors |
      -----------|--------|---------|----------|-----------|------------|----------|----------|
      All files  | 100.00 |  100.00 |       64 |         0 |          0 |        0 |        0 |
       grades.js | 100.00 |  100.00 |       64 |         0 |          0 |        0 |        0 |
      -----------|--------|---------|----------|-----------|------------|----------|----------|
       ```

## Conclusion
I think that Mutation testing is a helpful tool to both alert you of bad tests and inform you of edge cases that you missed. This is especially useful since edge cases not working properly is a frequent source of broken code for me.

The process of finding tools to help cover my weaknesses and learning how to use them was a lot of fun and I'll be sure to look for other helpful tools.

## References
- [Stryker Mutator](https://stryker-mutator.io/docs/)
- [Mutation Testing by Goran Petrovic](https://testing.googleblog.com/2021/04/mutation-testing.html)
- [Practical Mutation Testing at Scale: A view from Google](https://ieeexplore.ieee.org/document/9524503)
- [Top 10 Best Mutation Testing Software of 2026](https://gitnux.org/best/mutation-testing-software/)
