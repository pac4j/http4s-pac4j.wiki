Edit the `build.sbt` file to a release version.

Release on Maven Central through the [Central Portal](https://central.sonatype.com) (with a Central Portal user token):

```shell
export SONATYPE_USERNAME=xxx
export SONATYPE_PASSWORD=yyy

sbt +publishSigned sonaRelease
```

Set the `build.sbt` file to the next snapshot version.

Snapshots are automatically published by the CI on each push on `master`.
