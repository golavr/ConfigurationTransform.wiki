In v3.2 i made some breaking changes to csproj file format, as suggested in issue [#1](https://github.com/golavr/ConfigurationTransform/issues/1) by @eclaus.<br/><br/>

**Before**<br/>
<Target Name="AfterCompile" ... ><br/>
<Target Name="AfterPublish" ... ><br/>

**After**<br/>
<Target Name="TransformConfig" AfterTargets="AfterCompile" ... ><br/>
<Target Name="CopyTransformedConfig" AfterTargets="AfterPublish" ... ><br/>

In case you have used this extension prior to v3.2, the following steps are required before using v3.2:<br/>

- Remove using new(v3.2) project menu command:
  - Right click on project in solution explorer.
  - Hit "Remove old Config Transforms".
- Remove Manually:
  - Open csproj file in editor.
  - Remove sections:
<UsingTask ...
<Target Name="AfterCompile" ...
<Target Name="AfterPublish" ...
<Target Name="AfterBuild" ...
  - Save file.

After removal just apply "Add Config Transforms" on all configs you want to transform.