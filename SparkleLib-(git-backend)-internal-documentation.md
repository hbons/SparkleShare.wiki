This page is internal technical documentation for storage backend. It is useful for people who want to implement another SparkleLib client, which would be compatible with current SparkleShare. More here: #523.

Now I am concentrating how Git backend works.

## How repository is set up after clone
### .git/config
    [core]
        ignorecase = false
        filemode = false
        quotepath = false
        packedGitLimit = 128m
        packedGitWindowSize = 128m
    [pack]
        deltaCacheSize = 128m
        packSizeLimit = 128m
        windowMemory = 128m
### .gitignore
List of files to be written to .gitignore resides in `SparkleFetcherBase.cs`
### .gitattributes
Writes list of files that should not be compressed. `SparkleFetcherGit.cs`

## Commit and push
When files are created/modified/deleted, this commit message is created:
\<action1\> \<file1\>
\<action2\> \<file2\>

\<action\>:

- **+** for creation
- **/** for modification
- **-** for deletion

And `git push origin master`.