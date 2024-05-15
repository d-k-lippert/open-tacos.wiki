## Task:
Provide a brief insight into your assessment of the "maintainability" status (cost/effort to add/fix features/faults) of the project based on your experience while tackling the issues. You can use a 6-scaled rating (A to F) or a Likert-scale (1 to 5) to score the quality level of knowledge artefacts (documentation, source code, community support, etc.), detailing and explain why you gave it that rating and suggesting concrete improvements on each artefact.

## Insight in the Project:
In general the team actually had a good time working on the issues. The hardest part actually was finding an suitable issue. Even though there are currently 80 issues (11.05.2024), many of them are done, but not closed or are being reviewed. So this is the biggest point of criticism.
The community is very active, really kind and the contributors are replying really fast, both in discord and on github.
The team introduced itself on the projects discord channel and were assigned issues by one of the main contributors in less than 1 hour. The documentation is really good in general, explaining most parts of the project, which makes it really easy to setup. There is no setup needed for the backend if the task is on the frontend, because it connects to the staging backend by default, which makes it really easy and quick to setup. In general the issues are documented very well, making it easy to pick up the work easily and effortless. In one case even a case recommendation, which components to use and files to create were provided. 

## Knowledge Artefacts:

### Source Code:
* (5/5)
* Really high quality code, easy to dive into, loosely coupled.

### Documentation:
* (4/5) 
* really good in general, only thing missing is the documented recommendation using Daisy UI missing (was later noted in a PR-Discussion).

### Issues and Discussions:
* (3/5)
* Some Issues are not closed even though they are done already, main discussions are done on Discord, but its hard sometimes to keep track of current information because it's distributed. 

### Pull Requests:
* (5/5)
* Very good, because they follow a specific template, making it easy to fit in.

### Releases:
* (2/5) 
* No releases are set up but the releases are set up as tags. So the different versions are to be found under the tags section, which could be misleading. These tags could be moved to the releases section. That's why we gave (2/5)

### Branches:
* (4/5) 
* Standard branching structure (main / staging / dev) but it could be tidied up a little more often, because there is a tendency for the branches to grow more and more. Currently there are 17 branches from which only 2 . 

### Project Board:
* (4/5) 
* Project Management is set up and providing some sort of a roadmap on which ticket/task to pick up next. Could be tidied up a little bit better and not all of the task "In Progress" and in "To Do" are assigned to specific persons. That's why we gave 4 out of 5 points

### Contributor Guidelines:
* (5/5) 
* Very easy to find and to follow - impeccable.

### Community Support
* (5/5)
* Even though the community is relatively small (69 contributors on github and 398 on discord) it is very active. Help is provided very fast and there are discussions everyday. 

### Licenses:
* (4/5) 
* It's said that the project is under AGPL License - Dedicated section about the License should also be linked to the AGPL License terms and conditions like for example it's common for the MIT license.

### Tests:
* (5/5) 
* Tests are run each time someone tries to commit a change locally. A Linter is run - enforcing the right code formatting an type correctness. Also Jest test are run each time someone tries to commit.

### CI/CD:
* (5/5) 
* Is set up and is initiated when a PR is made. The PR needs to pass several checks and be approved by one of the main contributors.

### Overall Rating:
* (51/60) -> (4,25/5) ~ (4/5)