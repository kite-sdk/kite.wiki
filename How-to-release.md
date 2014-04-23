This page documents how to make a Kite release. Pre-requisites:
* You must have sent an email to the list saying when the release is planned for and when committers should stop committing to the master branch.
* You must have the correct credentials to commit to the [Kite repo](https://github.com/kite-sdk/kite) and [Kite examples repo](https://github.com/kite-sdk/kite-examples) from the command line. (This [GitHub article about SSH issues](https://help.github.com/articles/error-permission-denied-publickey) has some useful advice if you are getting an error.)
* You must have the necessary credentials in `~/.m2/settings.xml` to deploy artifacts to the Cloudera Maven repository.
* You must add your GitHub credentials to `~/.m2/settings.xml` to deploy the site documentation to GitHub pages (more [details](https://github.com/github/maven-plugins)):
```
<server>
  <id>github</id>
  <password>YOUR-OAUTH2-TOKEN</password>
</server>
```

### Pre-release sanity checks
* Ensure the CI builds are clean:
 * Check the [latest Travis CI builds](https://travis-ci.org/kite-sdk/kite/builds) for master or build locally with:
   * `mvn clean install`
    * `mvn clean install -Dhadoop.profile=1 -Dthrift.version=0.9.0 # see CDK-357 for why we need thrift.version`
* Ensure the java-7 build is clean:
 * `mvn clean install -DjavaVersion=1.7 # switch local JDK to Java 7 first`
* Check that there are no Javadoc warnings: http://sandbox.jenkins.cloudera.com/job/kite/warnings27/trendDetails/?
* If releasing a major version, edit the top-level _pom.xml_ to update `previous.project.version` to the current major version.
* Generate the site documentation locally and read it through. Is anything missing (e.g. new features)? If so, then add more documentation. Are there any new packages that we shouldn't be publishing Javadoc for?
```bash
export MAVEN_OPTS=-Xmx512m
mvn post-site site:stage -DstagingDirectory=/tmp/kite-stage -DtopSiteURL=http://kite-sdk.org
open /tmp/kite-stage/docs/*/index.html
```
* Check _target/site/jdiff/missingSinces.txt_ for missing javadoc documentation and @since tags and fix anything that it reports.

### Generate release notes
* In [JIRA](https://issues.cloudera.org/browse/CDK), create a new release version for the release _after_ the one you are doing.
* If there are any open issues against the release, then fix them or push them to the next release.
* Update _src/site/markdown/release_notes.md_ with a section for the new release describing the high-level changes.
* Push all your changes.

### Do the release
* We use the [Maven release plugin](http://maven.apache.org/maven-release/maven-release-plugin/).
* Change and check in `vers.hadoop-deps` in pom.xml to the current SNAPSHOT version. 
* Comment out the Hadoop 1 modules in kite-hadoop-dependencies/pom.xml and check in. (See [CDK-363](https://issues.cloudera.org/browse/CDK-363).)
* First do a dry run to check everything is working. You will be prompted for the SCM release tag, and the new development version - the defaults should be correct.
```bash
export VERSION=...
mvn release:prepare -DautoVersionSubmodules=true -DreleaseVersion=$VERSION -DdryRun=true
```
* If the dry run worked, then prepare the release. Change and check in `vers.hadoop-deps` in pom.xml to the new version.
```bash
mvn release:clean release:prepare -DautoVersionSubmodules=true -DreleaseVersion=$VERSION
```
* Perform the release - this will deploy the artifacts to Maven.
```bash
mvn release:perform
```
* Note that if anything fails you can rollback with `mvn release:rollback`, although this does not delete tags in the repo, so you should delete these [manually](http://nathanhoad.net/how-to-delete-a-remote-git-tag).
* If you need to run the dry run more than once and know the tests are passing, you can skip the tests using `-Darguments="-DskipTests"` ([source](https://stackoverflow.com/questions/8685100/how-can-i-get-maven-release-plugin-to-skip-my-tests))

### Publish the docs
```bash
export MAVEN_OPTS=-Xmx512m
export REMOTE=origin
git checkout release-$VERSION
mvn site-deploy
git checkout -b gh-pages $REMOTE/gh-pages
git pull $REMOTE gh-pages
rm -rf docs/current
cp -r docs/$VERSION docs/current
git add --all docs/current
git commit -am "Update 'current' link to $VERSION."
git push $REMOTE gh-pages
git checkout master
```
Then check in the jdiff files for the release:
* Copy and commit the jdiff XML file:
```bash
cp ./target/site/jdiff/*.xml ./src/jdiff/
git add src/jdiff
git commit -am "Update jdiff files."
git push $REMOTE master
```

Re-enable hadoop-1 dependencies and update the versions (by hand) to the new SNAPSHOT version:
* Re-enable the Hadoop 1 modules in kite-hadoop-dependencies/pom.xml.

### Update kite-examples and associated integration tests
* Update the `master` branch:
```bash
# in the kite-examples project
SED="sed -i ''" # on Linux omit argument after -i: "sed -i"
VERSION=... # e.g., 0.10.0
git checkout master
git merge -X theirs snapshot # merge all changes from snapshot
for module in $(ls -d -- */); do
  (cd $module; mvn versions:set -DnewVersion=$VERSION -DgenerateBackupPoms=false)
done
# Edit all POMs that reference Kite to use the current version
find . -name pom.xml | xargs $SED "s|<kite-version>.*</kite-version>|<kite-version>$VERSION</kite-version>|"
git commit -am "Update stable examples for version $VERSION"
git push $REMOTE master
# build so the integration tests can run
for module in $(ls -d -- */); do
  (cd $module; mvn clean install)
done
```
* Create a new branch for the current version:
```bash
git checkout master
git checkout -b $VERSION
git push $REMOTE $VERSION
```
* Update the `snapshot` branch:
```bash
VERSION=... # e.g.,  # e.g., 0.10.1-SNAPSHOT
git checkout snapshot
git merge -X theirs master # merge all changes from master
for module in $(ls -d -- */); do
  (cd $module; mvn versions:set -DnewVersion=$VERSION -DgenerateBackupPoms=false)
done
# Edit all POMs that reference Kite to use the current version
find . -name pom.xml | xargs $SED "s|<kite-version>.*</kite-version>|<kite-version>$VERSION</kite-version>|"
git commit -am "Update snapshot examples for version $VERSION"
git push $REMOTE snapshot
```
* Update `kite-examples-integration-tests` for the new version and run against the QuickStart VM:
```bash
# in the kite-examples-integration-tests project
VERSION=... # e.g., 0.10.0
git checkout master
git merge -X theirs snapshot # merge all changes from snapshot
mvn versions:set -DnewVersion=$VERSION -DgenerateBackupPoms=false
# Edit all POMs that reference Kite to use the new, non-snapshot version
find . -name pom.xml | xargs $SED "s|<kite-version>.*</kite-version>|<kite-version>$VERSION</kite-version>|"
git diff
# run the tests against the QuickStart VM (see instructions at https://github.com/cloudera/kite-examples-integration-tests)
mvn clean verify
git commit -am "Update to use version $VERSION artifacts."
git push $REMOTE master
```
* Update the snapshot branch too:
```bash
VERSION=... # e.g., 0.10.1-SNAPSHOT
git checkout snapshot
git merge -X theirs master # merge all changes from master
mvn versions:set -DnewVersion=$VERSION -DgenerateBackupPoms=false
# Edit all POMs that reference Kite to use the new, non-snapshot version
find . -name pom.xml | xargs $SED "s|<kite-version>.*</kite-version>|<kite-version>$VERSION</kite-version>|"
git diff
# run the tests against the QuickStart VM (see instructions at https://github.com/cloudera/kite-examples-integration-tests)
mvn clean verify
git commit -am "Prepare for next development iteration $VERSION"
git push $REMOTE snapshot
```

### Post-release sanity checks
* Run a sanity check such as trying one of the examples.

### Post-release tasks
* In JIRA, under [Manage Versions](https://issues.cloudera.org/secure/project/ManageVersions.jspa?pid=10143), click 'release' to show the version is released.

### Announce the release
* Consult a previous release for an example.