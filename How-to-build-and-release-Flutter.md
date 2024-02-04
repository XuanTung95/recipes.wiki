# Build the engine:

Create a branch from tag

```
cd src/flutter
git remote add upstream https://github.com/flutter/engine.git
git fetch upstream --tags
git checkout -b flutter-3.16.9 tags/3.16.9
```

Now modify branch flutter-3.16.9

Update propertites_mac.json
- Change `git_ref`
- Change `engine_version`

Build the engine on MacOS

```python3 ./recipes.py run --properties-file ./propertites_mac.json engine/engine```

Update propertites_win.json and build the engine on Windows

# Build the framework:

Create a branch from tag

```
cd src/flutter
git remote add upstream https://github.com/flutter/flutter.git
git fetch upstream --tags
git checkout -b flutter-3.16.9 tags/3.16.9
```

Now modify branch flutter-3.16.9

Now delete all local tags

`git tag -l | xargs git tag -d`

Create a new tag 3.16.9 for branch flutter-3.16.9

Fetch tags from the origin

`git fetch --tags `