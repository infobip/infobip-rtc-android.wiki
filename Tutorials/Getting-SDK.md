You can get our SDK through Gradle dependency which you pull from the jCenter maven repository. Just add this snippet to
your `build.gradle`:

```groovy
dependencies {
    ...
    implementation ('com.infobip:infobip-rtc:+@aar') {
            transitive = true
    }
}
```
