# Coverage — gh-121-budgets

Each requirement in this change, and the symbol that proves it. One symbol per line, and the symbol has
to be a string that exists somewhere in the tree: the gate greps for it. A path alone proves nothing,
because a path is not content.

- A repository declares its limits -> TestDefaultsAreConservative
- A run is told when it has no budget left -> TestEachLimitCanStopARun
- What cannot be measured is reported as unknown -> TestUnknownTokensAreReportedAndDoNotBlock
- The stop happens between tasks -> Check the budget after every task
