# Contributing to DSA

This repository currently stores algorithm explanations as Markdown documents. Contributions should improve **correctness and clarity**, not only the activity count.

## Expected problem write-up

Each new or revised problem note should include:

1. **Problem statement (paraphrased)** and valid input constraints.
2. **Core idea** explaining why the algorithm works.
3. **Approach** with pseudocode or a complete, compilable C++ or Python solution when applicable.
4. **Worked dry run** with state changes for a non-trivial example.
5. **Time and space complexity** with an explanation of what drives each bound.
6. **Edge cases** such as empty data (when allowed), duplicate values, boundary indexes and maximum constraints.
7. **Verification**: cite the platform problem URL when applicable and explain which examples or local tests were run.

## Code quality

- Prefer C++17 for new standalone C++ examples unless the problem requires another standard.
- Include required headers and a `main()` function for runnable standalone programs, or clearly state if code is a platform-style class.
- Avoid undefined behavior, out-of-bounds access and non-standard extensions unless explicitly justified.
- Make complexity claims match the presented algorithm.
- Add small reproducible test cases for corrected bugs.

## Pull requests

Keep PRs focused on one problem or tightly related group. Explain the original issue, the correct behavior and how the change was checked. Do not submit fabricated results, misleading accepted-status claims, or trivial edits solely for contribution counts.

## Content rights

Write your own explanations and code. Link to external problems and tutorials rather than copying their copyrighted editorial text.
