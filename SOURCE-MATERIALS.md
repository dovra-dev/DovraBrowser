# Source and relinking materials

Dovra 1.4.1 (engine 159) · Chromium 159.0.8154.34 · Windows x64. [manifest.md](manifest.md) identifies the application pair in this archive.

## Official base of this release

The upstream archive is `chromium-159.0.8154.34.tar.xz`, 4,806,701,640 bytes, SHA-256 `b64ab5494d5d92e17c2ed85cba08f2937d51077dbf6b33add313c79376817e4b`, revision `4deb883708d3d25100c5aac2148aafc95dae95ac`.

Official origin: <https://commondatastorage.googleapis.com/chromium-browser-official/chromium-159.0.8154.34.tar.xz>. The upstream source alone is not the complete matching Dovra source/relink delivery: the Dovra patch set for this engine is maintained by the project, and the build additionally needs inputs that the official archive does not carry, among them Dawn's Windows Go toolchain and the `third_party/microsoft_multimedia_redirection/src` tree. The project's build runbook describes how each of them is obtained.

## Published material set

The material set below is published with this release. GitHub automatic repository archives are not substitutes for the upstream archive or for the finite supplements.

| Material | Bytes | SHA-256 |
| --- | ---: | --- |
| [chromium-159.0.8154.34.tar.xz.part01](https://github.com/dovra-dev/DovraBrowser/releases/download/v1.4.1/chromium-159.0.8154.34.tar.xz.part01) | 1500000000 | `ecdd544da6fcde3ad9a68fd33644911afefbcd4930ed24ed86b03027b8654fb2` |
| [chromium-159.0.8154.34.tar.xz.part02](https://github.com/dovra-dev/DovraBrowser/releases/download/v1.4.1/chromium-159.0.8154.34.tar.xz.part02) | 1500000000 | `0b806694f3628e4d123c0292ea0213ce3cf1f6ae2bf822fb0089a26cff01f300` |
| [chromium-159.0.8154.34.tar.xz.part03](https://github.com/dovra-dev/DovraBrowser/releases/download/v1.4.1/chromium-159.0.8154.34.tar.xz.part03) | 1500000000 | `83c0e911861651b52a4615a243438b26213f73d7245752cc5ee8858b469af5db` |
| [chromium-159.0.8154.34.tar.xz.part04](https://github.com/dovra-dev/DovraBrowser/releases/download/v1.4.1/chromium-159.0.8154.34.tar.xz.part04) | 306701640 | `1f2975f13406011f688228fd00d4f83e0129b08dd80451d2cb57d053ca4a857d` |
| [Dovra-1.4.1-relink-part-01.zip](https://github.com/dovra-dev/DovraBrowser/releases/download/v1.4.1/Dovra-1.4.1-relink-part-01.zip) | 382114118 | `c30fdea6b92f294db9215cb3ba8e7c60238e7f97856d1740facd4bd87166fcc3` |
| [Dovra-1.4.1-relink-part-02.zip](https://github.com/dovra-dev/DovraBrowser/releases/download/v1.4.1/Dovra-1.4.1-relink-part-02.zip) | 541441131 | `6bd5572fff6928761b46db453cb8d46411dc447ca7a02ba7739db502b59d01a9` |
| [Dovra-1.4.1-relink-part-03.zip](https://github.com/dovra-dev/DovraBrowser/releases/download/v1.4.1/Dovra-1.4.1-relink-part-03.zip) | 65220479 | `ef6fb364652c9ee650d328b1fb3b82ee29f1b877176ccd94594a65c26feab6d4` |
| [Dovra-1.4.1-relink-source-r7-update.zip](https://github.com/dovra-dev/DovraBrowser/releases/download/v1.4.1/Dovra-1.4.1-relink-source-r7-update.zip) | 3241299 | `24f2680adcde8ceedd5e75e64abdc620e6f0dcd90a12be021d83f198b3b83fa0` |
| [Dovra-1.4.1-component-source-build-licence.zip](https://github.com/dovra-dev/DovraBrowser/releases/download/v1.4.1/Dovra-1.4.1-component-source-build-licence.zip) | 458520 | `352d60ca1cd95d3b7266156fa0675ee569ac458e883acb9d257647d3a894875e` |
| [Dovra-1.4.1-generated-headers.zip](https://github.com/dovra-dev/DovraBrowser/releases/download/v1.4.1/Dovra-1.4.1-generated-headers.zip) | 4844667 | `00180957a6686d4a703c2d1cc83e78b6371efaadc62b5fe283bfa707aa77bf47` |
| [Dovra-1.4.1-ffmpeg-build-provider-controls.zip](https://github.com/dovra-dev/DovraBrowser/releases/download/v1.4.1/Dovra-1.4.1-ffmpeg-build-provider-controls.zip) | 75802 | `a779eafd43cde341bec26566f3a7ffe53c2f233145bb15363597695aa50664aa` |
| [Dovra-1.4.1-ffmpeg-dependency-provider-index.zip](https://github.com/dovra-dev/DovraBrowser/releases/download/v1.4.1/Dovra-1.4.1-ffmpeg-dependency-provider-index.zip) | 72128 | `4ca85df5ac0104dbecd1b4b77b15802ad1bf5b273a321f92a55ea893ae7c9425` |

## Reconstruction order

1. **Official source.** Concatenate the four numbered official-source parts in the order part01, part02, part03, part04. The result is `chromium-159.0.8154.34.tar.xz`, 4,806,701,640 bytes, SHA-256 `b64ab5494d5d92e17c2ed85cba08f2937d51077dbf6b33add313c79376817e4b`, which is the archive hash given above. The four parts were checked to re-concatenate to the archive byte for byte.
2. **Relink base.** Extract the three relink parts. They unpack to a root directory `Dovra-1.4.1-relink/` whose `src/` maps the Chromium source root together with the build output directory `out/Dovra13`: the compiled objects, the static libraries, the build response files, the recorded link commands, the LLVM runtime libraries, the CPython host, and the postimages of the modified LGPL files. The base holds 54,440 files.
3. **Merge the official source.** Copy the official archive into `src/`, keeping the tree's own version of every file it already carries and letting the archive fill only the gaps. On the verification run the archive contributed 16,391 files and the tree kept its own 22 versions.
4. **External toolchain.** Place the LLVM toolchain package at `src/third_party/llvm-build/Release+Asserts/`. It is `Win/clang-llvmorg-24-init-17044-gc3223914-1.tar.xz`, 53,275,320 bytes, SHA-256 `357f648893f20ac66fac54d8d6b993c7077cffb06146083c646913d89e53636d`. All six files it contributes were checked against the recorded input map.
5. **Source revision record.** `Dovra-1.4.1-relink-source-r7-update.zip` carries the source manifest of the revision this browser was built from, the source manifest of the preceding revision of the project tree (the preceding 159.0.8154.13 state of the project tree), the complete input map of the recorded link, the recorded link commands, the three control response files, and the recipe that runs the link. The relink base is already in the state of the shipped revision, so this package is a revision record rather than a patch to apply; the difference between the two revisions can be computed from the package alone.
6. **Component and header supplements.** `Dovra-1.4.1-component-source-build-licence.zip` carries, for every LGPL file the project modified, the upstream original, the modified file, the difference, the licence header and the licence text, plus the recorded compile command; it also carries the two files the project added itself that the LGPL translation units read. `Dovra-1.4.1-generated-headers.zip` carries the 2,743 headers that the LGPL translation units read, that the build generates, and that the official archive does not contain; every one of them was checked against the official archive member list.
7. **FFmpeg build controls.** `Dovra-1.4.1-ffmpeg-build-provider-controls.zip` carries the build commands of the two FFmpeg static libraries as argument vectors with the provider roots replaced by named placeholders, the provider identities and versions, and the build configuration — including the two archive response files that the build system deletes after the archive step, reconstructed from the member order of the archives the shipped build produced. `Dovra-1.4.1-ffmpeg-dependency-provider-index.zip` carries the dependency index of that build: every indexed file is hashed and the index has no unresolved entry.
8. **Relink.** Rebuild the two FFmpeg static libraries from the commands of step 7, then run the recorded link command for `chrome.dll`.

## External prerequisites

| Prerequisite | Version and where it comes from |
| --- | --- |
| Official source archive | `chromium-159.0.8154.34.tar.xz`, 4,806,701,640 bytes, SHA-256 `b64ab5494d5d92e17c2ed85cba08f2937d51077dbf6b33add313c79376817e4b`; public address given above |
| LLVM toolchain package | `Win/clang-llvmorg-24-init-17044-gc3223914-1.tar.xz`, 53,275,320 bytes, SHA-256 `357f648893f20ac66fac54d8d6b993c7077cffb06146083c646913d89e53636d`; <https://commondatastorage.googleapis.com/chromium-browser-clang/Win/clang-llvmorg-24-init-17044-gc3223914-1.tar.xz> |
| MSVC | 14.51.36231 |
| Windows SDK | 10.0.28000.0 |

MSVC and the Windows SDK are not redistributed with this material set; they remain subject to their own acquisition and licence terms. The recorded link command resolves all of its library references against these two providers and the LLVM package: four MSVC libraries, twenty Windows SDK libraries and six LLVM bin tools.

## What reconstruction was verified

On the build machine that produced this package, in a directory that did not exist before the exercise, the material set plus the external prerequisites above was enough to rebuild the two FFmpeg static libraries — 289 C translation units, 30 assembly units and two archive steps, 321 steps in total, every one of them executed, with every resulting object and library byte for byte identical to the shipped ones — and then to relink `chrome.dll`. The relinked `chrome.dll` was byte for byte identical to the `chrome.dll` in this archive. A copy of this package with that file substituted started, reported the same product identity and closed cleanly.

That exercise ran on one machine. It was not repeated on a second machine, so it is a bounded observation rather than a general guarantee for other systems. `chrome.exe` and `chrome_elf.dll` were not relinked in that exercise; the material set carries their recorded commands and response files, but those were not executed.

Do not overlay reconstruction materials onto an installed browser, an active source tree or a user profile. The original/modified relink variants and test libraries are not substitutes for the main browser pair in [manifest.md](manifest.md).

## Availability and licences

The asset links above identify the material set published with this release. The Toolkit is a separate optional companion and is not part of this application archive. The material sets published with 1.3.0 and 1.3.1 match the 158.0.8127.18 and 158.0.8127.37 binaries of those releases; their asset names and checksums do not apply to this one.

Retain all applicable component notices and licence texts. The [Terms](https://dovra.dev/terms/) and [Privacy notice](https://dovra.dev/privacy/) were adopted on 17 October 2026. Scoped grants for interface declarations, tools or documentation do not relicense the entire browser or certify the complete delivery. Physical-input acceptance is not certified by these material records.

Publisher: DOVRA SOFTWARE LTD, company number 17493263. Contact: <dovra.dev@gmail.com>. Built on Chromium; not affiliated with or endorsed by Google.
