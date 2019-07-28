At the end of the [HOWTO Create a Runtime Generator](Creator%3A-HOWTO-Create-a-Runtime-Generator) page we stated "That's all!". But actually that isn't entirely true.

Where the Launcher Creator's code generating functionality is concerned that's indeed all that needs to be done, but the Launcher also has _Capabilities_ and a UI. Both of them need to know about new Runtime Generators.

So what more do we need to do?

1. **Update Runtime Enumeration** - Update the `runtime` section in the [META-INF/catalog/enums.yaml](/fabric8-launcher/launcher-application/blob/master/creator/src/main/resources/META-INF/catalog/enums.yaml) to add an entry for your new runtime. It should look something like this:
```yaml
  - id: springboot
    name: Spring Boot
    description: Create stand-alone, production-grade Spring based Applications that
      you can "just run".
    metadata:
      categories:
        - backend
      language: java
      website: https://spring.io/projects/spring-boot
# HERE
  - id: example
    name: Example Runtime
    description: A very interesting story about our runtime
    metadata:
      categories:
        - backend
      language: java
      website: https://example-runtime.org
```
2. **Add Version Enumeration** - In the same file also add a new section for any versions your Runtime supports (there should be at least one):
```yaml
runtime.version.quarkus:
  - id: community
    name: Community
runtime.version.springboot:
  - id: community
    name: Community
# HERE
runtime.version.example:
  - id: community
    name: Community
```
3. **Update Capabilities** - This section is a bit tricky because Capabilities depend on a bunch of parts, having just a Runtime Generator is not enough. Each Capability normally delegates the creation of code to highly specialized Generators. For example, a REST Capability<sup>[1](#restcap)</sup> would delegate the creation of the code for Node.js to a Generator named `rest-nodejs`<sup>[2](#restnode)</sup>. It would be _that_ Generator which would then call the Node.js _Runtime Generator_. And so it would go for all Capabilities. So you first need to make sure you create those specialized Generators before you can continue.
<br><br>Done already? ... Wow, that's quick.
<br><br>So now there's two things left to do:
 - Update the `props.runtime.values` in the `info.json` files of all the Capabilities where you added support for your new runtime. An example where we add support for our `example` Runtime would be:
```json
      "props": [
        {
          "id": "name",
          "name": "Runtime Name",
          "description": "The name of the runtime to use",
          "required": true,
          "shared": true,
          "type": "enum",
          "values": [
            "dotnet",
            "nodejs",
            "springboot",
            "example"
          ]
        },
```
 - Update the code in the Capabilities that deal with runtimes. Look for `runtimeByType()`. Although if you followed the naming used by other Generators you might not have to do anything because the Capabilities try to be clever:
```kotlin
// Returns the corresponding runtime generator depending on the given runtime type
private fun runtimeByType(rt: Runtime): GeneratorConstructor {
    return GeneratorInfo.valueOf("rest-${rt.name}").klazz
}
```
(Meaning it dynamically looks for a Generator with a name that consists of the word `rest-` and the name of the runtime)

After this you _really_ should be done. Phew!

### Further Reading

* <a name="restcap">[1]</a>: [REST Capability](/fabric8-launcher/launcher-application/blob/master/creator/src/main/kotlin/io/fabric8/launcher/creator/catalog/capabilities/Rest.kt#L31) - You can see the current implementation of the Rest Capability and how it delegates its work to specialized Generators
* <a name="restnode">[2]</a>: [Node.js REST Generator](/fabric8-launcher/launcher-application/tree/master/creator/src/main/resources/META-INF/catalog/generators/rest-nodejs#L4) The specialized Generator for REST using Node.js. See how it is based on the Node.js Runtime Generator.
