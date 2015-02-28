# Issue management #

## The full version was TLDR / FAQ ##
### I was assigned an issue, what do I do? ###
1. read it - Is OK? GOTO 4 ELSE GOTO 2
2. if you don't think you're the right person, re-assign it to who you think is the right person
3. if the the other person disagrees, ask the Issue Manager (Tomas) to resolve this
4. if critical (e.g. blocking other people's tasks), DO IT ASAP (if your issue depends on other people's issues, increase their issue's severity, eventually discuss reassignment); otherwise balance with your other tasks depending on their priorities
5. when done - write a sentence or two how it was resolved, point to a commit / branch / pull request ;; close

### I found a bug / want a new feature / ..., what do I do? ###
1. open an issue with the right severity and assign it to the person you think is the right one
2. exception: I don't know who the right person is -> leave it blank, tell the Issue Manager (Tomas)

### What does the Issue Manager do? ###
1. read the responsibilities below

## Full version ##
Assigned issue responsibilities:

* Investigate issues promptly to discover whether or not they have been assigned correctly (spend a few minutes on this, say 5 to 15m). 
    * If the issues have been incorrectly assigned, then assign the issue to either someone else who they think is the best person to look at it; or assign back to the issue manager with an explanation of why the issue was incorrectly assigned. 
    * If the assignee disagrees with severity level then communication between him, the issuer and the issue manager should happen.

* Once the initial investigation is done, propose an expected date for the resolution of the issue.

* Depending on the severity of the issue act accordingly:
    * Critical: If an issue is critical, then the assignee should try to solve the issue ASAP. All other tasks should be deferred (unless another critical task is also being solved).
    * Major: If an issue is major then the assignee should give priority to finishing this task (unless he has other major and critical tasks).
    * Minor: If an issue is minor then the assignee should try to work on it when he has some free time, but he should first give priority to major and critical tasks.

* When an issue is solved, the assignee should write a quick report (a few sentences or one/two paragraphs) and should close the issue.

Issue manager responsibilities:

 * To ensure that assigned issues are dealt with properly (that is, that the assignees follow through their responsibilities). 
    * Send emails/messages warning about responsibilities.
    * Regularly check the issue list to ensure that issues are being dealt with.

 * To assign open issues with no assigned responsibilities to someone.

 * To go thought the issue list in the compiler meetings.
    * To report on progress solving issues since the last meeting (how many issues have been solved; how many issues created;...)

Issuers:

  * To create new issues when bugs are found; or new enhancements are required. 

  * To assign the issue to the person that they think should be taking care of the issue. 
    * Having no assigned person should be the exception rather than the rule. Only when genuinely the issuer does not know who to assign the task to, the task should be left without assignee (the issue manager then needs to do the assignment).

 * To decide for the severity of the issue.