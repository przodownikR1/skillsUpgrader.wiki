przodownik ~/b/skillsUpgrader (master↑1|●1✚5)$ gradle sonarqube --stacktrace                                                                                                                                 22:06
Parallel execution is an incubating feature.
compile
Using Spring Boot version: [1.4.3.RELEASE]
Using Java version: [1.8.0_111]
:compileJava UP-TO-DATE
:processResources UP-TO-DATE
:classes UP-TO-DATE
:compileTestJava UP-TO-DATE
:processTestResources UP-TO-DATE
:testClasses UP-TO-DATE
:junitPlatformTest UP-TO-DATE
:test SKIPPED
:sonarqube

FAILURE: Build failed with an exception.

* What went wrong:
org.gradle.internal.jvm.Jvm.getRuntimeJar()Ljava/io/File;

* Try:
Run with --info or --debug option to get more log output.

* Exception is:
java.lang.NoSuchMethodError: org.gradle.internal.jvm.Jvm.getRuntimeJar()Ljava/io/File;
        at org.sonarqube.gradle.SonarQubePlugin.getLibraries(SonarQubePlugin.java:363)
        at org.sonarqube.gradle.SonarQubePlugin.configureSourceDirsAndJavaClasspath(SonarQubePlugin.java:308)
