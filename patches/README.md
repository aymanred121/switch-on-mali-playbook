# Patches

Both were checked to apply cleanly to the exact upstream commits below. Newer upstream versions will need merging by hand. These are working patches from an experiment, not reviewed upstream contributions.

| Patch | Base | Size |
|---|---|---|
| `peanuts-native-mali.patch` | [peanuts-native](https://github.com/igawa6/peanuts-native) `2ee0b865b` | 231 files |
| `dxvk-2.6.2-mali-android.patch` | [DXVK](https://github.com/doitsujin/dxvk) tag `v2.6.2` | 148 files |

```bash
git clone https://github.com/igawa6/peanuts-native && cd peanuts-native
git checkout 2ee0b865b
git apply <playbook>/patches/peanuts-native-mali.patch
```

```bash
git clone --recursive -b v2.6.2 https://github.com/doitsujin/dxvk && cd dxvk
git apply <playbook>/patches/dxvk-2.6.2-mali-android.patch
```

## Notes

- **Peanuts:** contains the engine, packer, app and documentation changes with their tests. Profiles and build kits for games are left out. Almost every change has a `DM_*` switch documented in `peanuts-docs/reference/env_switches.tsv`, and the defaults for Arm are listed in `engine/gfx/vk_android/vka_auto.h`. Turn one switch off at a time to find which change matters to you.
- **DXVK:** native arm64 Android build, fallbacks for missing Mali features, BC to ASTC, pipelines that compile in the background, shaders created from given SPIR-V, loss recovery, and display timing. Start with `include/native/dxvk_host.h` for the functions an app can call, and `dxvk.conf` for the options.
