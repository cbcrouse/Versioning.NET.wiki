Welcome to the Versioning.NET wiki!

1. [What is Versioning.NET?](#what-is-versioning.net)
1. [What is Versioning.NET used for?](#what-is-versioning.net-for)
1. [What problem does Versioning.NET solve?](#what-problem-does-versioning.net-solve)
1. [How is Versioning.NET different from other tools?](#how-is-versioning.net-different)

---

## What is Versioning.NET?

A dotnet tool that works with .NET applications to maintain semantic versioning of the assemblies with git integration.

### History of Versioning.NET

This application was once a PowerShell Module. The purpose of translating it into a dotnet tool was motivated by the need to have unit tests, more robust  integrations with git, and reduce the complexity required for both developers and CI/CD environments.

---

## What is Versioning.NET for?

Versioning.NET is a command line tool used to maintain semantic versions in .NET applications and git tags.

---

## What problem does Versioning.NET solve?

Applications that require manual version updates from developers requires time, explanations, documentation, and are prone to human error.
Allowing developers to focus on what they do best and lettings operations such as code versioning happen naturally and with confidence will increase your team's velocity and reduce versioning issues.

---

## How is Versioning.NET different from other tools?

[GitVersion](https://gitversion.net/) aims to solve versioning for a lot of languages. This means that .NET versioning needs will typically be basic and lack customization and flexibility. Versioning.NET aims to be the tool that brings customization and flexibility to versioning .NET code.