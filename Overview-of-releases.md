# Table of Contents
* [How a tag name is formed](https://github.com/KhronosGroup/VK-GL-CTS/wiki/Overview-of-releases/_edit#how-a-tag-name-is-formed)
* [Vulkan CTS Releases](https://github.com/KhronosGroup/VK-GL-CTS/wiki/Overview-of-releases#vulkan-cts-releases)
* [Vulkan SC CTS Releases](https://github.com/KhronosGroup/VK-GL-CTS/wiki/Overview-of-releases#vulkan-sc-cts-releases)
* [OpenGL ES CTS Releases](https://github.com/KhronosGroup/VK-GL-CTS/wiki/Overview-of-releases#opengl-es-cts-releases)
* [OpenGL CTS Releases](https://github.com/KhronosGroup/VK-GL-CTS/wiki/Overview-of-releases#opengl-cts-releases)
* [How to interpret the release status](https://github.com/KhronosGroup/VK-GL-CTS/wiki/Overview-of-releases#How-to-interpret-the-release-status)

# How a tag name is formed

VK-GL-CTS releases are git tags of form `<CTS name>-<API major>.<API minor>.<CTS major>.<CTS minor>` where `<API major>` and `<API minor>` match target API version, and `<CTS major>.<CTS minor>` is the CTS version.

`<CTS name>` prefixes are as follows:
 * Vulkan CTS: `vulkan-cts`
 * Vulkan SC CTS: `vulkansc-cts`
 * OpenGL CTS: `opengl-cts`
 * OpenGL ES CTS: `opengl-es-cts`

For example, `vulkan-cts-1.2.6.1` is first bug-fix release (1) of seventh (6) major Vulkan CTS release for Vulkan API 1.2.

All available tags are listed [here](/KhronosGroup/VK-GL-CTS/releases).

To clone the repository and check out a specific release, run:

```
git clone https://github.com/KhronosGroup/VK-GL-CTS.git -b <release tag>
```

If you have existing clone of the repository you can check out specific release with:

```
git checkout <release tag>
```


# Vulkan CTS Releases

| Release family | Tags | Status | Notes |
|----------------|------|--------|-------|
| Vulkan CTS 1.4.7.x |[Vulkan CTS 1.4.7.2](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.4.7.2)<br>[Vulkan CTS 1.4.7.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.4.7.1)<br>[Vulkan CTS 1.4.7.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.4.7.0)| **Active** | First release on 08 Oct 2026 <br> To be discontinued on 08 Apr 2028|
| | | |  |
| Vulkan CTS 1.4.6.x |[Vulkan CTS 1.4.6.2](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.4.6.2)<br>[Vulkan CTS 1.4.6.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.4.6.1)<br>[Vulkan CTS 1.4.6.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.4.6.0)| **Allowed for conformance submissions** | First release on 28 May 2026 <br> To be discontinued on 28 Nov 2027|
| | | |  |
| Vulkan CTS 1.4.5.x |[Vulkan CTS 1.4.5.5](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.4.5.5)<br>[Vulkan CTS 1.4.5.4](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.4.5.4)<br>[Vulkan CTS 1.4.5.3](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.4.5.3)<br>[Vulkan CTS 1.4.5.2](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.4.5.2)<br>[Vulkan CTS 1.4.5.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.4.5.1)<br>[Vulkan CTS 1.4.5.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.4.5.0)| **Allowed for conformance submissions** | First release on 12 Dec 2025 <br> To be discontinued on [12 Jun 2027](https://github.com/KhronosGroup/VK-GL-CTS/blob/main/external/vulkancts/doc/vulkan-cts-withdrawal-2026-12.txt)|
| | | |  |
| Vulkan CTS 1.4.4.x |[Vulkan CTS 1.4.4.2](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.4.4.2)<br>[Vulkan CTS 1.4.4.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.4.4.1)<br>[Vulkan CTS 1.4.4.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.4.4.0)| **Allowed for conformance submissions** | First release on 08 Oct 2025 <br> To be discontinued on [08 Apr 2027](https://github.com/KhronosGroup/VK-GL-CTS/blob/main/external/vulkancts/doc/vulkan-cts-withdrawal-2026-10.txt)|
| | | |  |
| Vulkan CTS 1.4.3.x |[Vulkan CTS 1.4.3.3](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.4.3.3)<br>[Vulkan CTS 1.4.3.2](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.4.3.2)<br>[Vulkan CTS 1.4.3.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.4.3.1)<br>[Vulkan CTS 1.4.3.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.4.3.0)| **Discontinued** | First release on 30 May 2025 <br> Discontinued on [12 Dec 2026](https://github.com/KhronosGroup/VK-GL-CTS/blob/main/external/vulkancts/doc/vulkan-cts-withdrawal-2026-06.txt)|
| | | |  |
| Vulkan CTS 1.4.2.x |[Vulkan CTS 1.4.2.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.4.2.1)<br>[Vulkan CTS 1.4.2.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.4.2.0)| **Discontinued** | First release on 28 Mar 2025 <br> Discontinued on [28 Sep 2026](https://github.com/KhronosGroup/VK-GL-CTS/blob/main/external/vulkancts/doc/vulkan-cts-withdrawal-2026-03.txt)|
| | | |  |
| Vulkan CTS 1.4.1.x |[Vulkan CTS 1.4.1.3](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.4.1.3)<br>[Vulkan CTS 1.4.1.2](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.4.1.2)<br>[Vulkan CTS 1.4.1.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.4.1.1)<br>[Vulkan CTS 1.4.1.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.4.1.0)| **Discontinued** | First release on 03 Dec 2024 <br> Discontinued on [12 June 2026](https://github.com/KhronosGroup/VK-GL-CTS/blob/main/external/vulkancts/doc/vulkan-cts-withdrawal-2025-12.txt)|
| | | |  |
| Vulkan CTS 1.4.0.x |[Vulkan CTS 1.4.0.2](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.4.0.2)<br>[Vulkan CTS 1.4.0.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.4.0.1)<br>[Vulkan CTS 1.4.0.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.4.0.0)| **Discontinued** | First release on 15 Oct 2024 <br> Discontinued on [15 April 2026](https://github.com/KhronosGroup/VK-GL-CTS/blob/main/external/vulkancts/doc/vulkan-cts-withdrawal-2025-10.txt)|
| | | |  |
| Vulkan CTS 1.3.10.x |[Vulkan CTS 1.3.10.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.3.10.0)| **Discontinued** | First release on 17 Oct 2024 <br> Discontinued on [22 April 2026](https://github.com/KhronosGroup/VK-GL-CTS/blob/main/external/vulkancts/doc/vulkan-cts-withdrawal-2025-10b.txt)|
| | | |  |
| Vulkan CTS 1.3.9.x |[Vulkan CTS 1.3.9.2](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.3.9.2)<br>[Vulkan CTS 1.3.9.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.3.9.1)<br>[Vulkan CTS 1.3.9.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.3.9.0)| **Discontinued** | First release on 21 Jun 2024 <br> Discontinued on [25 Feb 2026](https://github.com/KhronosGroup/VK-GL-CTS/blob/main/external/vulkancts/doc/vulkan-cts-withdrawal-2025-08.txt)|
| | | |  |
| Vulkan CTS 1.3.8.x |[Vulkan CTS 1.3.8.4](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.3.8.4)<br>[Vulkan CTS 1.3.8.4](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.3.8.3)<br>[Vulkan CTS 1.3.8.2](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.3.8.2)<br>[Vulkan CTS 1.3.8.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.3.8.1)<br>[Vulkan CTS 1.3.8.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.3.8.0)| **Discontinued** | First release on 02 Feb 2024 <br> Discontinued on [02 Oct 2025](https://github.com/KhronosGroup/VK-GL-CTS/blob/main/external/vulkancts/doc/vulkan-cts-withdrawal-2025-03.txt)|
| | | |  |
| Vulkan CTS 1.3.7.x |[Vulkan CTS 1.3.7.3](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.3.7.3)<br>[Vulkan CTS 1.3.7.2](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.3.7.2)<br>[Vulkan CTS 1.3.7.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.3.7.1)<br>[Vulkan CTS 1.3.7.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.3.7.0)| **Discontinued** | First release on 28 Sep 2023 <br>Discontinued on [28 Mar 2025](https://github.com/KhronosGroup/VK-GL-CTS/blob/main/external/vulkancts/doc/vulkan-cts-withdrawal-2024-10.txt)|
| | | |  |
| Vulkan CTS 1.3.6.x |[Vulkan CTS 1.3.6.3](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.3.6.3)<br>[Vulkan CTS 1.3.6.2](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.3.6.2)<br>[Vulkan CTS 1.3.6.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.3.6.1)<br>[Vulkan CTS 1.3.6.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.3.6.0)| **Discontinued** | First release on 19 May 2023 <br>Discontinued on [19 Nov 2024](https://github.com/KhronosGroup/VK-GL-CTS/blob/main/external/vulkancts/doc/vulkan-cts-withdrawal-2024-06.txt)|
| | | |  |
| Vulkan CTS 1.3.5.x |[Vulkan CTS 1.3.5.2](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.3.5.2)<br>[Vulkan CTS 1.3.5.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.3.5.1)<br> [Vulkan CTS 1.3.5.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.3.5.0)| **Discontinued** | First release on 2 Feb 2023 <br>Discontinued on [25 Aug 2024](https://github.com/KhronosGroup/VK-GL-CTS/blob/main/external/vulkancts/doc/vulkan-cts-withdrawal-2024-02.txt)|
| | | |  |
| Vulkan CTS 1.3.4.x |[Vulkan CTS 1.3.4.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.3.4.1)<br> [Vulkan CTS 1.3.4.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.3.4.0)| **Discontinued** | First release on 14 Oct 2022 <br>Discontinued on [14 April 2024](https://github.com/KhronosGroup/VK-GL-CTS/blob/main/external/vulkancts/doc/vulkan-cts-withdrawal-2023-10.txt)|
| | | |  |
| Vulkan CTS 1.3.3.x |[Vulkan CTS 1.3.3.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.3.3.1)<br> [Vulkan CTS 1.3.3.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.3.3.0)| **Discontinued** | First release on 17 June 2022 <br> Discontinued on [22 Dec 2023](https://github.com/KhronosGroup/VK-GL-CTS/blob/main/external/vulkancts/doc/vulkan-cts-withdrawal-2023-06.txt)|
| | | |  |
| Vulkan CTS 1.3.2.x |[Vulkan CTS 1.3.2.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.3.2.0)| **Discontinued** | First release on 16 May 2022 <br> Discontinued on [16 Nov 2023](https://github.com/KhronosGroup/VK-GL-CTS/blob/main/external/vulkancts/doc/vulkan-cts-withdrawal-2023-05.txt)|
| | | |  |
| Vulkan CTS 1.3.1.x |[Vulkan CTS 1.3.1.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.3.1.1)<br> [Vulkan CTS 1.3.1.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.3.1.0)| **Discontinued** | First release on 4 Feb 2022 <br> Discontinued on [04 Aug 2023](https://github.com/KhronosGroup/VK-GL-CTS/blob/main/external/vulkancts/doc/vulkan-cts-withdrawal-2023-02.txt)|
| | | |  |
| Vulkan CTS 1.3.0.x |[Vulkan CTS 1.3.0.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.3.0.0)| **Discontinued** | First release on 11 Nov 2021 <br> Discontinued on [11 May 2023](https://github.com/KhronosGroup/VK-GL-CTS/blob/main/external/vulkancts/doc/vulkan-cts-withdrawal-2022-11.txt)|
| | | |  |
| Vulkan CTS 1.2.8.x |[Vulkan CTS 1.2.8.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.2.8.0)| **Discontinued** | First release on 11 Nov 2021 <br> Discontinued on [11 May 2023](https://github.com/KhronosGroup/VK-GL-CTS/blob/main/external/vulkancts/doc/vulkan-cts-withdrawal-2022-11.txt)|
| | | |  |
| Vulkan CTS 1.2.7.x |[Vulkan CTS 1.2.7.2](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.2.7.2)<br> [Vulkan CTS 1.2.7.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.2.7.1)<br> [Vulkan CTS 1.2.7.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.2.7.0)| **Discontinued** | First release on 22 July 2021 <br> Discontinued on [23 January 2023](https://github.com/KhronosGroup/VK-GL-CTS/blob/main/external/vulkancts/doc/vulkan-cts-withdrawal-2022-07.txt)|
| | | |  |
| Vulkan CTS 1.2.6.x | [Vulkan CTS 1.2.6.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.2.6.0)<br>[Vulkan CTS 1.2.6.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.2.6.1)<br>[Vulkan CTS 1.2.6.2](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.2.6.2) | **Discontinued** | First release on 6 April 2021 <br> Discontinued on [7 October 2022](https://github.com/KhronosGroup/VK-GL-CTS/blob/master/external/vulkancts/doc/vulkan-cts-withdrawal-2022-04.txt) |
| | | |  |
| Vulkan CTS 1.2.5.x | [Vulkan CTS 1.2.5.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.2.5.0)<br>[Vulkan CTS 1.2.5.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.2.5.1)<br>[Vulkan CTS 1.2.5.2](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.2.5.2) | **Discontinued** | First release on 11 December 2020 <br> Discontinued on [5 July 2022](https://github.com/KhronosGroup/VK-GL-CTS/blob/master/external/vulkancts/doc/vulkan-cts-withdrawal-2022-01.txt) |
| | | |  |
| Vulkan CTS 1.2.4.x | [Vulkan CTS 1.2.4.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.2.4.0)<br>[Vulkan CTS 1.2.4.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.2.4.1)| **Discontinued** | First release on 7 September 2020 <br> Discontinued on [27 March 2022](https://github.com/KhronosGroup/VK-GL-CTS/blob/master/external/vulkancts/doc/vulkan-cts-withdrawal-2021-09.txt) |
| | | |  |
| Vulkan CTS 1.2.3.x | [Vulkan CTS 1.2.3.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.2.3.0)<br>[Vulkan CTS 1.2.3.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.2.3.1)<br>[Vulkan CTS 1.2.3.2](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.2.3.2) <br>[Vulkan CTS 1.2.3.3](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.2.3.3)| **Discontinued** | First release on 18 June 2020 <br> Discontinued on [5 January 2022](https://github.com/KhronosGroup/VK-GL-CTS/blob/master/external/vulkancts/doc/vulkan-cts-withdrawal-2021-07.txt) |
| | | |  |
| Vulkan CTS 1.2.2.x | [Vulkan CTS 1.2.2.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.2.2.0)<br>[Vulkan CTS 1.2.2.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.2.2.1)<br>[Vulkan CTS 1.2.2.2](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.2.2.2) | **Discontinued** | First release on 26 March 2020 <br> Discontinued on [22  August 2021](https://github.com/KhronosGroup/VK-GL-CTS/blob/master/external/vulkancts/doc/vulkan-cts-withdrawal-2021-03.txt) |
| | | |  |
| Vulkan CTS 1.2.1.x | [Vulkan CTS 1.2.1.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.2.1.0)<br>[Vulkan CTS 1.2.1.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.2.1.1)<br>[Vulkan CTS 1.2.1.2](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.2.1.2) | **Discontinued** | First release on 17 January 2020 <br> Discontinued on [16 July 2021](https://github.com/KhronosGroup/VK-GL-CTS/blob/master/external/vulkancts/doc/vulkan-cts-withdrawal-2021-01.txt)|
| | | | |
| Vulkan CTS 1.2.0.x| vulkan-cts-1.2.0.0<br>vulkan-cts-1.2.0.1<br>vulkan-cts-1.2.0.2 |  **Discontinued** | Internal releases for Khronos members <br> First release on 3 October 2019 <br> Discontinued on [1 April 2021](https://github.com/KhronosGroup/VK-GL-CTS/blob/master/external/vulkancts/doc/vulkan-cts-withdrawal-2020-10.txt)|
| | | | |
| Vulkan CTS 1.1.6.x | [Vulkan CTS 1.1.6.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.1.6.0)<br>[Vulkan CTS 1.1.6.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.1.6.1)<br>[Vulkan CTS 1.1.6.2](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.1.6.2)<br>[Vulkan CTS 1.1.6.3](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.1.6.3) | **Discontinued** | First release on 24 October 2019 <br> Discontinued on [22 April 2021](https://github.com/KhronosGroup/VK-GL-CTS/blob/master/external/vulkancts/doc/vulkan-cts-withdrawal-2020-10-2.txt)|
| | | | |
| Vulkan CTS 1.1.5.x | [Vulkan CTS 1.1.5.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.1.5.0) <br>[Vulkan CTS 1.1.5.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.1.5.1)<br>[Vulkan CTS 1.1.5.2](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.1.5.2) |  **Discontinued** | First release on 23 July 2019 <br> Discontinued on [19 January 2021](https://github.com/KhronosGroup/VK-GL-CTS/blob/master/external/vulkancts/doc/vulkan-cts-withdrawal-2020-07.txt)|
| | | | |
| Vulkan CTS 1.1.4.x | <br>[Vulkan CTS 1.1.4.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.1.4.0)<br>[Vulkan CTS 1.1.4.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.1.4.1)<br>[Vulkan CTS 1.1.4.2](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.1.4.2) <br>[Vulkan CTS 1.1.4.3](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.1.4.3)|  **Discontinued** | First release on 17 April 2019 <br> Discontinued on [14 October 2020](https://github.com/KhronosGroup/VK-GL-CTS/blob/master/external/vulkancts/doc/vulkan-cts-withdrawal-2020-03.txt)|
| | | | |
| Vulkan CTS 1.1.3.x | [Vulkan CTS 1.1.3.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.1.3.0)<br>[Vulkan CTS 1.1.3.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.1.3.1)<br>[Vulkan CTS 1.1.3.2](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.1.3.2)<br>[Vulkan CTS 1.1.3.3](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.1.3.3) |  **Discontinued** | First release on 31 January 2019 <br> Discontinued on [29 July 2020](https://github.com/KhronosGroup/VK-GL-CTS/blob/master/external/vulkancts/doc/vulkan-cts-withdrawal-2020-01.txt)|
| | | | |
| Vulkan CTS 1.1.2.x | [Vulkan CTS 1.1.2.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.1.2.0) <br>[Vulkan CTS 1.1.2.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.1.2.1)<br>[Vulkan CTS 1.1.2.2](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.1.2.2)<br>[Vulkan CTS 1.1.2.3](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.1.2.3) |  **Discontinued** | First release on 10 September 2018 <br> Discontinued on [8 March 2020](https://github.com/KhronosGroup/VK-GL-CTS/blob/master/external/vulkancts/doc/vulkan-cts-withdrawal-2019-09.txt)|
| | | | |
| Vulkan CTS 1.1.1.x | [Vulkan CTS 1.1.1.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.1.1.0)<br>[Vulkan CTS 1.1.1.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.1.1.1)<br>[Vulkan CTS 1.1.1.2](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.1.1.2) <br> [Vulkan CTS 1.1.1.3](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.1.1.3)|  **Discontinued** | First release on 9 April 2018 <br> Discontinued on [10 October 2019](https://github.com/KhronosGroup/VK-GL-CTS/blob/master/external/vulkancts/doc/vulkan-cts-withdrawal-2019-04.txt)|
| | | | |
| Vulkan CTS 1.1.0.x |vulkan-cts-1.1.0.0 <br> vulkan-cts-1.1.0.1<br>vulkan-cts-1.1.0.2<br>[Vulkan CTS 1.1.0.3](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.1.0.3) | **Discontinued** | Vulkan CTS 1.1.0.0, Vulkan CTS 1.1.0.1, and Vulkan CTS 1.1.0.2 are internal releases for Khronos members <br> First release on 10 March 2018 <br> Discontinued on [5 September 2019](https://github.com/KhronosGroup/VK-GL-CTS/blob/master/external/vulkancts/doc/vulkan-cts-withdrawal-2019-03.txt)|
| | | | |
|Vulkan CTS 1.0.2.x | [Vulkan CTS 1.0.2.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.0.2.0) <br>[Vulkan CTS 1.0.2.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.0.2.1) <br>[Vulkan CTS 1.0.2.2](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.0.2.2) <br>[Vulkan CTS 1.0.2.3](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.0.2.3)<br>[Vulkan CTS 1.0.2.4](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.0.2.4)<br>[Vulkan CTS 1.0.2.5](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.0.2.5) <br>[Vulkan CTS 1.0.2.6](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.0.2.6) | **Discontinued** | First release on 24 June 2017 <br> Discontinued on [13 March 2019](https://github.com/KhronosGroup/VK-GL-CTS/blob/master/external/vulkancts/doc/vulkan-cts-withdrawal-2018-09.txt)| 
| | | | |
| Vulkan CTS 1.0.1.x | [Vulkan CTS 1.0.1.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.0.1.0) <br>[Vulkan CTS 1.0.1.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.0.1.1) <br>[Vulkan CTS 1.0.1.2](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.0.1.2)| **Discontinued** | First release on 2 September 2016 <br> Discontinued on [15 May 2018](https://github.com/KhronosGroup/VK-GL-CTS/blob/master/external/vulkancts/doc/vulkan-cts-withdrawal-2017-11.txt)| 
| | | | |
| Vulkan CTS 1.0.0.x | [Vulkan CTS 1.0.0.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.0.0.0)<br> [Vulkan CTS 1.0.0.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.0.0.1)<br>[Vulkan CTS 1.0.0.2](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.0.0.2)<br>[Vulkan CTS 1.0.0.3](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.0.0.3)<br>[Vulkan CTS 1.0.0.4](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkan-cts-1.0.0.4) | **Discontinued** | First release on 19 May 2016 <br> Discontinued on [15 May 2018](https://github.com/KhronosGroup/VK-GL-CTS/blob/master/external/vulkancts/doc/vulkan-cts-withdrawal-2017-11.txt)| 

# Vulkan SC CTS Releases

| Release family | Tags | Status | Notes |
|----------------|------|--------|-------|
| Vulkan SC CTS 1.0.4.x |[Vulkan SC CTS 1.0.4.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkansc-cts-1.0.4.0)| **Active** | First release on 03 Nov 2026 <br> To be discontinued on 03 Nov 2028|
| | | |  |
| Vulkan SC CTS 1.0.2.x |[Vulkan SC CTS 1.0.2.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkansc-cts-1.0.2.1)<br>[Vulkan SC CTS 1.0.2.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkansc-cts-1.0.2.0)| **Allowed for conformance submissions** | First release on 27 Jan 2024 <br> To be discontinued on [03 Nov 2027](https://github.com/KhronosGroup/VK-GL-CTS/blob/main/external/vulkancts/doc/vulkan-cts-withdrawal-2026-11.txt)|
| | | |  |
| Vulkan SC CTS 1.0.1.x |[Vulkan SC CTS 1.0.1.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkansc-cts-1.0.1.1)<br> [Vulkan SC CTS 1.0.1.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkansc-cts-1.0.1.0)| **Discontinued** | First release on 24 Aug 2022 <br>Discontinued on [28 Jan 2025](https://github.com/KhronosGroup/VK-GL-CTS/blob/main/external/vulkancts/doc/vulkan-cts-withdrawal-2024-01.txt)|
| | | |  |
| Vulkan SC CTS 1.0.0.x |[Vulkan SC CTS 1.0.0.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/vulkansc-cts-1.0.0.0)| **Discontinued** | First release on 11 Feb 2022 <br> Discontinued on [05 Mar 2024](https://github.com/KhronosGroup/VK-GL-CTS/blob/main/external/vulkancts/doc/vulkan-cts-withdrawal-2023-03.txt)|


# OpenGL ES CTS Releases

| Release family | Tags | Status | Notes |
|----------------|------|--------|-------|
| OpenGL ES CTS 3.2.14.x |[OpenGL ES CTS 3.2.14.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/opengl-es-cts-3.2.14.1)<br>[OpenGL ES CTS 3.2.14.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/opengl-es-cts-3.2.14.0)| **Active** | First release on 06 March 2026 |
| | | |  |
| OpenGL ES CTS 3.2.13.x |[OpenGL ES CTS 3.2.13.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/opengl-es-cts-3.2.13.0)| **Allowed for conformance submission** | First release on 24 October 2025 |
| | | |  |
| OpenGL ES CTS 3.2.12.x |[OpenGL ES CTS 3.2.12.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/opengl-es-cts-3.2.12.0)| **Allowed for conformance submission** | First release on 20 March 2025 |
| | | |  |
| OpenGL ES CTS 3.2.11.x |[OpenGL ES CTS 3.2.11.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/opengl-es-cts-3.2.11.0)| **Allowed for conformance submission** | First release on 15 August 2024 |
| | | |  |
| OpenGL ES CTS 3.2.10.x |[OpenGL ES CTS 3.2.10.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/opengl-es-cts-3.2.10.1)<br>[OpenGL ES CTS 3.2.10.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/opengl-es-cts-3.2.10.0)| **Allowed for conformance submission** | First release on 26 February 2024 |
| | | |  |
| OpenGL ES CTS 3.2.9.x |[OpenGL ES CTS 3.2.9.3](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/opengl-es-cts-3.2.9.3)<br>[OpenGL ES CTS 3.2.9.2](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/opengl-es-cts-3.2.9.2)<br>[OpenGL ES CTS 3.2.9.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/opengl-es-cts-3.2.9.1)<br> [OpenGL ES CTS 3.2.9.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/opengl-es-cts-3.2.9.0)| **Allowed for conformance submission** | First release on 2 February 2023 |
| | | |  |
| OpenGL ES CTS 3.2.8.x | [OpenGL ES CTS 3.2.8.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/opengl-es-cts-3.2.8.0)| **Allowed for conformance submission** | First release on 4 February 2022 |
| | | |  |
| OpenGL ES CTS 3.2.7.x | [OpenGL ES CTS 3.2.7.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/opengl-es-cts-3.2.7.0)| **Allowed for conformance submission** | First release on 4 February 2021 |
| | | |  |
| OpenGL ES CTS 3.2.6.x | [OpenGL ES CTS 3.2.6.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/opengl-es-cts-3.2.6.0)<br>[OpenGL ES CTS 3.2.6.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/opengl-es-cts-3.2.6.1)<br>[OpenGL ES CTS 3.2.6.2](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/opengl-es-cts-3.2.6.2)| **Allowed for conformance submission** | First release on 18 October 2019 |
| | | |  |
| OpenGL ES CTS 3.2.5.x | [OpenGL ES CTS 3.2.5.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/opengl-es-cts-3.2.5.0)<br>[OpenGL ES CTS 3.2.5.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/opengl-es-cts-3.2.5.1)| **Allowed for conformance submission** | First release on 1 June 2018 |
| | | |  |
| OpenGL ES CTS 3.2.4.x | [OpenGL ES CTS 3.2.4.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/opengl-es-cts-3.2.4.0)| **Allowed for conformance submission** | First release on 22 September 2017 |
| | | |  |
| OpenGL ES CTS 3.2.3.x | [OpenGL ES CTS 3.2.3.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/opengl-es-cts-3.2.3.0)<br>[OpenGL ES CTS 3.2.3.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/opengl-es-cts-3.2.3.1)<br>[OpenGL ES CTS 3.2.3.2](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/opengl-es-cts-3.2.3.2)| **Allowed for conformance submission** | First release on 24 April 2017 |
| | | |  |
| OpenGL ES CTS 3.2.2.x | [OpenGL ES CTS 3.2.2.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/opengl-es-cts-3.2.2.0)| **Allowed for conformance submission** | First release on 24 January 2017 |
# OpenGL CTS Releases

| Release family | Tags | Status | Notes |
|----------------|------|--------|-------|
| OpenGL CTS 4.6.8.x |[OpenGL CTS 4.6.8.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/opengl-cts-4.6.8.1)<br>[OpenGL CTS 4.6.8.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/opengl-cts-4.6.8.0)| **Active** | First release on 06 March 2026 |
| | | |  |
| OpenGL CTS 4.6.7.x |[OpenGL CTS 4.6.7.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/opengl-cts-4.6.7.0)| **Allowed for conformance submission** | First release on 24 October 2025 |
| | | |  |
| OpenGL CTS 4.6.6.x |[OpenGL CTS 4.6.6.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/opengl-cts-4.6.6.0)| **Allowed for conformance submission** | First release on 20 March 2025 |
| | | |  |
| OpenGL CTS 4.6.5.x |[OpenGL CTS 4.6.5.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/opengl-cts-4.6.5.0)| **Allowed for conformance submission** | First release on 15 August 2024 |
| | | |  |
| OpenGL CTS 4.6.4.x |[OpenGL CTS 4.6.4.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/opengl-cts-4.6.4.1)<br>[OpenGL CTS 4.6.4.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/opengl-cts-4.6.4.0)| **Allowed for conformance submission** | First release on 26 February 2024 |
| | | |  |
| OpenGL CTS 4.6.3.x | [OpenGL CTS 4.6.3.3](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/opengl-cts-4.6.3.3)<br>[OpenGL CTS 4.6.3.2](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/opengl-cts-4.6.3.2)<br> [OpenGL CTS 4.6.3.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/opengl-cts-4.6.3.1)<br> [OpenGL CTS 4.6.3.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/opengl-cts-4.6.3.0)| **Allowed for conformance submission** | First release on 2 February 2023 |
| | | |  |
| OpenGL CTS 4.6.2.x | [OpenGL CTS 4.6.2.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/opengl-cts-4.6.2.0)<br>[OpenGL CTS 4.6.2.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/opengl-cts-4.6.2.1)| **Allowed for conformance submission** | First release on 4 February 2022 |
| | | |  |
| OpenGL CTS 4.6.1.x | [OpenGL CTS 4.6.1.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/opengl-cts-4.6.1.0)| **Allowed for conformance submission** | First release on 1 July 2021 |
| | | |  |
| OpenGL CTS 4.6.0.x | [OpenGL CTS 4.6.0.0](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/opengl-cts-4.6.0.0)<br>[OpenGL CTS 4.6.0.1](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/opengl-cts-4.6.0.1)<br>[OpenGL CTS 4.6.0.2](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/opengl-cts-4.6.0.2)<br>[OpenGL CTS 4.6.0.3](https://github.com/KhronosGroup/VK-GL-CTS/releases/tag/opengl-cts-4.6.0.3)<br>| **Allowed for conformance submission** | First release on 21 December 2017 |

# How to interpret the release status
## Active
The release branch is under active development. Fixes and additional tests may be added. New release tags will be created from the branch.
## Allowed for conformance submission
These releases can be used for conformance submissions. The Khronos Group may update the release branch with additional fixes. The Khronos Group does not plan to create new release tags from the branch unless absolutely necessary.
## Discontinued
These releases are discontinued and are not valid for conformance submissions. The Khronos Group doesn't intend to develop or provide bug fixes to these releases.

