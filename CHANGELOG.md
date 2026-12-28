## [1.2.0](github.com/xtc1337/StashInteractiveTools/compare/v1.1.0...v1.2.0) (2026-12-28)

* reorganized interactive hooks ([ea66bc3](github.com/xtc1337/StashInteractiveTools/commit/ea66bc3911052da243ac00dc96f1a112512fbb59))

### Features

* added ability to toggle haptic interface on/off ([6d82f94](github.com/xtc1337/StashInteractiveTools/commit/6d82f94fad38689ed0c2e099aaa0810c3807b759))
* added plugin setting to enable backing up scripts on delete in ui ([eab5870](github.com/xtc1337/StashInteractiveTools/commit/eab587055d7ec8d1ee828164b9b4fff10fb4d36b))
* adding buttplug device builder ([efca5be](github.com/xtc1337/StashInteractiveTools/commit/efca5beb6e716e620ca83fc1f2f95a95062e76b1))
* adding db support for future features ([c434c2b](github.com/xtc1337/StashInteractiveTools/commit/c434c2b90ab4547a27ca35ee23cbd9f2497d1f34))
* adding debug console ([d6990bb](github.com/xtc1337/StashInteractiveTools/commit/d6990bbbfb178a5299fbf20140bf82ea975d5e27))
* ive-connect support ([03a0cb0](github.com/xtc1337/StashInteractiveTools/commit/03a0cb0490d4c75e032eceb7547056ac82baf15d))
* set as default support ([5d14ef1](github.com/xtc1337/StashInteractiveTools/commit/5d14ef1ea1f15a209b58a4b007fd68b4f6509a43))
* switch out default logging mode  for plugin ([babf335](github.com/xtc1337/StashInteractiveTools/commit/babf335ed2d3bc156e3acfd218a2605a455e7f9f))

### Bug Fixes

