Edit the `build.sbt` file to a release version.

```shell
export SONATYPE_USERNAME=xxx
export SONATYPE_PASSWORD=yyy

sbt +publishSigned
```

Set the `build.sbt` file to the next snapshot version.