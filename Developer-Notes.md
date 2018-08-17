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
To create a new release the process is: 
1. Create a release branch from master and switch to it
2. Use maven release plugin to prepare and then deploy the release

1. Create branch 
```
git checkout -b <release-branch-name>
git checkout <release-branch-name>
```
or use maven release plugin for this as well
```
mvn release:branch -DbranchName=<release-branch-name>
```
2. Maven release

```
mvn release:prepare -B               # This tags master with the release tag “tessera-<version>”
mvn release:perform -B               # This creates the snapshot and release branches, which contain the built jars
```

[Maven release plugin docs](https://maven.apache.org/maven-release/maven-release-plugin/index.html)

Other note print plugin help
```
mvn release:help
```
