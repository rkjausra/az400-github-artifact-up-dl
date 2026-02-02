# Github Artifact Demo (Uploading and Downloading)

## One-command scaffolding (PowerShell and Bash)

### Command line to setup whole solution

```bash
# Create root directory and solution
mkdir Az400.Demo.Artifact && cd Az400.Demo.Artifact
dotnet new sln -n Az400.Demo.Artifact

# Create source (App) and tests directories
mkdir src tests

# Create the Console App and add to Solution
dotnet new console -n Az400.Demo.Artifact -o src/Az400.Demo.Artifact
dotnet sln add src/Az400.Demo.Artifact/Az400.Demo.Artifact.csproj

# Create an xUnit Test Project and link it to the App
dotnet new xunit -n Az400.Demo.Artifact.Tests -o tests/Az400.Demo.Artifact.Tests
dotnet add tests/Az400.Demo.Artifact.Tests/Az400.Demo.Artifact.Tests.csproj reference src/Az400.Demo.Artifact/Az400.Demo.Artifact.csproj
dotnet sln add tests/Az400.Demo.Artifact.Tests/Az400.Demo.Artifact.Tests.csproj

# Verify everything builds and tests pass
dotnet build
dotnet test
```


### dockerfile

```bash
# Stage 1: Build
FROM ://mcr.microsoft.com AS build
WORKDIR /app
COPY . .
RUN dotnet restore
RUN dotnet publish src/Az400.Demo.Artifact/Az400.Demo.Artifact.csproj -c Release -o out

# Stage 2: Runtime
FROM ://mcr.microsoft.com
WORKDIR /app
COPY --from=build /app/out .
ENTRYPOINT ["dotnet", "Az400.Demo.Artifact.dll"]
```

### Git command

```bash
git add .
git commit -m "Add artifact upload and download"
git push origin main
```
