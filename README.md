> [!WARNING]
> **Work in progress — not a general-purpose firmware.**
>
> This fork is being repurposed for the Xiaomi 12 (`cupid`, SM8450) and is part
> of the unfinished UniXNU cupid port. It does not boot a usable system. Build
> failures and kernel panics are expected; please do not open issues for them.
> The upstream sheng text below is stale.

The cupid port this firmware serves targets **iOS 27.0.1 (24A446)**. The port
reached the userland handoff (SystemOS/Data mounts, launchd exec) before
development paused when the device was sold; see the
[handover](https://github.com/obaosp/UniXNU-cupid/blob/main/docs/HANDOVER.md)
for the final state and remaining work.

# uefi-sheng

UEFI platform integration for the Xiaomi Pad 6S Pro (sheng, SM8550), using
Project Silicium and Project Mu.

The platform supplies memory reservations, board peripherals, display
handoff, and the firmware volume. UniXNU supplies the boot application and
DarwinBoot loader. UniXNU-sm8550-common supplies shared XNU platform support.

- [Firmware integration](https://unixnu.com/porting/uefi-firmware)
- [sheng device support](https://unixnu.com/devices/sheng)
- [Build instructions](Building.md)
- [Platform details](Platforms/Xiaomi/shengPkg/PORTING.md)
- [Platform status](Status.md)

## Payload firmware

Build through `./unixnu build firmware --uefi ../uefi-sheng` from UniXNU.
The DSC and FDF include `UniXNURamDiskDxe`, DiskIoDxe and FAT support so the
boot-image payload appears as a filesystem. `UniXNURamDiskDxe` is a shared
module in UniXNU's `package/`, and uses the Mu-Silicium FDT handoff.
`ShengBootMemoryDxe` supplies the board's memory expansion policy.
See [required firmware integration](https://unixnu.com/porting/uefi-firmware#required-integration).

## Credits

[Microsoft](https://github.com/microsoft/) for their [Project Mu](https://microsoft.github.io/mu/) which Powers this Project. <br>
[WOA-Project](https://github.com/WOA-Project/) for their [mu_andromeda_platforms](https://github.com/WOA-Project/mu_andromeda_platforms/) which is used as Base for this Project. <br>
[Project Aloha](https://github.com/Project-Aloha/) for their [mu_aloha_platforms](https://github.com/Project-Aloha/mu_aloha_platforms/) which is used as Reference for some SoCs. <br>
[Open Surface RT](https://openrt.gitbook.io/open-surfacert/) for their Help on Tegra Related Stuff.

[sonic011gamer](https://github.com/sonic011gamer/) and [halal-beef](https://github.com/halal-beef/) for their Amazing Work on Exynos Related Stuff.

## License

All code except drivers in `GPLDrivers` & `GPLApplications` & `GPLLibrary` directories are licensed under BSD-2-Clause. <br />
GPL Drivers are licensed under `GPLv2` or later license.

## Device porting record

The firmware section of [sheng's porting record](https://unixnu.com/devices/sheng#firmware)
records handoff inputs, development findings, evidence and completion criteria.
Update `UniXNU-sheng/porting.toml` when firmware work changes those inputs or
results. Maintainers and agents use the [same workflow](https://unixnu.com/porting/records).

## Local build inputs

Save device paths and boot arguments in `unixnu.local.toml` in the UniXNU
checkout. See the [configuration reference](https://unixnu.com/reference/configuration#local-build-inputs).
Then use `./unixnu kernel`, `./unixnu firmware`, `./unixnu payload`, and
`./unixnu bootimg`. Argument changes require rebuilding the payload and boot
image. See [boot arguments](https://unixnu.com/xnu/boot-arguments#apply-arguments)
and [green-bar diagnosis](https://unixnu.com/guide/debugging#green-bar).
