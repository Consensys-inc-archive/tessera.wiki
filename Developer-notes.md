## Settings xml configuration
To deploy or release tessera you must provide credentials in the servers block in `~/.m2/settings.xml`.

[Maven settings xml reference](https://maven.apache.org/settings.html)

The snippet below assume that the developer has his/her `.ssh` keys setup for his/her GitHub account (see [Adding ssh key to github account](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/)):
```
    <servers>
        <server>
            <id>tessera-snapshot-repo</id>
            <username>git</username>
        </server>
    
        <server>
            <id>tessera-release-repo</id>
            <username>git</username>
        </server>
    </servers>
```

Other authentication options are available but not tested at this time. 

To deploy maven site documentation you'll also require the following: 
```
    <server>         
      <id>tessera-github-pages</id>
      <username>git</username>
    </server>
```
This is not included in the release deployment.

## Create a release
We use the maven release plugin to prepare and then deploy the release.
The process is as follows:
1. Create a release branch from master and switch to it:
```
git checkout -b <release-branch-name>
git checkout <release-branch-name>
```
or use the maven release plugin for this as well:
```
mvn release:branch -DbranchName=<release-branch-name>
```
2. Prepare for the release, and tag the code with the release tag “tessera-&lt;version&gt;”:
```
mvn release:prepare -B
```
3. Build Tessera and create the snapshot and release branches, which contain the built jars:
```
mvn release:perform -B
```
4. Create a release note on GitHub for the relevant tag and attach the jars from the [release branch](https://github.com/jpmorganchase/tessera/tree/releases/com/quorum/tessera).

5. Finally, merge the release branch back to master, via a pull request (do this on github).

[Maven release plugin docs](https://maven.apache.org/maven-release/maven-release-plugin/index.html)

To view plugin help:
```
mvn release:help
```
