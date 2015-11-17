Most of the steps are taken from [http://central.sonatype.org/pages/apache-maven.html](http://central.sonatype.org/pages/apache-maven.html)

# Build

First run "mvn clean install -Pall" for being sure you are delivering a buildable release.

# Bump version

Set the release version with : "mvn versions:set -DnewVersion=X.Y.Z -Pall" (remove the "-SNAPSHOT" of the current version)

Build: mvn clean install -Pall

Commit the new pom.xml with the bumped release version

Tag the release: "git tag -s leshan-X.Y.Z"

# Deploy

Deploy: "mvn clean deploy -Prelease,all"

Change the version for the next development cycle "mvn versions:set -DnewVersion=X.Y.Z-SNAPSHOT"

Close then release the staging repository on oss.sonatype.org

Git push! (2 commits + new tag)

Add the binary on the github release tab.

# Nearly done!

Wait for the artifact to show up in search.maven.org and announce on the mailing list!
