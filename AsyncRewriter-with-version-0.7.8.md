On `hotfix/3.0.5`

```
"H:\Dev\Npgsql\src\Npgsql\Npgsql.csproj" (既定のターゲット) (1) ->
(ResolveNuGetPackageAssets ターゲット) ->
  C:\Program Files (x86)\MSBuild\Microsoft\NuGet\Microsoft.NuGet.targets(109,5): error : The package AsyncRewriter with version 0.7.8 could not be found in C:\Users\Sola\.nuget\packages. Run a NuGet package restore to download the package. [H:\Dev\Npgsql\src\Npgsql\Npgsql.csproj]
```

remove `project.lock.json`

```
H:\Dev\Npgsql>del project.lock.json /s
```