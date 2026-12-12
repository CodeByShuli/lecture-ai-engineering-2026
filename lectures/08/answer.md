# Lecture 08 answers

## Exercise

- STEP 1–3 decisions (pass / fail):
  - STEP 1: Pass. All 30 tests and 3 regression cases passed.
  - STEP 2: Fail. All 30 tests passed, but all 3 regression cases failed. The exit code was 1.
  - STEP 3: Pass. After restoring the original instructions, all tests and regression cases passed again.

- Why STEP 2 failed, based on the runs and traces:
  After removing the citation instruction, both the pass rate and citation rate dropped from 1.00 to 0.00. I compared the runs in MLflow and noticed that the instructions_sha had changed. I also checked the search_materials trace and confirmed that the search was still returning the correct lecture and page numbers. This showed that the problem was in the instructions rather than the search itself.

- Notes or questions:
  I found it interesting that removing a single instruction could affect all regression cases without breaking any of the existing tests. This made me understand why traditional tests alone are not enough to evaluate an AI agent.

## Homework

<!-- Complete one level. -->

- Level (Basic / Implementation / Advanced):
- What you did:
- Results:
- Notes or questions: