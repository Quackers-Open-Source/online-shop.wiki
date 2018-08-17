#### Code Review flow

We'll used the following workflow:

![Pull Requests and Reviews](https://github.com/Quackers-Open-Source/online-shop/wiki/assets/images/cr-recommended-practices.png)

In the above _Figure_, in essence, the following activities need to be performed (in given order):

- Create a Pull Request
- Check Continuous Integration results
- Perform Code Review
- Approve Pull Request
- Merge Pull Request 



#### Recommended Practices for Effective Code Reviews

For the code review process to be effective in your team, apply and make sure the following principles are understood by the whole team:

· Take the time to *actually review* each Pull Request (yes, big Pull Requests are painful to review, but they are also the ones that need it the most)

· Consider the code review as a *service*. Don't be shy when reviewing code from developers who are more senior than you. Senior developers know the importance of feedback and *want* you to review their code.

· *Ask questions* instead of making statements; the author has likely put more thought into the code than you are aware of, and they've already solved the problem once. Asking questions is a powerful thing that will always be more easily accepted than criticism and can benefit both the reviewer and the author.

· Ensure that there is only one feature in the pull request

· Consider more than just the code, also look for design problems.

· Does this change solve a real problem? is it worth solving?

· Given the constraints, is the overall approach correct and reasonable?

· If there are back-end and front-end code, mentally separate them and review both (it is easy to just review the part you're more familiar with, but use the exercise as a learning opportunity)

· Refuse Pull Requests that do not have any test that validates the feature or bug

· If the test coverage is sparse, discuss it with the author (nicely).

· The tests should be readable and make sense.

· Look for [code smells](http://martinfowler.com/bliki/CodeSmell.html) and suggest refactoring is needed (include tests also).

· Ask for help with reviewing code that is outside your area of expertise.

· Be encouraging. If you see something that was done well, say so!



Source(s):

1. https://wiki.hybris.com/display/hybrisALF/Code+Reviews
2. <http://blog.originate.com/blog/2014/09/29/effective-code-reviews/>

 