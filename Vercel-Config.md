```
Framework Preset: Hugo
Root Directory: ./ (Include source files outside of the Root Directory in the Build Step.)
```

- useful

    ```bash useful
    # install
    git clone https://github.com/Lruihao/FixIt.git FixIt && rm -rf FixIt/.git && cp -rf .git FixIt/.git && cd FixIt && git checkout $VERCEL_GIT_COMMIT_SHA

    # build
    hugo -v --source=FixIt/exampleSite --themesDir ../.. --theme $PWD --gc --minify

    # output
    FixIt/exampleSite/public
    ```

    > By default, Vercel ignores certain files and folders for security and performance reasons, preventing them from being uploaded during the deployment process. [#ignored-files-and-folders](https://vercel.com/docs/concepts/deployments/build-step#ignored-files-and-folders)

- deprecated

    ```bash deprecated
    # install

    # last modify date error of posts
    # build
    hugo -v --source=exampleSite --themesDir ../.. --theme $PWD --gc --minify

    # output
    exampleSite/public
    ```

    ```bash deprecated
    # invalid in pull request
    # install
    git clone https://github.com/Lruihao/FixIt.git FixIt && cd FixIt && git checkout $VERCEL_GIT_COMMIT_SHA

    # build
    hugo -v --source=FixIt/exampleSite --themesDir ../.. --gc --minify

    # output
    FixIt/exampleSite/public
    ```