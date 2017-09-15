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

### vulkan-cts-1.0.2.6

New tests:
 * Add tests for VK_KHR_bind_memory2
 * Add tests for VK_KHR_maintenance2
 * Add tests for VK_KHR_image_format_list
 * Add tests for VK_KHR_sampler_ycbcr_conversion

Fixes:
 * Change required sample counts for storage images
 * Fixup some missing/incorrect flushes and invalidates
 * Make create_buffer test use platform limits
 * dEQP-VK.geometry: use proper layout for sampling the image
 * Fix flakiness in mailbox.display_timing
 * Add more allowed 'dot' alternatives
 * Keep buffer memory alive through BufferView creation
 * Fix combined depth/stencil clear colors.
 * Fixed incorrect calculation of GCD
 * Fix layout transition for WSI tests
 * Respect sampleRateShading availability in interpolate tests
 * Fix regressions in synchronization tests for dedicated allocations
 * Respect maximum workgroup count in SpvAsmInstructionTests
 * Sparse buffer test: allocate memory in one big chunk

[Full change log from 1.0.2.5](/KhronosGroup/VK-GL-CTS/compare/vulkan-cts-1.0.2.5...vulkan-cts-1.0.2.6)

## Previous releases

Please see [releases](/KhronosGroup/VK-GL-CTS/releases) page for full list of past releases.

**NOTE:** Vulkan CTS release 1.0.0.3 and older are expected to not pass on drivers that implement Vulkan API specification version 1.0.21 or later due to a spec change affecting `vkGetPhysicalDeviceImageFormatProperties`.

# OpenGL ES CTS

## Latest release

### opengl-es-cts-3.2.3.2

Fixes:

Remove dEQP-GLES31.*vertex_array.*_invalid_map tests
Check for tessellation/geometry extensions being exposed
Add RENDERBUFFER_VALID bit to R8, RG8 definition
Report Android extension pack tests as not supported
Query MAX_DRAW_BUFFERS if NV_draw_buffers is supported
Add triangle edge guardband for Tex2D lookup diff
Skip OOB SSBO fragment tests for ES3.1 GPUs
Ignore A channel in EGL RGB5_A1 clear color tests
Fix 'verification' spell in enhanced_layouts

[Full change log from 3.2.3.1](/KhronosGroup/VK-GL-CTS/compare/opengl-es-cts-3.2.3.1...opengl-es-cts-3.2.3.2)

## Previous releases

Please see [releases](/KhronosGroup/VK-GL-CTS/releases) page for full list of past releases.