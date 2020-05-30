# Introduction

The project has been using the [Nexus](https://github.com/bmuschko/gradle-nexus-plugin) and [release](https://github.com/townsfolk/gradle-release) plugins for Gradle. 

It is deployed to Bintray (which then replicates the release to Maven Central Nexus), with snapshots hosted on oss.jfrog.org. The following instructions will be updated as this work progresses.

# <a name="Pre-conditions"></a>Pre-conditions[](#Pre-conditions)

*   A GPG client is installed on your command line path. For more information, please refer to [http://www.gnupg.org/](http://www.gnupg.org/).
*   You have created your GPG keys and distributed your public key to hkp://pool.sks-keyservers.net/. For more information, please refer to [How To Generate PGP Signatures With Maven](https://docs.sonatype.org/display/Repository/How+To+Generate+PGP+Signatures+With+Maven).
*   You have a [Sonatype JIRA account](https://issues.sonatype.org), which has [approval](https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide#SonatypeOSSMavenRepositoryUsageGuide-3.CreateaJIRAticket) for publishing to the Concordion project.
* You have a Bintray account, and are a member of the [Concordion](https://bintray.com/concordion/) organization.
*   You have configured your gradle.properties, typically located in your ~/.gradle directory: 
```
sonatypeUsername=your-jira-username
sonatypePassword=your-jira-password

bintrayUsername=<your Bintray username>
bintrayApiKey=<your Bintray api key>
bintrayPassphrase=<your Bintray passphrase>
```
where _your-jira-username_ and _your-jira-password_ are the credentials for your Sonatype JIRA account.

# Publishing a snapshot

*   Ensure the `gradle.properties` file contains the correct version, and ends with `-SNAPSHOT`.
*   Commit and push all the changes to GitHub.
*   Run `./gradlew -b publish.gradle publishSnapshot`.
*   The snapshot should appear under [https://oss.jfrog.org/artifactory/libs-snapshot/org/concordion](https://oss.jfrog.org/artifactory/libs-snapshot/org/concordion).

# Performing a release

* Check that `gradle.properties` contains the desired version number.
* Commit and push all the changes to GitHub. (The release plugin will fail if you have any changes that aren't committed and pushed.)
* Checkout the master branch, if not already checked out.
* Run `./gradlew -b publish.gradle publishRelease`. During this build, Gradle will prompt for the version number of the release, and for the next version number to use. See [here](https://github.com/townsfolk/gradle-release#introduction) for the steps taken by the release plugin.
* Check that the specs published to [Github Pages](http://concordion.github.io/concordion/latest/spec/Concordion.html) ok
* Create [release notes](https://github.com/concordion/concordion/releases) on Github, selecting the version number of the release as the tag.
* Attach the binary from distributions/concordion-_x.y.z_.zip to the release notes.

## Updating dependent projects

Wait until the project is published on [Maven Central](http://repo1.maven.org/maven2/org/concordion/concordion/)

* Update Concordion version in all branches of the concordion-scope-examples project, for example using:
```
#! /bin/bash
version=2.1.0
for branch in per_suite_parallel per_suite_serial per_example_parallel per_example_parallel_scoped per_example_serial per_example_serial_scoped per_spec_parallel per_spec_serial per_spec_serial_with_example_hooks
do
    git checkout $branch
    git pull
    sed -i '' "s/concordion:[0-9]\.[0-9]\.[0-9]/concordion:$version/g" build.gradle
    ./gradlew test
    sed -i '' "s/<concordion.version>[0-9]\.[0-9]\.[0-9]/<concordion.version>$version/g" pom.xml
    mvn test
    git add build.gradle
    git add pom.xml
    git commit -m "Updated concordion version to $version"
    git push
done
```
* Update Concordion version in all folders of the concordion-tutorial-java-markdown and concordion-tutorial-java-html projects, for example using:
```
#! /bin/bash
version=2.1.0
git pull
for folder in complete  documented  initial  instrumented  instrumenting
do
    cd $folder
    sed -i '' "s/concordion:[0-9]\.[0-9]\.[0-9]/concordion:$version/g" build.gradle
    sed -i '' "s/<concordion.version>[0-9]\.[0-9]\.[0-9]/<concordion.version>$version/g" pom.xml
    ./gradlew test
    mvn test
    cd ..
done;
git add .
git commit -m "Updated Concordion version to $version"
git push origin master
```
  * cd complete
  * ./gradlew test

* Update version number in concordion-extension-build/extension-build.gradle
* Update version number in concordion-template-java/build.gradle and concordion-template-java/pom.xml
* Update version numbers in concordion-website/_includes/download.md

## Uploading the artifacts

* From https://bintray.com/concordion/downloads, select `New version`
  * Use the release number for the name
  * Add a description
  * Click create version
  * Update the VCS tag
  * Open the download page for the new version
    * Upload the `concordion-xxx.zip` file (from `concordion\build\distributions` folder)
  * Save changes
  * Publish

## Announce

* Announce to the mailing list and Twitter