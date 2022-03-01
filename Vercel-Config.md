```
Framework Preset: Hugo
Root Directory: ./ 
(Include source files outside of the Root Directory in the Build Step.)
```

```bash
# install
git clone https://github.com/Lruihao/FixIt.git FixIt && rm -rf .git && cp -rf FixIt/.git .git

# build
hugo -v --source=exampleSite --themesDir ../.. --theme $PWD --gc

# output
exampleSite/public
```