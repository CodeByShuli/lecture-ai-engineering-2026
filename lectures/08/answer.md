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

### Basic

- Level: Basic

- What you did: I ran the quality gate three times using gemini-3.1-flash-lite as a backup model without changing the agent's code. I then compared the results with the original model in MLflow.

- Results:
  - Model version: gemini-3.1-flash-lite
  - Tests: 30/30 passed
  - Regression cases: 6/9 passed
  - Pass rate: 0.67 ± 0.33
  - Citation rate: 0.67 ± 0.33
  - Search error rate: 0.00
  - Requests per question: 2.00
  - Mean latency: 3.45 s
  - Median latency: 2.10 s
  - Maximum latency: 10.25 s
  - Input tokens: 19893
  - Output tokens: 1965
  - Verdict: Fail

- Notes or questions: The backup model used fewer tokens per question and had a lower estimated cost, but its results were less consistent. It passed all cases in the first round, two in the second and only one in the third. The search worked correctly, but some answers did not include the required citations. Based on these results, I would not use it as an automatic fallback without further improvements.

### Implementation

- Level: Implementation

- What you did: I added a new rule called cited_pages to the check_answer function in app/gate.py. I used the existing CITATION regex to extract lecture and page numbers from the answer and checked whether all of those pairs were present in the retrieved results.

- Results:
  - Citation to a retrieved page (p.52): True
  - Citation to a non-retrieved page (p.99): False
  - Tests: 30/30 passed
  - Regression cases: 3/3 passed
  - Pass rate: 1.00
  - Citation rate: 1.00
  - Search error rate: 0.00
  - Verdict: Pass

- Notes or questions: I noticed that the original rules could accept a citation even if the cited page had not been retrieved. The new rule makes the evaluation stricter without requiring any additional LLM calls.

  ### Advanced

- Level: Advanced

- What you did: I configured GitHub Actions using the provided gate.yml template and registered the Gemini API key as a repository secret. I created a separate branch and intentionally removed the citation instruction to test whether the automated quality gate would detect the regression.

- Results:
  - Pull request: #8
  - Stage 0: All 30 tests passed.
  - Stage 1: All 3 regression cases failed.
  - Pass rate: 0.00
  - Citation rate: 0.00
  - Exit code: 1
  - After reverting the change, all GitHub Actions checks passed.

- Notes or questions: I found it interesting that the quality gate could automatically detect a problem even when all traditional tests passed. I also noticed that GitHub still allowed merging despite the failed check. Branch protection and required status checks could prevent this, while CODEOWNERS could help protect the evaluation code from unauthorized changes.