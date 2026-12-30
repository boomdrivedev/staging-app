# staging-app
Staging's test follower: pins staging-lib on stable through headwater, for the follow suites' test drives

Its checks run in a merge queue, and each change lands on main through it.

A change that fails a check never reaches main.
