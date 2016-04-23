# Introduction

The project has been using the [Nexus](https://github.com/bmuschko/gradle-nexus-plugin) and [release](https://github.com/townsfolk/gradle-release) plugins for Gradle. 

It is currently transitioning to deploy to Bintray, and host snapshots on oss.jfrog.org. The following instructions will be updated as this work progresses.

# <a name="Pre-conditions"></a>Pre-conditions[](#Pre-conditions)

*   A GPG client is installed on your command line path. For more information, please refer to [http://www.gnupg.org/](http://www.gnupg.org/).
*   You have created your GPG keys and distributed your public key to hkp://pool.sks-keyservers.net/. For more information, please refer to [How To Generate PGP Signatures With Maven](https://docs.sonatype.org/display/Repository/How+To+Generate+PGP+Signatures+With+Maven).
*   You have a [Sonatype JIRA account](https://issues.sonatype.org), which has [approval](https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide#SonatypeOSSMavenRepositoryUsageGuide-3.CreateaJIRAticket) for publishing to the Concordion project.
* You have a Bintray account, and are a member of the [Concordion](https://bintray.com/concordion/) organization.
*   You have configured your gradle.properties, typically located in your ~/.gradle directory: 
```
signing.keyId=your-key-id
signing.password=your-key-password
signing.secretKeyRingFile=your-home-dir/.gnupg/secring.gpg

nexusUsername=your-jira-username
nexusPassword=your-jira-password

bintrayUsername=<your Bintray username>
bintrayApiKey=<your Bintray api key>
```
where _your-key-id_ and _your-key-password_ relate to your GPG key, _your-home-dir_ is set to the location of your home directory which contains the <tt>.gnupg</tt> sub-directory, and  _your-jira-username_ and _your-jira-password_ are the credentials for your Sonatype JIRA account.
 * You have a Java 1.5 JDK installed (the release build checks for compatibility with Java 5 libraries)
 * The environment variable JAVA5_BOOTCLASSPATH is set to the location of the JDK 1.5 `rt.jar` file. For example, `export JAVA5_BOOTCLASSPATH=/local/java/jdk/jdk1.5.0_22/jre/lib/rt.jar`

# Publishing a snapshot

*   Ensure the `gradle.properties` file contains the correct version, and ends with `-SNAPSHOT`.
*   Commit and push all the changes to GitHub.
*   Run `./gradlew -b publish.gradle publishSnapshot`.
*   The snapshot should appear under [https://oss.jfrog.org/artifactory/libs-snapshot/org/concordion](https://oss.jfrog.org/artifactory/libs-snapshot/org/concordion).

# Performing a release

* Commit and push all the changes to GitHub. (The release plugin will fail if you have any changes that aren't committed and pushed.)

* Checkout the master branch, if not already checked out.

* Run `./gradlew clean test javadoc`

* Run `./gradlew -b publish.gradle publishDocs publishRelease`. During this build, Gradle will prompt for the version number of the release, and for the next version number to use. See [here](https://github.com/townsfolk/gradle-release#introduction) for the steps taken by the release plugin.

* Create release notes on Github, selecting the version number of the release as the tag.

* Attach the binary from distributions/concordion-_x.y.z_.zip to the release notes.

## Updating dependent projects

* Update Concordion version in all branches of the concordion-scope-examples project, for example using:
```
#! /bin/bash
for branch in global_parallel global_serial per_example_parallel per_example_parallel_scoped per_example_serial per_example_serial_scoped per_spec_parallel per_spec_serial per_spec_serial_with_example_hooks
do
    git checkout $branch
    git pull
    sed -i 's/concordion:2\.0\.0/concordion:2\.0\.1/g' build.gradle
    ./gradlew test
    git add build.gradle
    git commit -m "Updated concordion version to 2.0.1"
    git push
done
```
* Update Concordion version in all folders of the concordion-tutorial project, for example using:
```
#! /bin/bash
git pull
for folder in complete  documented  initial  instrumented  instrumenting
do./gradlew test
    sed -i 's/concordion:2\.0\.0/concordion:2\.0\.1/g' $folder/build.gradle
done
git add .
git commit -m "Updated concordion version to 2.0.1"
git push
```
  * cd complete
  * 
* Update version numbers in concordion-website/_includes/download.md
* 
## Checking the release

* Copy the new library to the lib folder of the concordion-kickstart project, and remove the old version
* In Eclipse, update the project's classpath to reference the new version
* Update the version numbers in the build.gradle and build.xml files
* Commit and push the changes to this project
* Run the tests with different versions of the JRE to check compatibility with different Java versions

## Releasing the artifacts to Maven Central

The `gradle release` task also triggers the `uploadArchives` task to upload the artifacts to Sonatype&#x27;s OSS staging repository.  

To complete the release, you must Close and Release the artifacts: 

1.  Login to the [Nexus UI](https://oss.sonatype.org/).
2.  Go to Staging Repositories page.
3.  Select the staging repository for org.concordion.
4.  Click the Close button.
5.  After it has closed the repository, select the closed staging repository for org.concordion.
6.  Click the Release button.

For full details, see the [Sonatype OSS Maven Repository Usage Guide](https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide#SonatypeOSSMavenRepositoryUsageGuide-8a.ReleaseIt). 

## Creating a concordion-kickstart distribution

*   Run `ant dist`.

## Uploading the artifacts

* From https://bintray.com/concordion/downloads, select `New version`
  * Use the release number for the name
  * Add a description
  * Click create version
  * Update the VCS tag
  * Open the download page for the new version
    * Upload the `concordion-xxx.zip` file (from `concordion\build\distributions` folder) and `concordion-kickstart-x.x.x.zip` file (from `concordion-kickstart/dist` folder)
  * Save changes
  * Publish

## Update the website

* In the `concordion-website` project, edit:
  * `Download.html` - update the download link and Maven version and release notes
  * `Tutorial.html` and `Tutorial_es.html` - update the version numbers
  * Update the specs:
    * `cp -av build/reports/spec/ ../concordion-website/dist/x.x.x`, where _x.x.x_ is the new version number
    * `find . -name "*.html" -print0 | xargs -0 sed -i 's/x.x.p\/spec/x.x.x\/spec/g'`, where _x.x.x_ is the new version number and _x.x.p_ is the previous version number
  * Commit and push the changes

## Updating Github release notes

* Create new release notes at https://github.com/concordion/concordion/releases

## Update the common extension build project
* In the `concordion-extension-build` project, update the Concordion version in `extension-build.gradle`
* Commit and push

## Announce

* Wait until the [Maven Central](http://repo1.maven.org/maven2/org/concordion/concordion/) and [Concordion website](http://concordion.org/Download.html) changes have propogated
* Announce to the mailing list and Twitter

# Rolling back a release

*   Reset the version number in gradle.properties, and commit and push to GitHub.
*   If the release was pushed to Sonatype OSS, you must Drop the artifacts:
  1. Login to the <a href="https://oss.sonatype.org/" rel="nofollow">Nexus UI</a>.
  2. Go to Staging Repositories page.
  3. Select the staging repository for org.concordion.
  4. Click the Drop button.