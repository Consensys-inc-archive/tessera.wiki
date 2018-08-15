## Settings xml configuration
To deploy or release tessera you must provide credentials in the servers block in `~/.m2/settings.xml`.

[Maven settings xml reference](https://maven.apache.org/settings.html)

The snippet below assume that the developer has his/her .ssh keys setup for his/her GitHub account [Adding ssh key to github account](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/)
```

    
    <server>
        <id>tessera-snapshot-repo</id>
        <username>git</username>
    </server>
    
    <server>
        <id>tessera-release-repo</id>
        <username>git</username>
    </server>
```

Other authentication options are available but not tested at this time. 

To deploy maven site documentation you'll also require the following: 
```
    <server>         
      <id>tessera-github-pages</id>
      <username>git</username>
    </server>
```
