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

[Vulkan CTS 1.2.7.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.2.7.0)

## Previous releases

Please see [releases](/KhronosGroup/VK-GL-CTS/releases) page for full list of past releases.

**NOTE:** Vulkan CTS release 1.0.0.3 and older are expected to not pass on drivers that implement Vulkan API specification version 1.0.21 or later due to a spec change affecting `vkGetPhysicalDeviceImageFormatProperties`.

# OpenGL ES CTS

## Latest release

[OpenGL ES CTS 3.2.7.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/opengl-es-cts-3.2.7.0)

## Previous releases

Please see [releases](/KhronosGroup/VK-GL-CTS/releases) page for full list of past releases.

# OpenGL CTS

## Latest release

[OpenGL CTS 4.6.1.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/opengl-cts-4.6.1.0)

## Previous releases

Please see [releases](/KhronosGroup/VK-GL-CTS/releases) page for full list of past releases.

# Withdrawn releases

Please confirm that you are not using [a discontinued release](https://github.com/KhronosGroup/VK-GL-CTS/wiki/Overview-of-releases)