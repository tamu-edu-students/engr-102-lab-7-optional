# ENGR 102 Lab Topic 7 (optional)

## Activities
This **optional** lab consists of two activities. Please submit the following files to Gradescope.

1. [Vector Math](#vector-math)
2. [Pig Latin](#pig-latin)

## Vector Math
Write a program named `vector_math.py` that lets a user enter two vectors, `A` and `B`, of the same arbitrary length, and output the results of these computations using the format shown below. Have the user enter each vector in one line with spaces between elements. Do **NOT** use `sympy` or `numpy`.

- The magnitude of vector `A` and the magnitude of vector `B` printed to five (5) decimal places
- `A + B`
- `A – B`
- The dot product (inner product) of `A` and `B` printed to two (2) decimal places

Example output using vectors `A = [1, 2, 3]` and `B = [4, 5, 6]`:
```
Enter the elements for vector A: 1 2 3
Enter the elements for vector B: 4 5 6
The magnitude of vector A is 3.74166
The magnitude of vector B is 8.77496
A + B is [5.0, 7.0, 9.0]
A - B is [-3.0, -3.0, -3.0]
The dot product is 32.00
```


## Pig Latin
[Pig Latin](https://en.wikipedia.org/wiki/Pig_Latin) is a way of converting words in standard English to similar words that sound different. The rules for converting from standard words to Pig Latin are as follows:

- If a word starts with a consonant (or cluster of consonants that form one sound), move the consonant(s) to the end of the word, and add `ay` to the end
  - Example: `computer` becomes `omputercay`
- If a word starts with a vowel, add `yay` on to the end of the word
  - Example: `engineering` becomes `engineeringyay`
- Note: treat `y` as a vowel for this assignment

Write a program named `pig_latin.py` that takes as input from the user one string containing multiple words each separated by a single space. Have your program convert the words to Pig Latin, then print both the original words and Pig Latin versions using the format shown below. *Note: the user may enter an arbitrary number of words.*

Example output (using input `howdy aggies whoop`):
```
Enter word(s) to convert to Pig Latin: howdy aggies whoop
In Pig Latin, "howdy aggies whoop" is: owdyhay aggiesyay oopwhay
```


Revised Summer 2026 SNR
