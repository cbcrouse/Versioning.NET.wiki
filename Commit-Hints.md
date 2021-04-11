When working with git integration, certain actions can be performed by including special text in your commit message.

|Command | Description | Example Commit |
|--------|---------|---------|
| #breaking | Will cause the increment to increase by Major. If the version is below 1.0.0, the increment will increase by Minor. | feat(Persistence): Updated user table columns #breaking
| [exit beta] | Will cause the versioning tool to bring the version out of beta. (e.g. 0.8.2 will go to 1.0.0) | feat(Versioning): Completed dotnet tool [exit beta] |
| [skip ci] | Azure DevOps build will not kick off. | docs(README): Updated documentation [skip ci] |
| [skip hint] | Commit will not be included when determining the version increment. | style(README): Updated spacing [skip hint] |

---

Found in [GitCommitVersionInfo](https://github.com/cbcrouse/Versioning.NET/blob/3e0c5948c97bc6387dc3e40df2a1937b5f24fb8d/src/Domain/Entities/GitCommitVersionInfo.cs). When following the [commit standards](https://github.com/cbcrouse/Versioning.NET/blob/main/docs/commit_message_standards.md), the `type` determines the initial increment.

```csharp
return type.ToLower() switch
{
    "feat" => VersionIncrement.Minor,
    "fix" => VersionIncrement.Patch,
    "build" => VersionIncrement.Patch,
    "config" => VersionIncrement.Patch,
    "docs" => VersionIncrement.Patch,
    "perf" => VersionIncrement.Patch,
    "refactor" => VersionIncrement.Patch,
    "resolve" => VersionIncrement.Patch,
    "style" => VersionIncrement.Patch,
    "test" => VersionIncrement.Patch,
    "ci" => VersionIncrement.Patch,
    _ => VersionIncrement.Unknown
};
```