# Introduction

The project is using the [Nexus](https://github.com/bmuschko/gradle-nexus-plugin) and [release](https://github.com/townsfolk/gradle-release) plugins for Gradle. 

# <a name="Pre-conditions"></a>Pre-conditions[](#Pre-conditions)

*   A GPG client is installed on your command line path. For more information, please refer to [http://www.gnupg.org/](http://www.gnupg.org/).
*   You have created your GPG keys and distributed your public key to hkp://pool.sks-keyservers.net/. For more information, please refer to [How To Generate PGP Signatures With Maven](https://docs.sonatype.org/display/Repository/How+To+Generate+PGP+Signatures+With+Maven).
*   You have a [Sonatype JIRA account](https://issues.sonatype.org), which has [approval](https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide#SonatypeOSSMavenRepositoryUsageGuide-3.CreateaJIRAticket) for publishing to the Concordion project.
*   You have configured your gradle.properties, typically located in your ~/.gradle directory:
```
signing.keyId=your-key-id
signing.password=your-key-password
signing.secretKeyRingFile=your-home-dir/.gnupg/secring.gpg

nexusUsername=your-jira-username
nexusPassword=your-jira-password
```

  where _your-key-id_ and _your-key-password_ relate to your GPG key, _your-home-dir_ is set to the location of your home directory which contains the <tt>.gnupg</tt> sub-directory, and  _your-jira-username_ and _your-jira-password_ are the credentials for your Sonatype JIRA account.

# Publishing a snapshot

*   Ensure the <tt>gradle.properties</tt> file contains the correct version, and ends with <tt>-SNAPSHOT</tt>.
*   Commit and push all the changes to GitHub.
*   Run <tt>gradle uploadArchives</tt>.
*   The snapshot should appear under [https://oss.sonatype.org/content/repositories/snapshots/org/concordion/concordion](https://oss.sonatype.org/content/repositories/snapshots/org/concordion/concordion).

# Performing a release

*   Commit and push all the changes to GitHub. (The release plugin will fail if you have any changes that aren&#x27;t committed and pushed.)
*   Run <tt>gradle release</tt>. During this build, Gradle will prompt for the version number of the release, and for the next version number to use. See [here](https://github.com/townsfolk/gradle-release#introduction) for the steps taken by the release plugin.

## Releasing the artifacts to Maven Central

The <tt>gradle release</tt> task also triggers the <tt>uploadArchives</tt> task to upload the artifacts to Sonatype&#x27;s OSS staging repository.  

To complete the release, you must Close and Release the artifacts: 

1.  Login to the [Nexus UI](https://oss.sonatype.org/).
2.  Go to Staging Repositories page.
3.  Select the staging repository for org.concordion.
4.  Click the Close button.
5.  After it has closed the repository, select the closed staging repository for org.concordion.
6.  Click the Release button.

For full details, see the [Sonatype OSS Maven Repository Usage Guide](https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide#SonatypeOSSMavenRepositoryUsageGuide-8a.ReleaseIt). 

# Rolling back a release

*   Reset the version number in gradle.properties, and commit and push to GitHub.
*   If the release was pushed to Sonatype OSS, you must Drop the artifacts:
  1. Login to the <a href="https://oss.sonatype.org/" rel="nofollow">Nexus UI</a>.
  2. Go to Staging Repositories page.
  3. Select the staging repository for org.concordion.
  4. Click the Drop button.