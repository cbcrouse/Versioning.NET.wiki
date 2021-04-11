1. [increment-version](#increment-version)
1. [increment-version-with-git](#increment-version-with-git)

---

## increment-version

Running this command allows you to modify the version in .csproj files by a specified increment. 

```bash
Usage: dotnet-version increment-version [options]

Options:
  -d|--directory <DIRECTORY>                  Directory
  -v|--version-increment <VERSION_INCREMENT>  VersionIncrement
                                              Allowed values are: Unknown, None, Patch, Minor, Major.
  -e|--exit-beta                              ExitBeta
  -?|-h|--help                                Show help information.
```

---

## increment-version-with-git

Running this command allows you to modify the version in .csproj files by a specified increment and commits the change to the specified branch. In order for this command to work as intended, it's important that your commits follow the [commit convention](https://github.com/cbcrouse/Versioning.NET/blob/main/docs/commit_message_standards.md). For authorization issues, see [configuring remote target](https://github.com/cbcrouse/Versioning.NET/wiki/Configuring-CI-CD#configure-credentials-for-remote-target).

```bash
Usage: dotnet-version increment-version-with-git [options]

Options:
  -g|--git-directory <GIT_DIRECTORY>  GitDirectory
  -t|--remote-target <REMOTE_TARGET>  RemoteTarget
  -b|--branch-name <BRANCH_NAME>      BranchName
  -a|--author-email <AUTHOR_EMAIL>    AuthorEmail
  -?|-h|--help                        Show help information.
```