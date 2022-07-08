<sub>[Home](./)</sub>

# Satellite Resource Languages
When building/publishing a Console app Net 6.0, I saw multiple language folders (es, ru, etc.). These can be removed by indicating the desired language(s) to include. This involves editing the projects .csproj file. I could not find this setting within Visual Studio project properties.

Line to be added to the PropertyGroup section:

`<SatelliteResourceLanguages>en</SatelliteResourceLanguages>`

Full PropertyGroup example:

```
<PropertyGroup>
  <OutputType>Exe</OutputType>
  <TargetFramework>net6.0</TargetFramework>
  <ImplicitUsings>enable</ImplicitUsings>
  <Nullable>enable</Nullable>
  <SatelliteResourceLanguages>en</SatelliteResourceLanguages>
</PropertyGroup>
```