Here is a very basic policies around GitHub operations, not covering all scenario. The main goal to do like this is to maximize traceability between GitHub, GitHub issues and git log. If you wonder what is better, please think about traceability for future debuggers.

#### Side note: let's use git functionality as much as we can
Some of the operations described here was not so easy, or even impossible before git was born. Especially [Commit Granularity](#commit-granularity) operations. Today it's super easy to do it by using `git rebase` and then you can sort, edit, squash the commits.

### Discussion around the code
Usually you already have some ideas how you can implement, and just want to make some minor questions. Then [WIP Pull Request](#wip-work-in-progress-pull-request) is the way to go.

However bigger and/or complicated task doesn't even give you any idea. You can have an initial discussion in the issue comments. If it's too far from implementing it and going to be long discussion, then you may want to start a separated discussion in [GitHub issue](#issue). In this project we are using GitHub issues also for pure discussion purpose. There're some labels for that purpose, like `cat/discussion`, `cat/research`, `cat/design`, `cat/question`, etc... GitHub markdown helps you to make a link to the specific file and line of code. But please keep in mind that the upstream master is changing everyday, so link would soon be out of date. My recipe is that to open up a specific commit ID and get a link from it. For example:

https://github.com/atlasmap/atlasmap-ui/blob/98ff5c16ae96aebdf8ceea0eb1a192483f250bdc/src/app/lib/atlasmap-data-mapper/services/mapping.management.service.ts#L108

You can find a commit ID from [commit history](https://github.com/atlasmap/atlasmap/commits/)

#### inline? Gist? or WIP Pull Request?
GitHub markdown shows inline code snippet nicely, but it's adhoc and only work for very short code. if it's over 20 lines and/or supposed to keep modifying, I would use Gist and just make a link. And once it gets longer and/or multiple files, it would be better to submit a WIP Pull Request and discuss there.

### Issue
Every work must have corresponding **open** issue with full description. There're exceptions, I won't file issues when I need to fix CircleCI build, filing those try&error as an issue is just a noise :-P

### Pull Request
Every work needs to go into upstream master require a pull request to be submitted from developer's personal fork and ask a review. Everyone in the team have a responsibility to look at the pull request from others, so we can understand what we're doing each other. Same exception with _**Issue**_...

#### Pull Request Reviewer
Generally speaking, if it's runtime issue, then you would want to specify @atlasmap/runtime as a reviewer, so all runtime team members can receive notification. If it's UI issue, then @atlasmap/ui. You can also specify individuals if needed. Or just talk to in additional comment.

#### Rebase against latest upstream master
**!!! Never merge if there's conflict !!! It ruins !!!** It's pull request issuer's responsibility to keep your branch up to date until it's reviewed and merged.

#### WIP (work in progress) Pull Request
_powered by: [Syndesis PuRe Bot](https://github.com/syndesisio/pure-bot)_

Sometimes we want to open a pull request before finish, mainly to get feedback from others. If you put "WIP" as a prefix of pull request title, then bot won't merge your pull request even if someone approve it. Then you can remove "WIP" from title once you finish.

### Commit message
I'd recommend to use following format, just like Syndesis. Inappropriate commit logs are techdebt, which causes troubles on a person who debug the code in future. And please also note that the short log only shows first line. The first line in the commit log is most important.
```
${type}: ${message}

Fixes: ${#issue-number}
Relates to: ${#issue-number}
```
where
* ${type}: One of **_chore_**, _**fix**_, _**feat**_(feature)
* ${message}: A short description for the commit. If issue title is appropriate, you can just put issue title here. If you feel the title doesn't describe your changeset enough, then that's the sign you need to put some more here.
  * If you have multiple things done in a single commit, please keep in mind that this first line only shows up for the git short log. You should describe everything in the commit in this one line.
* ${#issue-number}: Literary GitHub issue number. You can add it with `Fixes:` header **only when you addressed the issue completely**, since this **automatically close** the issue. If that pull request is not the last one for the corresponding issue, I would use `Relates to:` header instead. It's still important to put a link to the issue so we can trace it from GitHub. Please don't forget to add `#` as a prefix.

#### Examples
```
fix: atlasmap-maven-plugin: Can't inspect COMPLEX fields

Fixes: #172
```
```
fix: Moved release profiles into root pom and added release targets to build.sh

Relates to: #126
```

### Commit Granularity
Do not split commits if it's addressing same bug. Every single commit should contain a complete changeset which makes sense by itself with corresponding commit message. However It doesn't mean each changeset should correspond individual issue one-by-one. For example, when you are implementing feature-a, which consists of component-a, component-b. It's OK to add separate commits for each component-a and component-b, if it's big and easier to read if separated. Separating unit tests from fix is OK IMO, especially when it's a big change.

But on the other hand, including multiple bug fixes into single commit also reduces readability. If you need to do that (like when those bugs are affecting each other), please file GitHub issues with full description for each of bugs, and describe summary in the commit message that the commit contains multiple fixes and addressing multiple issues. It's better to split the pull request for each bugs as well as we can though, sometimes it's annoying at earlier stage of development, due to lots of bugs affecting each other.