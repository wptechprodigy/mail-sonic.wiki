# Table of Contents

1. [Commit Message](https://github.com/wptechprodigy/mail-sonic/wiki/_new#commit-message)
1. [Git Workflow](https://github.com/wptechprodigy/mail-sonic/wiki/_new#git-workflow)
1. [Style Guide](https://github.com/wptechprodigy/mail-sonic/wiki/_new#style-guide)
1. [Documentation](https://github.com/wptechprodigy/mail-sonic/wiki/_new#documentation)

# Commit Message

***

A commit message consists of a header, a body and a footer, separated by a blank line.

Avoid Commit message lines longer than 100 characters

## Message Header

The message header is a single line that contains a succinct description of the change containing a type, an optional scope and a subject.

### type

This describes the kind of change that this commit is providing.

* feat (feature)
* fix (bug fix)
* docs (documentation)
* style (formatting)
* refactor (updating method of doing things)
* test (when adding missing tests)
* chore (maintain)

The scope can be anything specifying the place of the commit change. For example authorization, authentication, etc...

### subject

This is a very short description of the change.

use imperative, present tense: “change” not “changed” nor “changes”

don't capitalize the first letter

no dot (.) at the end

## Message Body

Just as in subject use imperative, present tense: “change” not “changed” nor “changes”

http://365git.tumblr.com/post/3308646748/writing-git-commit-messages

http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html

## Message Footer

[(Finishes|Fixes|Delivers) #Jira issue number]

### Message Example

```
feat(authentication): implement authentication of users
- implement log in function
- ensure only valid users can access resources
[Delivers #INS119]
```

## Pull Request

### Pull Request Title

The Pull Request title should be named using the following format:

```Task_id e.g(IP-5): Short Task Description```

### Pull Request Description

The description of the PR should contain the following headings and corresponding content in Markdown format.

```
What does this PR do?

Description of Task to be completed?

How should this be manually tested?

Any background context you want to provide?

(Finishes|Fixes|Delivers) <Link to Jira issue associated with pull request>

Screenshots (if appropriate)
```
