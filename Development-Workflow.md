
## Code guidelines
### Base javascript style
ES6: [Airbnb](https://github.com/airbnb/javascript)

### Function should return only one type
  e.g.
  - getName: string, '' (default)
  - getRandomInt: number, 0 (default)
  - getPlayers: Array, [] (default)
  - getPlayer: Object, {} (default)

  except getIndex, e.g.
  - getIndexOfPlayer: number, -1 (default)

### Naming
- Function / scope variable / folder: `camelCase`  
- Class / file: `PascalCase`
- Global variable: `UPPERCASE`
- Folder: singular noun


## Git workflow

- `git clone`

![](https://nvie.com/img/main-branches@2x.png)

Perform work in a feature branch (branched out from  `develop`)
```
$ git checkout -b myfeature develop
Switched to a new branch "myfeature"
```

![](https://nvie.com/img/fb@2x.png)

_Why:_

> Because this way all work is done in isolation on a dedicated branch rather than the main branch. It allows you to submit multiple pull requests without confusion. You can iterate without polluting the master branch with potentially unstable, unfinished code.

> This way, you can make sure that code in master will almost always build without problems, and can be mostly used directly for releases (this might be overkill for some projects).

```
git add
git commit -m "msg"
git push 
```

When finished:
```
git checkout develop
git merge --no-ff myfeature
git branch -d myfeature
git push
```

*The `--no-ff` flag causes the merge to always create a new commit object, even if the merge could be performed with a fast-forward. This avoids losing information about the historical existence of a feature branch and groups together all commits that together added the feature.*

![](https://nvie.com/img/merge-without-ff@2x.png)

Make sure your feature branch builds successfully and passes all tests (including code style checks).