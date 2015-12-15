We have some **rules** to writting commit messages. It makes easy to read message and easy to follow when looking throught the project history. As well, we use it to **generate the change log**.

## Commit Message Format
Commit message consists of a **header**, a **body** and a **footer**. The subject has a special format that includes a **type**, a **module** and a **subject**:

```
<type>(<module>): <subject>
<BLANK LINE>
<body>
<BLANK LINE>
<footer>
```

### Types
Must be one of the following:
* **feat**: A new feature
* **fix**: A bug fix
* **docs**: Documentation only changes
* **style**: Changes that do not affect the meaning of the code. Such as white-space, formatting, missing semi-colons, etc... It also possible to change JSHint, JSCS rules of the code.
* **refactor**: A code change that neither fixes a bug nor adds a feature
* **test**: Adding missing tests. Changing tests.
* **chore**: Changes to the build process or tools and libraries such as documentation generation

### Module
The moudle could be specifying egjs module of the commit change. For example flicking, persist, animate, scrollEnd, etc...

### Subject
The subject contains compact description of the change.

## Body(Optional)
The body should include the motivation for the change and contrast this with previous behavior.

## Footer(Optional)
The footer should contain any **reference** about Breaking Changes. Mostly, it could be GitHub issues that related with the change.

**reference** shuld start with the word ```ref```. If it is GitHub issue reference, It should GitHub issee number with ```g``` means GitHub.
```
ref g-123 //reference of GitHub issue
ref http://forum.jquery.com/topic/jquery-v1-11-3-memory-leak //external reference
```

## Eaxmples
```
fix(movableCoord): update aborting animation logic

Abort the animating post process when "tap" occurs or velocity is zero at inside border.

ref g-30
```
```
refector(persist): Remove plugin.js

The plugin.js did not have to include project. It developing.

ref g-108
```
```
test(movableCoord, flicking): event test for tap gesture

ref g-30
```
```
style(movableCoord): Changed some code styles

Removed unnecessary parentheses
Assigning array value using concat instead of each
Removed unnecessary string concatenation
```