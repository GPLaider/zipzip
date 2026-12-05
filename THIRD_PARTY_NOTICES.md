# Third-Party Notices

ZipZip bundles or relies on the following third-party software components. Each component remains governed by its respective license.

---

## 1. 7-Zip (`7z.exe` and `7z.dll`)

- **Upstream project:** [7-Zip](https://www.7-zip.org/) / [ip7z/7zip](https://github.com/ip7z/7zip)
- **Verified baseline version:** 24.09
- **Integration boundary:** ZipZip invokes `7z.exe` strictly out-of-process via `System.Diagnostics.Process` (`SevenZipProcessRunner`, `SevenZipShellExtractRunner`); ZipZip's .NET assemblies do not statically or dynamically link `7z.dll`.
- **License:** GNU Lesser General Public License v2.1 (LGPL-2.1) with portions under the BSD 3-Clause License, **plus the unRAR license restriction** applying to RAR decompression code included in `7z.dll`.
  - Under the unRAR license restriction, the unRAR code may not be used to reverse-engineer or re-create the RAR compression algorithm.
  - Full upstream license and history files (`License.txt`, `History.txt`) are copied into `ThirdParty\7-Zip\` in every packaged distribution produced by `tools/Build-ZipZip.ps1` and `tools/Build-ZipZipInstaller.ps1`.
- **Corresponding source code (LGPL-2.1 §4):** Unmodified upstream 7-Zip source archives are available from <https://www.7-zip.org/download.html> and <https://github.com/ip7z/7zip/releases>.

---

## 2. .NET & Windows App Runtime Dependencies

| Package | License | Usage |
| --- | --- | --- |
| `CommunityToolkit.Mvvm` | MIT License | MVVM helpers in `ZipZip.App` |
| `Microsoft.WindowsAppSDK` | Microsoft Software License Terms | Self-contained WinUI 3 desktop runtime |
| `Microsoft.Windows.SDK.BuildTools` / `Microsoft.Windows.SDK.BuildTools.MSIX` | Microsoft Software License Terms | Windows packaging and PRI build tools |
| `xUnit` / `Microsoft.NET.Test.Sdk` | Apache-2.0 / MIT | Development and CI test suites only (not redistributed) |
