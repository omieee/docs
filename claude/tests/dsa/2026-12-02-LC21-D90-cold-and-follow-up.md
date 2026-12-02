# LC21 Merge Two Sorted Lists, D90 COLD and follow-up with a changed condition (s6.6 #14c)

- Date: Wed 2026-12-02, W9. Coach: Claude. Due Nov 28, done Dec 2 (4 days late).
- Artifact: dsa-python PR #27, `0467748` (17:12 IST).
- Conditions: spaced COLD, no NEW interview. Follow-up in words only, scored once (s6.6 #11: a miss is taught in a later slot, retried in another).

## Artifact check (Claude's fresh checkout of refs/pull/27/head)

- 126 passed, ruff check and format clean.
- 0/24,900 wrong vs `sorted(a + b)` (every pair of sorted lists of length 0-4 over values -1..2, plus 20,000 random pairs up to length 50).
- Deliberate mistakes on Claude's copy: 8/8 caught (return dummy, `or` loop, `>` compare, no `curr` advance, swapped tail ifs both ways, `list1` not advanced, wrong node linked). A ninth change, `<` to `<=`, gives the same values on every input, so no value assert can catch it.
- Approach and T: O(n), S: O(1) written in the docstring before the code.
- Tests reused from the Sep 27 D28 test file (allowed, spec-derived). Code body matches the Sep 27 D28 code line for line.

## Questions asked (17:2x IST) and Om's answers (18:02 IST, verbatim)

1. Authorship: typed from a blank file with the old file closed?
   > yes
2. Active minutes?
   > 15-20 min
3. Neutral check on the approach text "will run a loop till either of list1 or list2 is not empty": at what exact moment does your loop stop?
   > while list1 and list2 so after list 1 or list2 reaches end menas there last next points to none and it is at none then the while loop
4. Follow-up: both lists are now sorted in descending order, for example [5, 3, 1] and [4, 2]. Which single line of your code changes, and what is the merged result?
   > if list1.val > list2.val:

## Scoring

- Authorship: yes, so the COLD stands (canonical 15-line solution; same names are LeetCode's signature plus the standard dummy and curr).
- Approach check (not scored): right. The loop stops as soon as either list reaches None; the docstring wording was a slip, the generous reading holds and matches the code.
- COLD: PASS, 4 days late. [15-20m] active (Om) vs 15 box.
- Follow-up (0, 1 or 2 per part):
  - Line that changes: 2/2. `<` becomes `>`, so the larger head goes first; the tail step needs no change.
  - Merged result: 0/2, not given. Expected [5, 4, 3, 2, 1].
  - Total 2/4, PARTIAL. Teaching in a later slot (the merge step of today's merge sort DRILL is the same idea), one fresh question in new wording in another slot after that.
