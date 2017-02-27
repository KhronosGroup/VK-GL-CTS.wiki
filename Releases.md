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

**NOTE:** Release 1.0.0.3 and older are expected to not pass on drivers that implement specification version 1.0.21 or later due to a spec change affecting `vkGetPhysicalDeviceImageFormatProperties`.

### vulkan-cts-1.0.2.0

Second major Vulkan 1.0 CTS update. This release adds over 60 new test
sets that contain ~27k unique test cases in total.

Three new KHR extensions are covered by this release:

 * VK_KHR_get_physical_device_properties2
 * VK_KHR_shader_draw_parameters
 * VK_KHR_maintenance1

Other new tests include:

 * Sample shading
 * Multisampled images
   * Image load/store
   * Resolve blits
 * Extended image tests
   * Image filtering
   * Image copies
   * Image blits
   * More image combinations (NPOT sizes etc.)
 * Extended vertex attribute setup tests
 * Extended shader built-in variable tests
 * Improved pipeline barrier tests
   * More shader stages and commands
 * Scissoring
 * Sparse resources
 * Improved draw command tests
   * Instanced draws
   * VertexIndex with indexed indirect draws
 * Input attachments
 * Dynamic indexing of push constants
 * User clip planes
 * Geometry shaders
 * Extended multi-queue tests
   * "Unusual" queue types
 * Various API corner-cases

### vulkan-cts-1.0.1.2

Fixes:

 * dEQP-VK.api.image_clearing: Use the correct aspects for depth/stencil attachments
 * copy_and_blit.blit_image: loosen threshold of float/float blits
 * copy_and_blit.blit_image: fix threshold computation
 * Remove tess/geom tests relying on default PointSize
 * Relax precision in OpTextureQueryLod tests
 * Fix OpVariable position in OpInBoundsAccessChain tests.
 * Update glslang (use SampledImage with OpImageQueryLod)
 * Use tex lookup verifier in ImageSamplingInstance
 * COUNT_1_BIT is required min for sampledImageIntegerSampleCounts
 * Bugfix: use SPARSE_BINDING flag in sparse_resources test
 * dEQP-VK.sparse_resources.shader_intrinsics: OpCompositeExtract needs value id
 * dEQP-VK.sparse_resources.shader_intrinsics*gather: fix possible of-by-one errors
 * dEQP-VK.compute: Fix layout of storage image descriptor
 * Bugfix: use normalized coords in glsl sampler tests

Other:

 * Remove XML mustpass lists

[Full change log from 1.0.1.1](/KhronosGroup/Vulkan-CTS/compare/vulkan-cts-1.0.1.1...vulkan-cts-1.0.1.2)

### vulkan-cts-1.0.1.1

New tests and improvements:

 * Validate KHR extensions reported by the driver
 * Added xcb and xlib platform support for Vulkan

Bug fixes:

 * Remove use of alloc recorder from descriptor_pool.repeated_reset
 * Fix alignment issues in uploading image data in ShaderExecutor
 * blit_image: compute validation threshold based on I/O formats
 * Fix VK_IMAGE_USAGE_TRANSIENT_ATTACHMENT_BIT handling in query tests
 * Do not require TRANSIENT usage support without other RT usages
 * Fix incorrect limits in device properties test
 * Fix clip_volume test drawing points
 * Remove invalid precision qualifier usage
 * Do not use pointer value after deleting it
 * Fix barrier stage masks in synchronization tests
 * Fix required sample counts per spec issue 478

See full [change log](/KhronosGroup/Vulkan-CTS/compare/vulkan-cts-1.0.1.0...vulkan-cts-1.0.1.1) for details.

### vulkan-cts-1.0.1.0

First major Vulkan CTS update since the initial 1.0.0.0 release.
This release adds 27649 new tests in total, covering following areas:

 * Image copies and blits
 * Pipeline cache
 * Synchronization primitives
 * Sparse resources
 * Tessellation
 * SPIR-V specialization constants
 * More SPIR-V opcodes
   * Atomics for buffers and images
   * Texture lookup and query instructions
   * Shader derivatives
 * Fixed-function primitive processing
   * Rasterization
   * Clipping
   * Culling
   * Early fragment tests
   * Interpolation
   * Multisampling
   * WSI extensions

### vulkan-cts-1.0.0.4

Bug fixes:

 * Changes to image format properties query tests
   * Updated to reflect latest spec language on allowed sample counts
   * Fixed TRANSIENT usage flag handling
 * Updated glslang
   * Fixes RelaxedPrecision decoration issues in few tests
 * Updated command line for generating git log for CTS submission package

See full [change log](/KhronosGroup/Vulkan-CTS/compare/vulkan-cts-1.0.0.3...vulkan-cts-1.0.0.4) for details.

### vulkan-cts-1.0.0.3
This release includes several fixes for issues uncovered by running
the tests using validation layers. See full [change log](/KhronosGroup/Vulkan-CTS/compare/vulkan-cts-1.0.0.2...vulkan-cts-1.0.0.3) for details.

### vulkan-cts-1.0.0.2

 * Vulkan CTS is now licensed under Apache 2 license.
 * Changed tests to follow the latest specification rules about `VkApplicationInfo::apiVersion` patch version checking. The driver is now expected to ignore patch number entirely when checking for version compatibility.
 * Significantly improved validation of device feature and limit query results in `dEQP-VK.api.info` tests.
 * Added new `--deqp-log-flush` command line option.
 * Various test code bug fixes.

See full [change log](/KhronosGroup/Vulkan-CTS/compare/vulkan-cts-1.0.0.1...vulkan-cts-1.0.0.2) for more details.

### vulkan-cts-1.0.0.1
This release addresses various test issues. See full [change log](/KhronosGroup/Vulkan-CTS/compare/vulkan-cts-1.0.0.0...vulkan-cts-1.0.0.1) for details.

### vulkan-cts-1.0.0.0
First Vulkan CTS release.