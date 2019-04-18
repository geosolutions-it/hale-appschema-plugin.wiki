# Version 01.01 - Hale Studio 3.5.0

If not already done, the first step is to clone Hale repository and checkout `3.5.0` tag:

```
> git clone https://github.com/halestudio/hale
> cd hale
> git fetch --tags
> git checkout 3.5.0

> git log -n 1 --oneline
  7078b32 Merge branch 'master' into release
```
Then the next step is to build the necessary Hale maven artifacts, go to your hale checkout directory if not already done:

```
> ./build.sh
> ./build.sh installArtifacts
> mvn clean install -DskipTests -T4

> ls ~/.m2/repository/eu/esdihumboldt/rcp-parent
  3.5.0-SNAPSHOT  maven-metadata-local.xml
```

Now, let's build the Hale App-Schema plugin:

```
> git clone https://github.com/geosolutions-it/hale-appschema-plugin
> cd hale-appschema-plugin
> mvn clean install -DskipTests -T4
```

As a final step we run the integration tests, the AppSchemaTests product should have been created (“materialized” in Tycho’s parlance) in the folder:
```
io/plugins/it.geosolutions.hale.io.appschema.test.product/target/products
```
In particular, a native launcher called hale_appschema_tests for the product should be available in the subfolder:
```
it.geosolutions.hale.appschema.tests/linux/gtk/x86_64/
```

Run the test product using its native launcher:
```
hale_appschema_tests -out report.xml
```

The -out option is useful to save the outcome of the tests in an XML file.

Parse the report file to find out if any test has failed. Sample report:
```xml
<testsuite errors="0" failures="2" name="unknown" skip="0" tests="31" time="37.475">
  <properties/>
  <testcase classname="it.geosolutions.hale.io.geoserver.rest.NamespaceResourceTest" name="testSerializeWithId" time="0.166"/>
  <testcase classname="it.geosolutions.hale.io.geoserver.rest.NamespaceResourceTest" name="testSerializeIsolated" time="0.002"/>
  <testcase classname="it.geosolutions.hale.io.geoserver.rest.NamespaceResourceTest" name="testSerializeDefault" time="0.002"/>
  <testcase classname="it.geosolutions.hale.io.appschema.model.FeatureChainingComplexTypeTest" name="testRead" time="0.6"/>
  <testcase classname="it.geosolutions.hale.io.appschema.model.FeatureChainingComplexTypeTest" name="testBackAndForth" time="0.158"/>
  <testcase classname="it.geosolutions.hale.io.appschema.writer.AppSchemaMappingTest" name="testFeatureGmlIdEncoding" time="0.047"/>
  <testcase classname="it.geosolutions.hale.io.appschema.writer.AppSchemaMappingTest" name="testNilReasonOnNotNillableElement" time="0.153"/>
  <testcase classname="it.geosolutions.hale.io.appschema.writer.AppSchemaMappingTest" name="testFeatureChainingJoin" time="0.05"/>
  <testcase classname="it.geosolutions.hale.io.appschema.writer.AppSchemaMappingTest" name="testXmlAttributeEncodingQualified" time="0.002"/>
  <testcase classname="it.geosolutions.hale.io.appschema.writer.AppSchemaMappingTest" name="testDateExtractionHandler" time="0.0"/>
  <testcase classname="it.geosolutions.hale.io.appschema.writer.AppSchemaMappingTest" name="testXrefJoinHandler" time="0.001"/>
  <testcase classname="it.geosolutions.hale.io.appschema.writer.AppSchemaMappingTest" name="testRenameHandler" time="0.0"/>
  <testcase classname="it.geosolutions.hale.io.appschema.writer.AppSchemaMappingTest" name="testNestedJoinHandler" time="0.0"/>
  <testcase classname="it.geosolutions.hale.io.appschema.writer.AppSchemaMappingTest" name="testGmlGeometryPropertyIdEncoding" time="0.002"/>
  <testcase classname="it.geosolutions.hale.io.appschema.writer.AppSchemaMappingTest" name="testRetypeHandler" time="0.0"/>
  <testcase classname="it.geosolutions.hale.io.appschema.writer.AppSchemaMappingTest" name="testEncodeIfEmptyTrue" time="0.001"/>
  <testcase classname="it.geosolutions.hale.io.appschema.writer.AppSchemaMappingTest" name="testEncodeIfEmptyFalse" time="0.074"/>
  <testcase classname="it.geosolutions.hale.io.appschema.writer.AppSchemaMappingTest" name="testFormattedStringHandler" time="0.0"/>
  <testcase classname="it.geosolutions.hale.io.appschema.writer.AppSchemaMappingTest" name="testGenericGeometryPropertyIdEncoding" time="0.001"/>
  <testcase classname="it.geosolutions.hale.io.appschema.writer.AppSchemaMappingTest" name="testAssignHandler" time="0.001"/>
  <testcase classname="it.geosolutions.hale.io.appschema.writer.AppSchemaMappingTest" name="testGeometryEncoding" time="0.001"/>
  <testcase classname="it.geosolutions.hale.io.appschema.writer.AppSchemaMappingTest" name="testNillable" time="0.001"/>
  <testcase classname="it.geosolutions.hale.io.appschema.writer.AppSchemaMappingTest" name="testClassificationHandler" time="0.012"/>
  <testcase classname="it.geosolutions.hale.io.appschema.writer.AppSchemaMappingTest" name="testXmlAttributeEncodingUnqualified" time="0.0"/>
  <testcase classname="it.geosolutions.hale.io.appschema.writer.AppSchemaMappingTest" name="testMathematicalExpressionHandler" time="0.001"/>
  <testcase classname="it.geosolutions.hale.io.appschema.writer.AppSchemaFileWriterTest" name="testWriteArchive" time="0.927"/>
  <testcase classname="it.geosolutions.hale.io.appschema.writer.AppSchemaFileWriterTest" name="testProject" time="0.0"/>
  <testcase classname="it.geosolutions.hale.io.appschema.writer.AppSchemaFileWriterTest" name="testWriteMappingFile" time="0.086"/>
  <testcase classname="it.geosolutions.hale.io.geoserver.rest.WorkspaceResourceTest" name="testSerializeWithId" time="0.001"/>
  <testcase classname="it.geosolutions.hale.io.geoserver.rest.WorkspaceResourceTest" name="testSerializeIsolated" time="0.001"/>
  <testcase classname="it.geosolutions.hale.io.geoserver.rest.WorkspaceResourceTest" name="testSerializeDefault" time="0.002"/>
</testsuite>
```