* address plugin crashing when merging utility items ([1214aad](github.com/xtc1337/StashInteractiveTools/commit/1214aad37983fba581a84419e425e57f680cd3ef))
* address uploading not responding to script changes ([6a549b6](github.com/xtc1337/StashInteractiveTools/commit/6a549b6a7415bc0fa047972a8a74ade83aaf2da8))
* addressed conflicts with Valkyr-JS plugins ([9438385](github.com/xtc1337/StashInteractiveTools/commit/94383855267c3f499566be0e7c7e1de7fee8401f)), closes [#15](github.com/xtc1337/StashInteractiveTools/issues/15)
* addressed duplicate db entries ([a20a595](github.com/xtc1337/StashInteractiveTools/commit/a20a595c0b5570e9f1dba025f9357461e47a2014))
* **build:** share release rules with the version-stamping dry run ([a97602e](github.com/xtc1337/StashInteractiveTools/commit/a97602e53256a93fb0a95c3fe296cbd7c1af3659))
* dep install logic ([faa7732](github.com/xtc1337/StashInteractiveTools/commit/faa7732ec4480d97363deabe0af85a03c95e6d73))
* ensure that `MainNavBar.UtilityItems` includes the children ([269a704](github.com/xtc1337/StashInteractiveTools/commit/269a704c7073326078cf3403538a8309a03113d8))
* ensure that `MainNavBar.UtilityItems` includes the children ([004ef4d](github.com/xtc1337/StashInteractiveTools/commit/004ef4d084a237ffb209825dd2de62f3b16e0fab))
* ensure that `MainNavBar.UtilityItems` includes the children , correctly this time ([1873f70](github.com/xtc1337/StashInteractiveTools/commit/1873f70d152fce2005f283481830283ed1f0df9d))
* fixed crashing bug ([185c33a](github.com/xtc1337/StashInteractiveTools/commit/185c33ae2e1f5380e26304700a6255739db96c6b))
* fixed remap script for windows ([37724a5](github.com/xtc1337/StashInteractiveTools/commit/37724a5eea81bc5cdc0f1b4a70c0b1ca9f4e4999))
* lazy loading of python db module ([6812b4a](github.com/xtc1337/StashInteractiveTools/commit/6812b4a0e96e5b63e5c66fa8f217e586657f05b2))
* update call for `get_funscripts` when calling `tag` task ([90959d5](github.com/xtc1337/StashInteractiveTools/commit/90959d5b0ee297990efbea1b875e248d1d937668))
* update remap to call `init_task.get_funscripts` with correct arguments after refactor ([5f0b88f](github.com/xtc1337/StashInteractiveTools/commit/5f0b88f1196e69c76d04d0506dd1d9622fbb3437))
* update semantic-release configuration ([67fbf02](github.com/xtc1337/StashInteractiveTools/commit/67fbf027ee40b7fff81e9bf56401ec161c7402a7))
* updated how plugin hooks into native render results ([f46e458](github.com/xtc1337/StashInteractiveTools/commit/f46e45818a4d215122d2b30ad7b372b4b41d5b49))

## [1.1.0](github.com/xtc1337/StashInteractiveTools/compare/v1.0.0...v1.1.0) (2026-01-21)

- modify script component ([13ebb8b](github.com/xtc1337/StashInteractiveTools/commit/13ebb8beed3f068e9a0eff499b4e595879ffbae3))

### Features

- adding ivdb.io support ([#10](github.com/xtc1337/StashInteractiveTools/issues/10)) ([14b77bb](github.com/xtc1337/StashInteractiveTools/commit/14b77bbd1c2b49c21aef88a9c48e7fdbfeae4094))
- adding saving of modifier presets and editing ([b40870c](github.com/xtc1337/StashInteractiveTools/commit/b40870cf4d5cf37fb1b417d7e6eb16c07ff4fa72))
- adding script modifiers ([d16f91c](github.com/xtc1337/StashInteractiveTools/commit/d16f91c6ffb6bd97bac2aff288a4dd390a4b596a))
- adding setup to support to ive-connect ([90fcffa](github.com/xtc1337/StashInteractiveTools/commit/90fcffa412d90c4a2a86baf686ab26f4440c9ef5))
- funscript 're'heatmapping ([#11](github.com/xtc1337/StashInteractiveTools/issues/11)) ([11d4d27](github.com/xtc1337/StashInteractiveTools/commit/11d4d279e989ab96dbe6bd2a45e087ae09f6bb54))
- move tools to their own tab ([4520597](github.com/xtc1337/StashInteractiveTools/commit/4520597f0edef6086254c690f9b321830bb0bed6))

### Bug Fixes

- adding local funscript support ([2af2f4a](github.com/xtc1337/StashInteractiveTools/commit/2af2f4a2e7d5997c4cd419edb80183f22e569fe7))
- saving of modifiers ([9ee8b02](github.com/xtc1337/StashInteractiveTools/commit/9ee8b02cb6e005a195cfeea31aa4934959bc6fb1))
- script playing logic ([0543e06](github.com/xtc1337/StashInteractiveTools/commit/0543e06041a208a9a9334a682f19e6613391cc86))
- script routing ([0188311](github.com/xtc1337/StashInteractiveTools/commit/0188311101325b4f73b7c0a9ec6bac35bcf14fa1))
- script uploading ([160eead](github.com/xtc1337/StashInteractiveTools/commit/160eead191c560387408863614f89e8ebadf2675))
- some rte errors ([3e589c5](github.com/xtc1337/StashInteractiveTools/commit/3e589c56cf2155c4825cde55f31b79b0f836d355))

## 1.0.0 (2025-06-10)

- tasks into their own file with progress bars ([6ab8a13](github.com/blackx69/StashInteractiveTools/commit/6ab8a13aa23206b8fa8f7a7d4236442d0cab58ba))

### Features

- added `alwaysDefaultToStashSyncOffset` plugin option ([b408751](github.com/blackx69/StashInteractiveTools/commit/b40875172c98994abca74b0b6cf0cc5ed73fe33e))

### Bug Fixes

- dropdown selection ([0e7404e](github.com/blackx69/StashInteractiveTools/commit/0e7404ea5af55e94f079e4f8f46c782419cc491b))
- ensure that `Default` script is always first and refactored script finding ([27b4e08](github.com/blackx69/StashInteractiveTools/commit/27b4e0842b0d3ad694eb93794a46ef3cb962b413))
- ensure that `init` task is only ran when `scene_id` passed, thanks [@imoplex](github.com/imoplex) ([b23206a](github.com/blackx69/StashInteractiveTools/commit/b23206aa646c76a180e7078f80554d9f90c396e8))
- install script ([9b5a770](github.com/blackx69/StashInteractiveTools/commit/9b5a7706a6af8e94e294256d8a89cc08634d2c0f))
- name is now escaped when trying to find other funscripts ([0a1d901](github.com/blackx69/StashInteractiveTools/commit/0a1d901ddf6feff3bb2ade74535a49aa0dcb4083))
- remove showing dropdown when only the default script ([d1dde5c](github.com/blackx69/StashInteractiveTools/commit/d1dde5c2d6b211e25a3ec526382526af5746782f))
- removed replacing stash url from `127.0.0.0` with `localhost` ([1a7779b](github.com/blackx69/StashInteractiveTools/commit/1a7779b27abedc6407b05747e398fd25bda4cc13))
- replace plugin assets url with viewing hostname ([145a800](github.com/blackx69/StashInteractiveTools/commit/145a800521e987ea87d18c5547e8154092cc130a))
- sliders not being visible ([f2d06a4](github.com/blackx69/StashInteractiveTools/commit/f2d06a44cbbe9b9b3581b135b35d6ef5f83feada))
- updated error log writing ([d6d9ccf](github.com/blackx69/StashInteractiveTools/commit/d6d9ccf11392dd23adf235f214a7d0fb2f8085cd))
- updated script switching logic ([d89a77f](github.com/blackx69/StashInteractiveTools/commit/d89a77ffaca777d934f8742c1bbba4b61de288c7))
- Use origin property instead of hostname ([#7](github.com/blackx69/StashInteractiveTools/issues/7)) ([dfdd460](github.com/blackx69/StashInteractiveTools/commit/dfdd460233dffa741751c78d55f009a6a45db588))

# [1.0.0-next.6](github.com/blackx69/StashInteractiveTools/compare/v1.0.0-next.5...v1.0.0-next.6) (2025-02-26)

### Bug Fixes

- dropdown selection ([0e7404e](github.com/blackx69/StashInteractiveTools/commit/0e7404ea5af55e94f079e4f8f46c782419cc491b))

# [1.0.0-next.5](github.com/blackx69/StashInteractiveTools/compare/v1.0.0-next.4...v1.0.0-next.5) (2025-02-26)

### Bug Fixes

- ensure that `Default` script is always first and refactored script finding ([27b4e08](github.com/blackx69/StashInteractiveTools/commit/27b4e0842b0d3ad694eb93794a46ef3cb962b413))

# [1.0.0-next.4](github.com/blackx69/StashInteractiveTools/compare/v1.0.0-next.3...v1.0.0-next.4) (2025-02-26)

### Bug Fixes

- replace plugin assets url with viewing hostname ([145a800](github.com/blackx69/StashInteractiveTools/commit/145a800521e987ea87d18c5547e8154092cc130a))

# [1.0.0-next.3](github.com/blackx69/StashInteractiveTools/compare/v1.0.0-next.2...v1.0.0-next.3) (2025-02-20)

### Bug Fixes

- name is now escaped when trying to find other funscripts ([0a1d901](github.com/blackx69/StashInteractiveTools/commit/0a1d901ddf6feff3bb2ade74535a49aa0dcb4083))

# [1.0.0-next.2](github.com/blackx69/StashInteractiveTools/compare/v1.0.0-next.1...v1.0.0-next.2) (2025-02-20)

### Bug Fixes

- updated error log writing ([d6d9ccf](github.com/blackx69/StashInteractiveTools/commit/d6d9ccf11392dd23adf235f214a7d0fb2f8085cd))

# 1.0.0-next.1 (2025-02-19)

### Bug Fixes

- ensure that `init` task is only ran when `scene_id` passed, thanks [@imoplex](github.com/imoplex) ([b23206a](github.com/blackx69/StashInteractiveTools/commit/b23206aa646c76a180e7078f80554d9f90c396e8))
- removed replacing stash url from `127.0.0.0` with `localhost` ([1a7779b](github.com/blackx69/StashInteractiveTools/commit/1a7779b27abedc6407b05747e398fd25bda4cc13))
- updated script switching logic ([d89a77f](github.com/blackx69/StashInteractiveTools/commit/d89a77ffaca777d934f8742c1bbba4b61de288c7))
