A small check list for code reviews:

1. Welcome the contribution, i.e. give feedback when you are going to start the review (or just
   start right away)
2. Review the description/draft:
   * Does the contribution enhance the project? If not, decline the proposal.
   * Does the contribution follow the project's design philosophy and conventions?
3. Wait for the contributor to adjust the draft and do a follow-up review
4. Review the code:
   * Is CI happy? If not, ask for a fix.
   * Does the code deviate from the description?
   * Does the code break the project's conventions?
   * Does the code contain bugs?
5. Wait for the contributor to adjust the code and do a follow-up review
6. Merge the contribution. Do it by hand if there are any issues to fix, otherwise use the web
   interface.

If there is a general issue with the code/draft (e.g. it mostly ignores conventions), ask for a
rework/redesign. If there are only a few trivial issues with the code/draft, fix them yourself.

In a follow-up review, ask yourself: are all issues that emerged from the previous review fixed?
