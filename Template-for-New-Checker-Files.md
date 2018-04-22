## Head
First, add this to the top.
```
# Common Script to load "issueclass"
from importlib import import_module as import2
from os.path import split as psplit
from os import getcwd,chdir
import re
dpath=getcwd()
chdir(psplit(dpath)[0])
global issueclass, IssueLevel, PageIssue
issueclass=import2('issueclass')
IssueLevel=issueclass.IssueLevel
PageIssue=issueclass.PageIssue
chdir(dpath)
```
## Checker
And then, add a checker command under "run" function.
It can have two arguments - text(should be t) and console output(must be console).

Example:
```
def run(t,console=False):
    # Settings
    global IssueLevel, PageIssue
    iid=1
    lv=IssueLevel.CUSTOM
    r="Never use both <br> and one blank line."
    n='bothBrBlank' 
    issues=[]
    target="<br>\n\n"
    iters=re.finditer(target,t)
    for match in iters:
        issues.append(PageIssue(iid,n,r,lv,match.start()+1,match.end()+1))
    if console:
        for istr in list(map(str,issues)):
            print(istr)
return issues
```
Please add `global IssueLevel, PageIssue` to the top of the `run` function.

### Checker Settings
* iid is Issue ID. It should not have the same one.
* lv is Issue Level. You can use IssueLevel class.
* r is Issue Reason.
* n is Issue Name. It should have only alphabets and camel case. For convenience, it's usually the same as the file name of the checker.
* target is the string to check.