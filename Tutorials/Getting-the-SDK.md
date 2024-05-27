To acquire our SDK via Gradle dependency from the Maven Central repository, simply add the following snippet to your
`build.gradle` file:

```groovy
dependencies {
    implementation('com.infobip:infobip-rtc:+@aar') {
        transitive = true
    }
}
```