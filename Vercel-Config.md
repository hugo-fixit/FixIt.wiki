```
Framework Preset: Hugo
Root Directory: ./ 
(Include source files outside of the Root Directory in the Build Step.)
```

```bash
# install
git clone https://github.com/Lruihao/FixIt.git FixIt

# build
hugo -v --source=FixIt/exampleSite  --themesDir ../.. --gc

# output
FixIt/exampleSite/public
```