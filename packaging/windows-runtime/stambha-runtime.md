# Stambha ARM64 macOS runtime preview

The `stambha-hosted` runtime runs on Windows x86-64 with WHPX. Stambha translates the ARM64 guest, and QEMU connects Stambha to Reims vGPU. The preview pack has its own QEMU and EDK2 firmware and can be imported in a Reims-Go client with the Stambha driver. Its runtime API is `0.1.0`.

Each release includes the runtime archive, the corresponding-source archive, and checksums. Users supply their own macOS boot media or virtual disk. Keep Apple system images, macOS installation material, signing tickets, and VM state outside the runtime package.

## Validated preview baseline

The first preview uses the A5000 `B-disk` configuration. This variant passed the Reims-Go client startup test, a Finder cold restart, and disk persistence checks. QEMU uses the display transport and NVMe changes in [the ARM-only patch series](patches/stambha-qemu/series.txt). The regular runtime workflow uses its own patch series.

| Component | Source revision |
| --- | --- |
| Reims vGPU | [`3731afd9b13416a24f74ec27a90b3913aef2dcc0`](https://github.com/steelbrain/reims-vgpu/commit/3731afd9b13416a24f74ec27a90b3913aef2dcc0) plus the hosted graphics sources archived with the preview |
| QEMU | [`4571bc5fecb039e8cfd6837e077810fbe074e11b`](https://github.com/steelbrain/qemu-reims-vgpu/commit/4571bc5fecb039e8cfd6837e077810fbe074e11b) plus the three patches below, archived as `fa0519c7b77668dd17b7ba710a3d3ecd802aa669` |
| `qemu-img` | The same QEMU base with the Win32 compatibility patch, reused from the tested base build |
| Metal2Vulkan | [`0b0ac58eb0f69ed3b37007fbdf3b135a46f90699`](https://github.com/steelbrain/metal2vulkan/commit/0b0ac58eb0f69ed3b37007fbdf3b135a46f90699) |
| Stela EFI | `d6d1ad81cf0c0940c8ee6713871fbc8ecca6d177`, based on Stambha v0.6.2 [`65340914732f3afd08de01a5c82560d27449df92`](https://github.com/garvitsurana271/stambha/commit/65340914732f3afd08de01a5c82560d27449df92) with the hosted Reims graphics and default GPU interrupt polling |
| `stambha-engine` | [`5e3d6f76266de89df321e6f16f7305e523c242c2`](https://github.com/yxc0915/stambha/commit/5e3d6f76266de89df321e6f16f7305e523c242c2) |

Apply the QEMU patches to a separate checkout of the baseline above, in the order listed. The Windows build targets `x86_64-softmmu` under MSYS2 CLANG64 and links Reims vGPU through its dist tree. The archived recipe and component sources record the complete inputs for each binary.

```powershell
$series = 'packaging/windows-runtime/patches/stambha-qemu'
foreach ($patch in Get-Content -LiteralPath "$series/series.txt") {
    $file = (Resolve-Path -LiteralPath "$series/$patch").Path
    git -C $qemuRepo apply --check $file
    if ($LASTEXITCODE) { throw "Could not apply $patch" }
    git -C $qemuRepo apply $file
    if ($LASTEXITCODE) { throw "Could not apply $patch" }
}
```

## Assemble a preview from verified build outputs

Prepare an input directory using build outputs from the same validated configuration. Separate the hosted display and NVMe QEMU patches from the regular Intel runtime. Preserve the boot engine, outer-QEMU executable, `qemu-img`, both EDK2 images, and the Stela EFI at the tested revisions. Record the components and build commands in `BUILD.md` with the archive.

```text
input/
  BUILD.md
  provenance.json
  patches/<applied-patch>.patch
  sources/<component-source>.tar.gz
  sources/<copyleft-msys2-source>.tar.zst
  payload/
    bin/stambha-engine.exe
    firmware/edk2-code.fd
    firmware/edk2-vars.fd
    firmware/stambha.efi
    qemu/bin/qemu-system-x86_64.exe
    qemu/bin/qemu-img.exe
    qemu/bin/reims-vgpu-compile.exe
    qemu/bin/<required DLLs>
    qemu/share/vgabios-stdvga.bin
    MSYS2-PACKAGES.txt
    NOTICE.md
    licenses/
      edk2-licenses.txt
      stambha/NOTICE
      stambha/LICENSE
      stambha/LICENSES/GPL-3.0-or-later.txt
      <other component and dependency license texts>
```

The provenance receipt uses `schema_version: 1`. Include the following fields.

- `components` lists `reims-vgpu`, `qemu`, `qemu-img`, `metal2vulkan`, `stela`, `stambha-engine`, `edk2-code`, and `edk2-vars`. Each object has `name`, `repo`, `commit`, and `source`. `commit` is the full Git object ID. Include `base_commit` for a patched revision when applicable. `source` is the filename of its archive in `sources/`.
- `sources` lists each archive with `file` and `sha256`. Set `msys2_source` to the archive of corresponding sources for the copyleft DLLs. Keep `MSYS2-PACKAGES.txt` in the payload so users can identify the package versions behind the DLLs.
- `patches` lists each applied patch in order with `name`, `target`, and `sha256`. Supply the matching patch files even when their changes appear in an exported source tree.
- `sha256` maps every payload-relative path to its lowercase SHA-256, including licenses and notices. The package verifier requires the entire payload to match.

The Stambha source package must include the source and license materials for both the hosted engine and EFI and the required `third_party/` submodules at their pins. Include Reims vGPU and Metal2Vulkan sources used to link QEMU, QEMU's required source dependencies, and the corresponding EDK2 source material.

```powershell
pwsh -File packaging/windows-runtime/scripts/pack-stambha-runtime.ps1 `
  -InputRoot $input -OutDir $releaseFolder -ReleaseId $revision
```

The output folder must be new. The packer reopens the emitted archives, verifies provenance and payload checksums, and runs the engine ARM64 self-test and QEMU graphics-device and WHPX feature checks with a restricted Windows `PATH`. A Windows host smoke test with user-supplied boot media verifies the import and boot path.
