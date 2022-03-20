```
Framework Preset: Hugo
Root Directory: ./ 
(Include source files outside of the Root Directory in the Build Step.)
```

```bash
# invalid in pull request

# install
git clone https://github.com/Lruihao/FixIt.git FixIt && cd FixIt && git checkout $VERCEL_GIT_COMMIT_SHA

# build
hugo -v --source=FixIt/exampleSite --themesDir ../.. --theme $PWD --gc

# output
FixIt/exampleSite/public
```