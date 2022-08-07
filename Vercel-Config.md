## Project Settings

```
Framework Preset: Hugo
Root Directory: ./ (Include source files outside of the Root Directory in the Build Step.)
```

## Configurations

### v0.2.15 ⬆️

```bash useful
# install
npm install

# build
# `BUILD_DRAFTS`: `--buildDrafts` (Preview, Development)
# npm run babel && hugo -v --source=docs --gc --minify --theme $PWD $BUILD_DRAFTS
npm run build -- --theme $PWD $BUILD_DRAFTS

# output
docs/public
```

<details>
  <summary><h3>v0.2.15 ⬇️ (deprecated)</h3></summary>

> By default, Vercel ignores certain files and folders for security and performance reasons, preventing them from being uploaded during the deployment process. [#ignored-files-and-folders](https://vercel.com/docs/concepts/deployments/build-step#ignored-files-and-folders)

1.  ```bash deprecated
    # invalid in pull request
    # install
    rm -rf FixIt && git clone -b $VERCEL_GIT_COMMIT_REF https://github.com/Lruihao/FixIt.git FixIt && npm install
    # or
    rm -rf FixIt && git clone https://github.com/Lruihao/FixIt.git FixIt && cd FixIt && git checkout $VERCEL_GIT_COMMIT_SHA && npm install

    # build
    # `BUILD_DRAFTS`: `--buildDrafts` (Preview, Development)
    cd FixIt && npm run babel && hugo -v --source=exampleSite --themesDir ../.. $BUILD_DRAFTS --gc --minify

    # output
    FixIt/exampleSite/public
    ```

2.  ```bash deprecated
    # install

    # last modify date error of posts
    # build
    hugo -v --source=exampleSite --themesDir ../.. --theme $PWD --gc --minify

    # output
    exampleSite/public
    ```

</details>