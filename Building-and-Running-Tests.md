# Version 01.01 - Hale Studio 3.5.0

If not already done, the first step is to clone Hale repository and checkout `3.5.0` tag:

```
> git clone https://github.com/halestudio/hale
> git fetch --tags
> git checkout 3.5.0

> git log -n 1 --oneline
  7078b32 Merge branch 'master' into release
```
Then the next step is too build the necessary Hale maven artifacts:

```
mvn clean install -DskipTests
```

