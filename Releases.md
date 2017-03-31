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

### vulkan-cts-1.0.2.1

New tests:

 * VK_KHR_push_descriptor
 * VK_KHR_descriptor_update_template

Bug fixes:

 * Write gl_PointSize value when it is undefined
 * dEQP-VK.info.*image_format_properties2* VkImageUsageFlags fix
 * Fix memory management, image layout issues in uploadImageSparse()
 * Do not require unsupported sparse images in image_format_properties test
 * Fix dEQP-VK.api.info.get_physical_device_properties2.properties
 * Fix XCB window dimensions setter
 * Fix issues in Vulkan PointCoord test
 * Fix uint precision issue in pipeline barrier tests
 * Update SPIR-V tools to ab03b87

[Full change log from 1.0.2.0](/KhronosGroup/Vulkan-CTS/compare/vulkan-cts-1.0.2.0...vulkan-cts-1.0.2.1)

## Previous releases

Please see [releases](/KhronosGroup/Vulkan-CTS/releases) page for full list of past releases.

**NOTE:** Vulkan CTS release 1.0.0.3 and older are expected to not pass on drivers that implement Vulkan API specification version 1.0.21 or later due to a spec change affecting `vkGetPhysicalDeviceImageFormatProperties`.