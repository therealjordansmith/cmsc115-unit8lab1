# Lab Reflection: Unit 8 Lab 1 - Git Version Control + Debugging (BuggyProgram)

## Student Name
Jordan Smith

## GitHub Repository URL
https://github.com/therealjordansmith/cmsc115-unit8lab1

---

# Commit 1: Initial Commit

## What did you include in this commit?
- The unchanged Java starter, three JUnit test classes, Maven configuration, reflection templates, and .gitignore.

## What was the purpose of this commit?
- To preserve a baseline before debugging so each later fix can be compared with the original.

---

# Commit 2: Task 1 (getGrade)

## Which tests in Task1Test were failing before your fix?
- testGrades and testEdges both failed.

## What was the issue in the code?
- The Meets and Exceeds labels were reversed, and strict comparisons excluded scores of exactly 90 and 80.

## What change did you make to fix it?
- Scores of at least 90 return Exceeds. Otherwise, scores of at least 80 return Meets; lower scores return Does Not Meet.

## How did the tests help guide your fix?
- The normal examples exposed the reversed labels, and the edge tests showed that both thresholds must be inclusive.

---

# Commit 3: Task 2 (sumEvenNumbers)

## Which tests in Task2Test were failing before your fix?
- testSumEvenNumbers, testOddNumbers, and testEmpty all failed with ArrayIndexOutOfBounsue inephe co

## What was the issue in the code?
- The loop used i <= values.length, which reads one element beyond the array. The initial sum of 1 also made every total too large.

## What change did you make to fix it?
- Initialize sum to 0 and loop while i < values.length. Add a value only when its remainder after division by 2 is zero.

## How did the tests help guide your fix?
- Mixed values check the total, odd values check that nothing is added, and the empty array checks that the loop can execute zero times. All three tests pass after the fix.

---

# Commit 4: Task 3 (sumRange)

## Which tests in Task3Test were failing before your fix?
- testSumRangeReverseOrder failed. The normal-order and single-value cases passed.

## What was the issue in the code?
- When start was greater than end, the loop never ran and returned 0.

## What change did you make to fix it?
- Swap start and end when start is larger, then keep the inclusive loop.

## How did the tests help guide your fix?
- The reversed range (5, 1) must total 15. The other tests confirm that (1, 3) totals 6 and (7, 7) totals 7.

---

# Overall Reflection

## Which task was the easiest to fix? Why?
-

## Which task was the most difficult? Why?
-

## How did Git help you track your progress through the debugging process?
-

## Why is it important to make small, frequent commits when debugging code?
-

## What did you learn about using JUnit tests to guide debugging?
-

---

# Commit 5: Final Reflection

## What did you complete or update before making this final commit?
-

## Why is it useful to document your work after completing a programming task?
-