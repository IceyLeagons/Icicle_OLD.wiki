# Installation
To install Icicle, shade it into your plugin, or just simply download the source code.
The library requires shading, which is up to you!

Replace the X.X.X-SNAPSHOT with the latest version, visible here  (don't include the "v"):
![Sonatype Nexus (Snapshots)](https://img.shields.io/nexus/s/net.iceyleagons/icicle?server=https%3A%2F%2Foss.sonatype.org)

### Source
If you don't want to use Maven or Gradle, you can simply download the source code and put it into your project.

### Maven
```xml
<repository>
    <id>oss-sonatype</id>
    <name>oss-sonatype</name>
    <url>https://oss.sonatype.org/content/repositories/snapshots/</url>
    <snapshots>
        <enabled>true</enabled>
    </snapshots>
</repository>

<dependencies>
    <dependency>
        <groupId>net.iceyleagons</groupId>
        <artifactId>icicle</artifactId>
        <version>X.X.X-SNAPSHOT</version>
    </dependency>
</dependencies>
```

### Gradle
```gradle
repositories {
    maven { url = 'https://oss.sonatype.org/content/repositories/snapshots/' }
}

dependencies {
    implementation 'net.iceyleagons:icicle:X.X.X-SNAPSHOT'
}
```

