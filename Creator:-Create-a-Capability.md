## Creating a Capability

These are the requirements for making a _Capability_:

 - _Capabilities_ need resources that are stored subfolders of the [catalog/capabilities](/fabric8-launcher/launcher-application/blob/master/creator/src/main/resources/META-INF/catalog/capabilities) folder in the [resources/META-INF](/fabric8-launcher/launcher-application/blob/master/creator/src/main/resources/META-INF) folder of the [Creator module](/fabric8-launcher/launcher-application/blob/master/creator/)
 - The folder name should be lower case and only contain letters (eg. "superduper")
 - In that folder a file named `info.json` must exist with the following contents:
```json
{
  "type": "capability",
  "name": "Short description",
  "description": "Some longer description for the Capability",
  "props": [
    PropertyDefinition...
  ]
}
```
 - _Capabilities_ also need a class that must be created in the `io.fabric8.launcher.creator.catalog.capabilities` package
 - The class must have the same name as the folder but now Camel Cased (and without dashes, eg. "SuperDuper")
 - The class must implement [Capability](/fabric8-launcher/launcher-application/blob/master/creator/src/main/kotlin/io/fabric8/launcher/creator/core/catalog/Capability.kt#L7).
 - It's recommended the class extends [BaseCapability](/fabric8-launcher/launcher-application/blob/master/creator/src/main/kotlin/io/fabric8/launcher/creator/core/catalog/Capability.kt#L15).

### The Capability class

A _Capability_ normally just calls on a bunch of _Generators_ to do its work. All of that is done in a single method that gets called when the _Capability_ gets "applied" to the project that we're generating. To do that it must implement [Capability](/fabric8-launcher/launcher-application/blob/master/creator/src/main/kotlin/io/fabric8/launcher/creator/core/catalog/Capability.kt#L7).

This is what the API looks like:

```kotlin
fun apply(resources: Resources, props: Properties, extra: Properties): Resources
```

When called the _Capability_ takes all the _Generators_ it will use, prepares the properties that it will
pass on to each of them and calls their `apply()` function one by one. The end result will be that the generated
project will have all the necessary files and a Resource list with all the necessary builds, deployments, services,
routes, config maps and secrets the user's project needs to run on OpenShift.

See [Implementation Details](Creator%58-Implementation-details) for more details on using this API.
