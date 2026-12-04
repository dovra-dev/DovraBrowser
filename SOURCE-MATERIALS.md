# Source and relinking materials

Dovra 1.4.2 (engine 159) - Chromium 159.0.8154.59 - Windows x64. [manifest.md](manifest.md) identifies the application pair in this archive.

## Official base of this release

The upstream archive is `chromium-159.0.8154.59.tar.xz`, 4,802,197,144 bytes, SHA-256 `8692d5cb5e3642d52101b67f0db624794d1ce4f6bc7937d5928c65afb9d306e7`, revision `feb46ee808abee961e9321277b70b55697d3f8ad`.

Official origin: <https://commondatastorage.googleapis.com/chromium-browser-official/chromium-159.0.8154.59.tar.xz>. The upstream source alone is not the complete matching Dovra source/relink delivery: the Dovra patch set for this engine is maintained by the project, and the build additionally needs inputs that the official archive does not carry, among them Dawn’s Windows Go toolchain and the `third_party/microsoft_multimedia_redirection/src` tree. The project’s build runbook describes how each of them is obtained.

## Published material set

The material set below is published with this release. GitHub automatic repository archives are not substitutes for the upstream archive or for the finite supplements.

| Material | Bytes | SHA-256 |
| --- | ---: | --- |
| [chromium-159.0.8154.59.tar.xz.part01](https://github.com/dovra-dev/DovraBrowser/releases/download/v1.4.2/chromium-159.0.8154.59.tar.xz.part01) | 1500000000 | `fe7ffc97467f5e3551dc850df1222994712dab7027548edd62852fd7155c7591` |
| [chromium-159.0.8154.59.tar.xz.part02](https://github.com/dovra-dev/DovraBrowser/releases/download/v1.4.2/chromium-159.0.8154.59.tar.xz.part02) | 1500000000 | `ed0f64c34f870186e938f1e5b22f83378d0408c372cc0c12ba19f266add0c490` |
| [chromium-159.0.8154.59.tar.xz.part03](https://github.com/dovra-dev/DovraBrowser/releases/download/v1.4.2/chromium-159.0.8154.59.tar.xz.part03) | 1500000000 | `7f9e6483b5cc6f1e2d6fc75e04ae80d928a56fc92147639baeab13f06b63963f` |
| [chromium-159.0.8154.59.tar.xz.part04](https://github.com/dovra-dev/DovraBrowser/releases/download/v1.4.2/chromium-159.0.8154.59.tar.xz.part04) | 302197144 | `854e27599eea0c804826cf7c8ed9b1050820dae5bb13b3590c2dc74b40d0601d` |
| [Dovra-1.4.2-relink-part-01.zip](https://github.com/dovra-dev/DovraBrowser/releases/download/v1.4.2/Dovra-1.4.2-relink-part-01.zip) | 381813125 | `aaba2231753fc7a02de33282d07eb49403ce68e81a04b41e7ca191c56a2d651d` |
| [Dovra-1.4.2-relink-part-02.zip](https://github.com/dovra-dev/DovraBrowser/releases/download/v1.4.2/Dovra-1.4.2-relink-part-02.zip) | 422208875 | `ecbbbe82bdfcbbf179b8e5428f3d0844ee16cec4eb6d5f90c08db79cb0d36d1d` |
| [Dovra-1.4.2-relink-part-03.zip](https://github.com/dovra-dev/DovraBrowser/releases/download/v1.4.2/Dovra-1.4.2-relink-part-03.zip) | 185225411 | `101a4f12379487fdb076f183b191f398b5bdbbe86995b3aad1fc48012c2ace46` |
| [Dovra-1.4.2-relink-source-r8-update.zip](https://github.com/dovra-dev/DovraBrowser/releases/download/v1.4.2/Dovra-1.4.2-relink-source-r8-update.zip) | 3241920 | `6a5e13cee5af594c71275fc5aa20e2b91e7bf2da42b4fce1d457a494cbc92432` |
| [Dovra-1.4.2-component-source-build-licence.zip](https://github.com/dovra-dev/DovraBrowser/releases/download/v1.4.2/Dovra-1.4.2-component-source-build-licence.zip) | 458492 | `a2337eaf949733222ee3d8ddd2a641fb923bec3512dc9a31eac7c5b7afc97532` |
| [Dovra-1.4.2-generated-headers.zip](https://github.com/dovra-dev/DovraBrowser/releases/download/v1.4.2/Dovra-1.4.2-generated-headers.zip) | 4844827 | `d819e7e8d414e12a95b2d50f8c7aea1924192947515be635a594a62fcdabeb1b` |
| [Dovra-1.4.2-ffmpeg-build-provider-controls.zip](https://github.com/dovra-dev/DovraBrowser/releases/download/v1.4.2/Dovra-1.4.2-ffmpeg-build-provider-controls.zip) | 75797 | `a737534073dd7ce8c920eb8b0ffedb3b3d68314ed286db121c0a604a24d11b89` |
| [Dovra-1.4.2-ffmpeg-dependency-provider-index.zip](https://github.com/dovra-dev/DovraBrowser/releases/download/v1.4.2/Dovra-1.4.2-ffmpeg-dependency-provider-index.zip) | 72129 | `78e89e66764a4d510d8368fbb3abeed875dd570052a0a13ddd060a00e5ce0b50` |

## Reconstruction order

1. **Official source.** Concatenate the four numbered official-source parts in the order part01, part02, part03, part04. The result is `chromium-159.0.8154.59.tar.xz`, 4,802,197,144 bytes, SHA-256 `8692d5cb5e3642d52101b67f0db624794d1ce4f6bc7937d5928c65afb9d306e7`, which is the archive hash given above. The four parts were checked to re-concatenate to the archive byte for byte.
2. **Relink base.** Extract the three relink parts. They unpack to a root directory `Dovra-1.4.2-relink/` whose `src/` maps the Chromium source root together with the build output directory `out/Dovra13`: the compiled objects, the static libraries, the build response files, the recorded link commands, the LLVM runtime libraries, the CPython host, and the postimages of the modified LGPL files. The base holds 54,446 files.
3. **Merge the official source.** Copy the official archive into `src/`, keeping the tree’s own version of every file it already carries and letting the archive fill only the gaps. On the verification run the archive contributed 16,643 files and the tree kept its own 22 versions.
4. **External toolchain.** Place the LLVM toolchain package at `src/third_party/llvm-build/Release+Asserts/`. It is `Win/clang-llvmorg-24-init-17044-gc3223914-1.tar.xz`, 53,275,320 bytes, SHA-256 `357f648893f20ac66fac54d8d6b993c7077cffb06146083c646913d89e53636d`. All six files it contributes were checked against the recorded input map.
5. **Source revision record.** `Dovra-1.4.2-relink-source-r8-update.zip` carries the source manifest of the revision this browser was built from, the source manifest of the preceding revision of the project tree (the 159.0.8154.34 state of the project tree), the complete input map of the recorded link, the recorded link commands, the three control response files, and the recipe that runs the link. The relink base is already in the state of the shipped revision, so this package is a revision record rather than a patch to apply; the difference between the two revisions can be computed from the package alone.
6. **Component and header supplements.** `Dovra-1.4.2-component-source-build-licence.zip` carries, for every LGPL file the project modified, the upstream original, the modified file, the difference, the licence header and the licence text, plus the recorded compile command; it also carries the two files the project added itself that the LGPL translation units read. `Dovra-1.4.2-generated-headers.zip` carries the 2,743 headers that the LGPL translation units read, that the build generates, and that the official archive does not contain; every one of them was checked against the official archive member list.
7. **FFmpeg build controls.** `Dovra-1.4.2-ffmpeg-build-provider-controls.zip` carries the build commands of the two FFmpeg static libraries as argument vectors with the provider roots replaced by named placeholders, the provider identities and versions, and the build configuration - including the two archive response files that the build system deletes after the archive step, reconstructed from the member order of the archives the shipped build produced. `Dovra-1.4.2-ffmpeg-dependency-provider-index.zip` carries the dependency index of that build: every indexed file is hashed and the index has no unresolved entry.
8. **Relink.** Rebuild the two FFmpeg static libraries from the commands of step 7, then run the recorded link command for `chrome.dll`.

## External prerequisites

| Prerequisite | Version and where it comes from |
| --- | --- |
| Official source archive | `chromium-159.0.8154.59.tar.xz`, 4,802,197,144 bytes, SHA-256 `8692d5cb5e3642d52101b67f0db624794d1ce4f6bc7937d5928c65afb9d306e7`; public address given above |
| LLVM toolchain package | `Win/clang-llvmorg-24-init-17044-gc3223914-1.tar.xz`, 53,275,320 bytes, SHA-256 `357f648893f20ac66fac54d8d6b993c7077cffb06146083c646913d89e53636d`; <https://commondatastorage.googleapis.com/chromium-browser-clang/Win/clang-llvmorg-24-init-17044-gc3223914-1.tar.xz> |
| MSVC | 14.51.36231 |
| Windows SDK | 10.0.28000.0 |

MSVC and the Windows SDK are not redistributed with this material set; they remain subject to their own acquisition and licence terms. The recorded link command resolves all of its library references against these two providers and the LLVM package: four MSVC libraries, twenty Windows SDK libraries and six LLVM bin tools.

## What reconstruction was verified

On the build machine that produced this package, in a directory that did not exist before the exercise, the material set plus the external prerequisites above was enough to rebuild the two FFmpeg static libraries - 321 steps in total, every one of them executed, with every resulting object and library byte for byte identical to the shipped ones - and then to relink `chrome.dll`. The relinked `chrome.dll` was byte for byte identical to the `chrome.dll` in this archive. A copy of this package with that file substituted started, reported the same product identity and closed cleanly.

That exercise ran on one machine. It was not repeated on a second machine, so it is a bounded observation rather than a general guarantee for other systems. `chrome.exe` and `chrome_elf.dll` were not relinked in that exercise; the material set carries their recorded commands and response files, but those were not executed.

Do not overlay reconstruction materials onto an installed browser, an active source tree or a user profile. The original/modified relink variants and test libraries are not substitutes for the main browser pair in [manifest.md](manifest.md).

## Availability and licences

The asset links above identify the material set published with this release. The Toolkit is a separate optional companion and is not part of this application archive. The material sets published with 1.3.0, 1.3.1 and 1.4.1 match the 158.0.8127.18, 158.0.8127.37 and 159.0.8154.34 binaries of those releases; their asset names and checksums do not apply to this one.

Retain all applicable component notices and licence texts. The [Terms](https://dovra.dev/terms/) and [Privacy notice](https://dovra.dev/privacy/) were adopted on 17 October 2026. Scoped grants for interface declarations, tools or documentation do not relicense the entire browser or certify the complete delivery. Physical-input acceptance is not certified by these material records.

Publisher: DOVRA SOFTWARE LTD, company number 17493263. Contact: <dovra.dev@gmail.com>. Built on Chromium; not affiliated with or endorsed by Google.
