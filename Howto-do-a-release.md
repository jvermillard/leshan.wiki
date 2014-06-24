Most of the steps are taken from [http://central.sonatype.org/pages/apache-maven.html](http://central.sonatype.org/pages/apache-maven.html)

# Build

First run "mvn clean install" for being sure you are not delivering a buildable release.

# Bump version

Set the release version with : "mvn versions:set -DnewVersion=1.2.3" (remove the "-SNAPSHOT" of the current version)

Build: mvn clean install

Commit the new pom.xml with the bumped release version

Tag the release: "git tag leshan-server-X.Y.Z"

# Deploy

Deploy: "mvn clean deploy -P release"

Change the version for the next development cycle "mvn versions:set -DnewVersion=X.Y.Z-SNAPSHOT"

Git push!

Close the staging repository on oss.sonatype.org

Add the binary on the github release tab

# Nearly done!

Wait for the artifact to show up in search.maven.org and announce on the mailing list!

