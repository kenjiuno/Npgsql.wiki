
```
<system.data>
 <DbProviderFactories>
  <add name="Npgsql Data Provider" invariant="Npgsql" description=".Net Data Provider for PostgreSQL" type="Npgsql.NpgsqlFactory, Npgsql, Version=0.0.0.0, Culture=neutral, PublicKeyToken=5d8b90d52f46fda7" support="FF"/>
 </DbProviderFactories>
</system.data>
```

```
<entityFramework>
 <providers>
  <provider invariantName="Npgsql" type="Npgsql.NpgsqlServices, EntityFramework6.Npgsql" />
 </providers>
</entityFramework>
```