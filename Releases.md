VK-GL-CTS releases are git tags of form `<CTS name>-<API major>.<API minor>.<CTS major>.<CTS minor>` where `<API major>` and `<API minor>` match target API version, and `<CTS major>.<CTS minor>` is the CTS version.

`<CTS name>` prefixes are as follows:
 * Vulkan CTS: `vulkan-cts`
 * OpenGL CTS: `opengl-cts`
 * OpenGL ES CTS: `opengl-es-cts`

For example, `vulkan-cts-1.0.2.1` is first bug-fix release (1) of third (2) major Vulkan CTS release for Vulkan API 1.0.

All available tags are listed [here](/KhronosGroup/VK-GL-CTS/releases).

To clone the repository and check out a specific release, run:

```
git clone https://github.com/KhronosGroup/VK-GL-CTS.git -b <release tag>
```

If you have existing clone of the repository you can check out specific release with:

```
git checkout <release tag>
```

# Vulkan CTS

## Latest release

### vulkan-cts-1.0.2.5

New tests:
 * Add tests for VK_KHR_relaxed_block_layouts

Fixes:
 * Select correct memory heap index for memory import
 * Fix layout transition in blitting tests
 * Add metadata bindings in sparse tests
 * Fix incorrect scale in pipeline_barrier tests
 * copies_and_blitting: fix ambiguous signed normalized 1.0 value
 * Relax threshold in cube map filtering tests
 * cross_instance sync: run without VK_KHR_get_memory_requirements2
 * Refactor synchronization test code to avoid compiler warning
 * Fix gcc 5.4 warnings
 * Add option to skip fetch external sources
 * Reduce the max number of concurrent pipeline cache objects

[Full change log from 1.0.2.4](/KhronosGroup/Vulkan-CTS/compare/vulkan-cts-1.0.2.4...vulkan-cts-1.0.2.5)

## Previous releases

Please see [releases](/KhronosGroup/Vulkan-CTS/releases) page for full list of past releases.

**NOTE:** Vulkan CTS release 1.0.0.3 and older are expected to not pass on drivers that implement Vulkan API specification version 1.0.21 or later due to a spec change affecting `vkGetPhysicalDeviceImageFormatProperties`.