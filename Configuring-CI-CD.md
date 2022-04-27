Adding Versioning.NET to your pipeline is easy! Just follow a few simple steps.

---

## Setting Up Your Pipeline

#### Configure Credentials for Remote Target

Versioning.NET does not ask for your username and password. Instead, it uses the remote target you specify, allowing you to configure credentials in your remote target url. It is recommended to use access tokens for the credentials and not your username and password since tokens can be revoked without affecting your password.

```yaml
steps:
- powershell: |
   # Write your PowerShell commands here.
   
   Write-Output "Updating origin url..."
   git remote set-url origin "https://cbcrouse:$(GitHubAccessToken)@github.com/cbcrouse/Versioning.NET.git"
   
   git checkout $(Build.SourceBranchName)
  displayName: 'Reset Origin With Credentials'
```

---

#### Install Versioning.NET Tool

```yaml
steps:
- powershell: 'dotnet tool install --global Versioning.NET'
  displayName: 'Install Versioning.NET'
```

---

#### Run Command

```yaml
steps:
- powershell: |
   # Write your PowerShell commands here.
   
   dotnet-version increment-version-with-git -g "$(Build.SourcesDirectory)" -a "devops@versioning.net" -b "$(Build.SourceBranchName)"
   
  displayName: 'Run command'
```

---

## Troubleshooting

**I have a valid tag on my repository, but I keep receiving this message: "A valid semver tag (e.g. v1.0.0) was not found. Please add a valid semver tag to your repository and try again."**
> If you're using GitHub Actions '[checkout](https://github.com/actions/checkout)', make sure to set the 'fetch-depth' to 0. Azure DevOps and GitHub like to make sure when working with repositories, it's always safe to do so by either detaching HEAD or limiting the scope to just the working branch. Running tests like 'git tag' or 'git branch' in your pipeline is a good starting point to see if your pipeline has the required access and configuration.