# Version 01.01 - Hale Studio 3.5.0

If not already done, the first step is to clone Hale repository and checkout `3.5.0` tag:

```
> git clone https://github.com/halestudio/hale
> cd hale
> git fetch --tags
> git checkout 3.5.0

> git log -n 1 --oneline
  7078b32 Merge branch 'master' into release
```
Then the next step is to build the necessary Hale maven artifacts, go to your hale checkout directory if not already done:

```
> ./build.sh
> ./build.sh installArtifacts
> mvn clean install -DskipTests -T4

> ls ~/.m2/repository/eu/esdihumboldt/rcp-parent
  3.5.0-SNAPSHOT  maven-metadata-local.xml
```

Now, let's build the Hale App-Schema plugin:

```
> git clone https://github.com/geosolutions-it/hale-appschema-plugin
> cd hale-appschema-plugin
> mvn clean install -DskipTests -T4
```

As a final step we run the integration tests: