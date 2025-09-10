# Rider XML Issue Reproduction

## The issue
When a plugin has 
`<backend.actions.support language="XML" implementationClass="com.jetbrains.rider.actions.RiderActionSupportPolicy" />`
in its `plugin.xml`, XML stops auto-closing tags and trying to paste values into the opening tag will mess up the XML
instead of replacing the text in the closing tag.

## Reproduction

### Setting up the plugin
This repository was created by following the [Rider Plugin Template](https://github.com/JetBrains/resharper-rider-plugin)
and then adding the following to the plugin.xml

```xml
    <extensions defaultExtensionNs="com.intellij">
        <backend.actions.support language="XML"
                                 implementationClass="com.jetbrains.rider.actions.RiderActionSupportPolicy" />
    </extensions>
```

### Reproducing
Running the `runIde` gradle task should open Rider at the `fixtures/` folder, which just contains `Test.xml` to reproduce
the issue, copy the text `parent` into the clipboard, highlight the text `something` in the opening tag of
`<something></something>` and then paste from the clipboard. The XML file will end up looking as below and you won't be
able to edit the file anymore until you close and re-open the file.

```xml
<parent>
    <parent></something/parent>
```

