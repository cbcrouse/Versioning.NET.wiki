Adding Versioning.NET to your pipeline is easy! Just follow a few simple steps.

---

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