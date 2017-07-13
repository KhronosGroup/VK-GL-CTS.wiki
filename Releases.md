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

### vulkan-cts-1.0.2.4

New tests:
 * Add tests for VK_KHR_external_fence
                 VK_KHR_external_fence_capabilities
                 VK_KHR_external_fence_fd
                 VK_KHR_external_fence_win32
 * Add tests for VK_KHR_external_semaphore
                 VK_KHR_external_semaphore_capabilities
                 VK_KHR_external_semaphore_fd
                 VK_KHR_external_semaphore_win32
 * Add tests for VK_KHR_external_memory
                 VK_KHR_external_memory_capabilities
                 VK_KHR_external_memory_fd
                 VK_KHR_external_memory_win32
 * Add tests for VK_KHR_win32_keyed_mutex
 * Add tests for VK_KHR_dedicated_allocation
 * Add tests for VK_KHR_get_memory_requirements2
 * Add tests for VK_KHR_16bit_storage
 * Add tests for VK_KHR_storage_buffer_storage_class
 * Add tests for VK_KHR_variable_pointers

Improvements:
 * Refactor X11 and wayland platforms to run alongside each other
 * Improve GLSL source program support
 * Cherry-pick SPIR-V assembly test improvements
 * Add 32 to 16 bit float conversion w.r.t rounding mode
 * Add create functions for common Vulkan types
 * Add deInt64 alignment functions to delibs

Fixes:
 * Fix and inline the Image::getPixelOffset helper
 * Do not report warning if OOM testing is incomplete
 * Check sampler_mirror_clamp_to_edge extension in tex filter tests
 * Add more alternatives to reflect() precision tests
 * Import fixes from Android Vulkan CTS 1.0.2 branch
 * Fix Vulkan null driver
 * Fixed invalid usage of VkBufferImageCopy struct
 * Fix an incorrect layout transition
 * Check 'drawIndirectFirstInstance' feature to run indirect draw tests
 * Allow pop-free clipping for lines
 * Atomic counter tests rely on stores to SSBOs
 * Add missing flushes for buffer view access tests
 * Slightly increase threshold in dEQP-VK.draw.basic_draw.draw_indirect
 * Add missing flush for opaque_type_indexing tests
 * Touch watchdog before freeing objs in max_concurrent
 * Check for shaderFloat64 before creating shaders
 * Defer device creation until after feature checks
 * Use transfer queue with vkCmdFillBuffer
 * Remove individual 3D slice layout transitions

[Full change log from 1.0.2.3](/KhronosGroup/Vulkan-CTS/compare/vulkan-cts-1.0.2.3...vulkan-cts-1.0.2.4)

## Previous releases

Please see [releases](/KhronosGroup/Vulkan-CTS/releases) page for full list of past releases.

**NOTE:** Vulkan CTS release 1.0.0.3 and older are expected to not pass on drivers that implement Vulkan API specification version 1.0.21 or later due to a spec change affecting `vkGetPhysicalDeviceImageFormatProperties`.