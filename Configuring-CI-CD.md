Adding Versioning.NET to your pipeline is easy! Just follow a few simple steps.

---

## Setting Up Your Pipeline

#### Configure Credentials for Remote Target

Versioning.NET does not ask for your username and password. Instead, it uses the remote target you specify, allowing you to configure credentials in your remote target url. It is recommended to use access tokens for the credentials and not your username and password since tokens can be revoked without affecting your password.

#### Install the Versioning.NET Tool

It's recommended to install a specific version of the tool to avoid your pipeline unexpectedly breaking due to any breaking changes in the tool.

#### Run Command

Run one of the [commands](https://github.com/cbcrouse/Versioning.NET/wiki/Commands) that are supported to automatically version your code!

---

### Sample GitHub Action

```yaml
name: Versioning.NET - Auto Version

on:
  workflow_dispatch:
  push:
    branches: [ "main" ]
    paths: [ "src/**", "tst/**" ]

jobs:
  increment-version:
    runs-on: windows-latest

    steps:
    - name: Checkout
      uses: actions/checkout@v3
      with:
        fetch-depth: 0
  
    - name: Reset Origin with Credentials
      run: |
        git remote set-url origin "https://cbcrouse:${{ secrets.GITHUBACCESSTOKEN }}@github.com/cbcrouse/Versioning.NET.git"
        git checkout ${{ github.ref_name }}

    - name: Install Versioning.NET
      run: |
        dotnet tool install --global Versioning.NET --version 0.7.3

    - name: Increment Version using Git Hints
      run: |
        dotnet-version increment-version-with-git-hints -g "." --branch-name ${{ github.ref_name }} --author-email ${{ secrets.COMMIT_EMAIL }}
```

---

## Troubleshooting

**I have a valid tag on my repository, but I keep receiving this message: "A valid semver tag (e.g. v1.0.0) was not found. Please add a valid semver tag to your repository and try again."**
> If you're using GitHub Actions '[checkout](https://github.com/actions/checkout)', make sure to set the 'fetch-depth' to 0. Azure DevOps and GitHub like to make sure when working with repositories, it's always safe to do so by either detaching HEAD or limiting the scope to just the working branch. Running tests like 'git tag' or 'git branch' in your pipeline is a good starting point to see if your pipeline has the required access and configuration.

**My build agent OS is not supported**

> The operating system support for this tool is limited by the operating system support for [LibGit2Sharp](https://github.com/libgit2/libgit2sharp/).
If you are seeing errors in your build related to missing DLLs, it's likely that your pipeline is not using a supported OS.

Supported operating systems:
* alpine.3.9-x64
* alpine-x64
* debian.9-x64
* debian-arm64
* fedora-x64
* linux-x64
* osx
* rhel-x64
* ubuntu.16.04-arm64
* ubuntu.18.04-x64
* win
* win-x64
* win-x86