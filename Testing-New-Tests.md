This page describes steps that should be taken to verify any new tests before submitting them for review.

## API Usage Validation

Vulkan CTS tests must not violate API usage rules, as that would result in undefined (and untestable) behavior. Validation layers can be used to check for API usage errors.

Vulkan CTS framework provides command-line option for enabling validation layers. Layers must be installed on the system first, for example by downloading and installing [LunarG SDK](https://lunarg.com/vulkan-sdk/).

To start tests with validation enabled, use `--deqp-validation=enable` command line option. When validation is enabled, **default** instance and device (`vkt::Context::getDevice()` etc.) are created with validation layers enabled, and debug callback is registered to store any messages.

If any errors are found, they will be included at the end of the test case log, and test result will be set to `InternalError`.

## SPIR-V Validation

`vk-build-programs` provides a command line option `--validate-spv` (or just `-v`) that runs all SPIR-V binaries through SPIR-V validator. To validate SPIR-V binaries in a specific test group, run:

    ./vk-build-programs --validate-spv -n dEQP-VK.pipeline.cache.*

Validation results and summary will be written to standard console output.