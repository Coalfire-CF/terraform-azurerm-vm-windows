# Changelog

## [3.0.1](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/compare/v3.0.0...v3.0.1) (2026-12-08)


### Miscellaneous

* **deps:** bump the org-actions group across 1 directory with 7 updates ([#151](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/issues/151)) ([178425a](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/178425a85b505c768d1daad43c67e422ec05f2e2))
* **deps:** bump the org-actions group with 7 updates ([#152](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/issues/152)) ([07791a5](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/07791a5f77904132084d7142a50b2cf1345cf073))


### Documentation

* wrap Markdown lines at 120 characters (Coalfire-CF/Actions[#375](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/issues/375)) ([#147](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/issues/147)) ([1bb279f](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/1bb279f17d1df5100c94bfa37208e3022c65459e))

## [3.0.0](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/compare/v2.0.1...v3.0.0) (2026-10-21)


### ⚠ BREAKING CHANGES

* vm_tags is now tags. diag_log_analytics_id replaces la_name and la_resource_group_name. storage_account_vmdiag_name is removed. kv_id is required. availability_zone is a string. custom_scripts is PowerShell and the join script must be a .ps1 taking the parameters in the README.

### Features

* require Terraform 1.16.6 and azurerm 5.10 ([#145](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/issues/145)) ([0fab2a7](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/0fab2a7ad96b2d556f2af155947d4e88641c558b))

## [2.0.1](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/compare/v2.0.0...v2.0.1) (2026-10-20)


### Miscellaneous

* **deps:** bump the org-actions group across 1 directory with 7 updates ([#141](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/issues/141)) ([6d9ff33](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/6d9ff33c76efcda09db5a57371e4429a635e8dba))

## [2.0.0](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/compare/v1.1.2...v2.0.0) (2026-10-20)


### ⚠ BREAKING CHANGES

* require Terraform 1.16 and azurerm 5.7 ([#142](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/issues/142))

### Features

* require Terraform 1.16 and azurerm 5.7 ([#142](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/issues/142)) ([a12b43d](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/a12b43dc99e0c1390185435cfa01c0894f5c1c59))

## [1.1.2](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/compare/v1.1.1...v1.1.2) (2026-10-20)


### Miscellaneous

* adopt Actions v0.12.1 (bypass auto-merge + event-driven re-merge) ([e03b17b](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/e03b17bb810a416186e8ad8e30e6482dce5e3ee4))
* **ci:** add org-dependabot-auto-merge caller (v0.11.3) ([#123](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/issues/123)) ([ffc8dea](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/ffc8deadd6cf9516d6f2cabb757e50551ceb233e))
* **ci:** adopt Coalfire-CF/Actions v0.11.3 ([#121](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/issues/121)) ([ab33813](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/ab3381311caee78504c1c39daace10a61d5b8e03))
* **deps:** bump the org-actions group across 1 directory with 7 updates ([#135](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/issues/135)) ([5ed057f](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/5ed057f0816c724ed6b92e85b3a0f01472daad3e))
* **deps:** bump the org-actions group with 7 updates ([#130](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/issues/130)) ([b51f017](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/b51f0176f21124d08cca65d28b6ed363f7596fb1))
* **deps:** bump the org-actions group with 7 updates ([#140](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/issues/140)) ([43d39ea](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/43d39ea3dce91a3360ce49844d13c7549e594fdf))
* **deps:** bump the org-actions group with 8 updates ([#124](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/issues/124)) ([b12ec22](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/b12ec22eff1a17b1e20244c3d161a64e2a9e5869))
* **deps:** bump the org-actions group with 8 updates ([#125](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/issues/125)) ([90e752d](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/90e752dc16803902516f0ba8a15106e4261693d4))
* **deps:** bump the org-actions group with 8 updates ([#126](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/issues/126)) ([d89c80a](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/d89c80a60a60501159622ca9341442277c4a5536))
* **deps:** bump the org-actions group with 8 updates ([#127](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/issues/127)) ([13a9e76](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/13a9e76810b2a44ed78d7616dd160b07f1278d05))
* **docs:** generate README from _header.md and _footer.md ([#133](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/issues/133)) ([db0d007](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/db0d007d2ceb0606ddaeba0feb9c7a4fa2f7239a))
* refresh PR template ([#132](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/issues/132)) ([433595d](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/433595d59009cc352fbc8ccf9ed596a83312e5b0))
* retire org-tree-readme ([#128](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/issues/128)) ([b77f700](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/b77f7001a63c9ebfd8000ea5277c8b96965484ad))

## [1.1.1](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/compare/v1.1.0...v1.1.1) (2026-07-06)


### Bug Fixes

* **ci:** remove retired org-checkov caller (Checkov retired org-wide — ADR-0017, Actions[#130](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/issues/130)) ([#115](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/issues/115)) ([a521b20](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/a521b20773c8fbc963cc9446a9940340df58d50f))
* tf validate workflow ([c9976da](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/c9976daa99b48650eca9d17601db924fcfd0e66d))
* tf validate workflow ([ee1db8a](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/ee1db8a070f618376bda2847b7a321aa12a18f84))
* update license year to 2026 ([#30](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/issues/30)) ([c318e7a](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/c318e7a1f83f53adcb7e5de5048f40d75e3bf317))
* use correct CoalForge team slug ([d6efd0d](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/d6efd0d086dcf5ab7861d8e16751eff96dfc67ca))


### Miscellaneous

* **deps:** bump actions/create-github-app-token from 2 to 3 ([818afb0](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/818afb0229bdc3b73790ef842c6d557b434f53b7))
* **deps:** bump actions/create-github-app-token from 2 to 3 ([bb91c12](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/bb91c1231707a547feed3b426da5e687433abafb))
* **deps:** bump actions/github-script from 8 to 9 ([#109](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/issues/109)) ([9388b20](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/9388b20b56ba5f8d2c0bac447693aed3edb4b777))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([0184ffb](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/0184ffb047b38f586fc7f6ece18a83fe575a6237))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([139297b](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/139297bc9cf72f8dc93c013736657a8cad814742))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([ccd6c52](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/ccd6c5219018d4517ff450ea3c17ac4635bad656))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([af135a2](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/af135a20f1fbe371ba073fd5a6a29a290da0c8e6))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([df50bad](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/df50bad3b5232495162102e5cf0fdaf157e01925))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([78c4bd0](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/78c4bd0f5342e0ee79f628f71821ea430c315b01))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([a87ff94](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/a87ff9400c00e72687bddc3cced77cd269661f95))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([#34](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/issues/34)) ([a004d67](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/a004d679f31f04530f355790d1a69af41bc26a17))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.1.1 to 0.2.1 ([71824b1](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/71824b103ca5421b5b62d11225f517e1d481f8f8))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.2.1 to 0.2.2 ([e23df4f](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/e23df4f0daa7b609a4755277c0be2d0ee5acfe4b))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.2.2 to 0.2.4 ([569cf8a](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/569cf8a94898cd391b6465f813a1cfe5e0397171))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.2.4 to 0.3.1 ([7db19fa](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/7db19fadca8d2cfb5a7e3ccf3ccf6717af5b2e74))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.3.1 to 0.3.2 ([efc70c6](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/efc70c670723f2b71bc853bcfed13a0e3c9eeafc))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.3.2 to 0.4.1 ([a2c80f8](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/a2c80f80153a7d1ec94f874bd551728b85939a81))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.4.1 to 0.5.1 ([dfa772f](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/dfa772f86cbd45752d217c81472f220359c1f302))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([e6834b2](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/e6834b2fd879dee443ef6a2a5fca87e51ba77c3e))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([1d8f91e](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/1d8f91e5dcc5a5217044eba46fae6bf86f222e14))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([2835ebf](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/2835ebf2eddcdddea4ddca1d145396f4ebcff15a))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([66a3b38](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/66a3b38766cd92d9396859ae53829c276ec8be22))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([b3586c8](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/b3586c8d362197d8a18b38c19f699c46e9df7f9a))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([e4f3cdf](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/e4f3cdf13d043a61db81e01ad4d96d157acddd29))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([695eef1](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/695eef165156d5711e9e012f4f70e43cdcd2458a))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([bbadbcc](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/bbadbcc07d8b4ec8ce79c19362674ff6194ee5cc))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([#36](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/issues/36)) ([5e98a05](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/5e98a05b269706505025ef7bdfac375abf49ebaf))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.1.1 to 0.2.1 ([9ef2ae5](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/9ef2ae5e09d34d9501222879d8d07393f994dd2f))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.2.1 to 0.2.4 ([96a7087](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/96a7087c35ab00bf1d1429508f5e3935de56e22b))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.2.4 to 0.3.0 ([635d619](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/635d6197066fe30ecf33cd2a3ff00593ed03d783))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.3.0 to 0.3.1 ([18c0fde](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/18c0fdeca1ccc8761195a53ff480cf1f8634fc39))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.3.1 to 0.3.2 ([8475289](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/84752897478e15e93c72ee121672fbaf3d11453e))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.3.2 to 0.4.0 ([a2b2825](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/a2b282560bf73795950f7a6ce6e9342f5a51830b))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.4.0 to 0.4.1 ([21795f7](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/21795f794464901c38340d30337b942418da20bd))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.4.1 to 0.5.1 ([dd7078a](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/dd7078a717737c656b1407fe202823e777454074))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([af02cd6](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/af02cd622f6b54bdb0aad49c5eca40bfa43217ec))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([0ca40e9](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/0ca40e9f808d1c687cc7c65b4b274d6086e7e2db))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([5fb0f20](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/5fb0f20ec34d940a4540f058134b47603cfbe0f5))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([e3ab97f](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/e3ab97f28a4e94bf7aff310b363b491198a6ec6e))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([b75d951](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/b75d9512547f14697fda59fe8a47136988803271))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([df42e66](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/df42e66c6a715697237f69cca8df32a6278f8c4e))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([8df896d](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/8df896d78b65c9805c6370de825fe3442036c089))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([2c99525](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/2c995255fd014d9e5eed0c1f84e65fe21aa5f40c))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([354a6c4](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/354a6c48977a8b2df939ca37251e320cc234c407))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([aba4d48](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/aba4d485164381e682fbb1227ab3f3409ec18cd6))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([#110](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/issues/110)) ([7b0e4ce](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/7b0e4ce1e00f04c3dbe18bb71f7b414c497fba91))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([#118](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/issues/118)) ([da4e201](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/da4e20134f02ee467f012fb997a76ba09c721cef))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.1.0 to 0.1.1 ([a34f03c](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/a34f03c97317ef4d3fc12b487c2bbfab2747c86f))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.1.1 to 0.2.1 ([eeb8da1](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/eeb8da123f942974a6bf5963db528fade815e2a8))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.2.1 to 0.2.2 ([f40effb](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/f40effbe8e104379eb52a25509f5839cccfee679))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.2.2 to 0.2.4 ([8b6dc2c](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/8b6dc2c13bfc823dbe2150bd6afd3e44263c90bc))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.2.4 to 0.3.0 ([2826995](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/2826995e2f13a48116cc555ac847a3b2a6bd7dd6))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.3.0 to 0.3.1 ([5c508db](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/5c508dbc1cbe7a5414328b093d2b2862cc6bcde9))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.3.1 to 0.3.2 ([7dc5600](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/7dc560017aac1dec257df26fed3603064640b8b9))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.3.2 to 0.4.0 ([50602b2](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/50602b28ed292bed2b323c327136bdbe8551e533))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.4.0 to 0.4.1 ([fdb6c74](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/fdb6c7450c06d1b5444f055807040179d43e0951))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.4.1 to 0.5.1 ([968c555](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/968c55531e0d53d10a1db9079d2161c4ea11b595))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([e78c2e5](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/e78c2e53cb801f0e14d9ca101b2731db04dd9256))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([3d4bdcd](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/3d4bdcd666f6f51909653cbdbe0058863018a8d3))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([aa965e4](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/aa965e4e83a738465d8df6a410de350a394a75cb))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([1483af5](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/1483af584b68ca1fbf18c64c83e864a1482eb6a3))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([1cf405d](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/1cf405de8bcbbead5a51027ae04194915c39acf7))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([8a3eb85](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/8a3eb85b9665df3d7906dc4ccb285501e11b72eb))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([d152f02](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/d152f0220637b4ffe4518ea6e0e53f71f931d1cc))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([da678ff](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/da678ffad1940880a0206d4f8e544a83963b3161))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([50377f3](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/50377f356f0a3bcefc581767e81b653a4379d498))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([#113](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/issues/113)) ([7eae411](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/7eae411e73a85bafb814422932bc892c91faf465))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([#120](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/issues/120)) ([56bfc04](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/56bfc0459e7b944f705e2ad3641f831a37b96043))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.1.0 to 0.1.1 ([5c95a0b](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/5c95a0bda62cd8805737b3cb90a6dbedd795716f))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.2.1 to 0.2.2 ([23e036a](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/23e036a85da7f19fcc2cceb0d9475c459d4480db))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.2.2 to 0.2.4 ([7c4c046](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/7c4c0465d2a232f677adf4591a4384f7adeac257))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.2.4 to 0.3.0 ([3a1c6d1](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/3a1c6d1a8ad367e923e980db2b34447e72d7595d))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.3.0 to 0.3.1 ([6b9e87c](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/6b9e87c5f43ec06b74d6aa2616e4b9b1aca5d52f))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.3.1 to 0.3.2 ([f0a68ad](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/f0a68ad7325602cfcdac3d38eb7d85d6500e87e9))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.3.2 to 0.4.0 ([cb50f19](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/cb50f1934c53118352d206c2e59b622583a97502))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.4.0 to 0.4.1 ([2e51c01](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/2e51c0137ceb9ae7b5fa979ce5a006a8e84add37))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.4.1 to 0.5.1 ([e5ec065](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/e5ec065ca6320e1b35922b3b5777994f585564db))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([43cba81](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/43cba81d62edf9e3ac0295092f28f0b49b5bd853))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([3fe7501](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/3fe7501e37a4baa45de44135203c8b17440e52ad))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([cfe77e7](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/cfe77e7d3c408f7eb07530ebed681ce288f22952))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([fbe3b91](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/fbe3b91a78340c1f402426e72b0e4f8b308fbd50))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([a30db2b](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/a30db2b7fac0dae69814a3d4122b371a84e16caa))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([29d6694](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/29d66946fb8fd2667966386b5520dfb4fb9b2942))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([6ae2d7d](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/6ae2d7de39da3d642493e6eb4b9bf264c434e7a9))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([42117b0](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/42117b0ac8fb0175301b7bb4f6a8989e9c7c3aca))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([#112](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/issues/112)) ([2b21487](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/2b21487db727a9859b0758b917d6176d157aeb0d))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.1.0 to 0.1.1 ([1838a58](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/1838a582e6713a9ec72a65bbe7c65d0f6734b874))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.1.1 to 0.2.1 ([db962e8](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/db962e8ba541e3777dcbdb7fa68c9765cc16f009))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.2.1 to 0.2.2 ([5064976](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/506497600253bfde3b69531915f4f0c65d131a79))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.2.2 to 0.2.4 ([80e9d60](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/80e9d601f1cde797f883eea12dd70c4652a9f591))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.2.4 to 0.3.1 ([8ad9dac](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/8ad9dac2a2611b42ab258e1e7ee94ba7cc05b654))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.3.1 to 0.3.2 ([f88b3b0](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/f88b3b08691cdb93411ca2c06a386bf3b4b41bb7))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.3.2 to 0.4.1 ([b3f4bb2](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/b3f4bb27015e9f2f326a6cd71e264f9bef169d54))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.4.1 to 0.5.1 ([4bf341c](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/4bf341c484b3747885bbb3a56e2d2abe1ab55469))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([3f8d0a0](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/3f8d0a0392b9ef3f6ef2392e6c3318cb501b1f93))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([9b8cb4c](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/9b8cb4c4e86c6a445e319b62f4141b78a805946b))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([537ebb4](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/537ebb46b4ae083211a83e4e204a4a6dcaf03568))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([1ddd012](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/1ddd012206d2c4a66b94cdf4328cb9c85d8cd023))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([406cc36](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/406cc368346ce6617edb20c0e8cfa5f3807f67e5))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([2f58089](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/2f5808933edfaade9e516b8680c41b1eb5dd8a11))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([2928ced](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/2928cedeeca1671b9db7b6dae5da0a1d218c97d7))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([#116](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/issues/116)) ([1c3f015](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/1c3f0153f930c24b7f4c2df86e851bac8292096f))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.1.0 to 0.1.1 ([f1f4c9e](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/f1f4c9e365d2df065fa721bfce6dee486dc09456))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.1.1 to 0.2.1 ([a798245](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/a798245a2579b05e21e9271c0d889328546585ca))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.2.1 to 0.2.4 ([55710f0](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/55710f08509a345ab0abf5c042d292daaca00680))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.2.4 to 0.3.1 ([dc43c99](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/dc43c99e0eaa7693691281342e9b34c5710c27b5))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.3.1 to 0.3.2 ([f620e28](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/f620e286e11b7ffabf39103f089bc586d1be45c9))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.3.2 to 0.4.1 ([c0d05b7](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/c0d05b777db91942fffbb56fb667ebe0989ba601))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.4.1 to 0.5.1 ([a7cad7e](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/a7cad7eba127a041f6bdafdc736cc149f85c91ff))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([6e3f304](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/6e3f3047aa2895c0d8e72fa25b663df6bc910d37))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([9fa0ce6](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/9fa0ce6d78461a9ae8131dfbdf63f58fdf3a8042))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([f4509d5](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/f4509d561b20023c7d1a1224f0b70f85dfc23e75))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([72cdbf5](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/72cdbf5c7ef84bf26b5808b43f541c862801945a))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([8f5a5c1](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/8f5a5c1a6be7d50895acc32b311435ce3655192e))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([de6f2bc](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/de6f2bc2889b7f77c3cc14db5be6f6fc5ed0f8c6))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([f39fbd0](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/f39fbd099ed9a3cda6ad903a60ccfd8a2fdd86dd))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([#114](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/issues/114)) ([a74094e](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/a74094e3b62687ca30cdcc13b662a35e3079fb73))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([#117](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/issues/117)) ([5b26fb3](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/5b26fb3a5e15a4b42d5a27f72444330e48f3921a))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([#35](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/issues/35)) ([c2d1205](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/c2d1205c42c292f8044d99ec6be54549d8c203e8))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.1.1 to 0.2.1 ([c6144ca](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/c6144caefe9bf91b10b0064ef752460ad522778b))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.2.2 to 0.2.4 ([ef921f3](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/ef921f3008783caeeb48323fd5c32a722496da0c))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.2.4 to 0.3.0 ([19fb285](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/19fb2854be8871aecee44a2f13726da8a005a7b2))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.3.0 to 0.3.1 ([7724ec4](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/7724ec448548266b8d282277c0c279951e0ae6ab))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.3.1 to 0.3.2 ([eb8e4bb](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/eb8e4bbd4029b7da47c057705ad23dbe09d10de1))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.3.2 to 0.4.1 ([00217fa](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/00217fa7876949516d24a563e7724cd541568bbe))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.4.1 to 0.5.1 ([9927289](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/9927289d63ef9d151d8f0d1e25cf8026869f239f))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([782eb41](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/782eb41f729c181cced6650d066b8255168cadd5))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([fdb381f](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/fdb381fd1833ab0685c4cf5f3cf13d4ab18f1030))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([ca2d7d0](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/ca2d7d0e92908d7b782538a17f93b2cf00a15c6f))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([1178ddc](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/1178ddcfbfa0a7fc14e5207cfb6e9db41d801325))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([fd61304](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/fd613040a38e4a5a155fe02a33eebea620b6ab5e))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([b40c80f](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/b40c80fd5d7495427f6440661e6fdd7526e3c97c))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([15279c1](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/15279c11be55dcffd834afd733b4acc29656488c))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([48486bd](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/48486bd7522f7d0de77c38eb0757b153158a94f4))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([601d2bd](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/601d2bd8c3c5bbe9ed2edd747992824291ad3e8c))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([716f31d](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/716f31d105826a8f4234e63baae66b5f7d7d9547))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.1.0 to 0.1.1 ([f1c5885](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/f1c58851f8e978c79f6260b2b0f3896340eafe58))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.1.1 to 0.2.1 ([af3eeb9](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/af3eeb97230d47fe998e2c7bdab9358783fd27f4))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.2.1 to 0.2.2 ([c5b3e7c](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/c5b3e7c01be27adf978d4b525de33d7d024f52ff))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.2.2 to 0.2.4 ([3b93e39](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/3b93e393a196ddc11f988be1f1bf56401190b374))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.2.4 to 0.3.0 ([509da19](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/509da19b401604ba7225d9877db70a86eeb483b0))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.3.0 to 0.3.1 ([c3e9751](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/c3e975127fb896cd9acb8d217b18668b9845b8d2))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.3.1 to 0.3.2 ([477d053](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/477d053862a7e53552d79511149edae3262ff7dc))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.3.2 to 0.4.0 ([61cb656](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/61cb65678190b1e1bbf5b58bf25bc1b36ab75900))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.4.0 to 0.4.1 ([451f950](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/451f950eabaf41d976f263b8e2caa6ccef9e860a))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.4.1 to 0.5.1 ([7711120](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/7711120aae410fd5a2a8dd13aa17790981264eee))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.5.1 to 0.8.2 ([#119](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/issues/119)) ([01c4cb6](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/01c4cb66ed1a0f3893a2f5a033376f5ab8656d09))
* mass update push by coalforge ([4a8387b](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/4a8387b98fec87c091e18f4a4e1207129c645e38))
* update CODEOWNERS ([67a2952](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/67a2952522a24eb3df1af97947de741245521cef))
* update CODEOWNERS ([2ee2a0c](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/2ee2a0ca786cf87e917108711c9dad939dd397c5))
* update org-release.yml to v0.2.1 ([#37](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/issues/37)) ([a98d425](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/a98d425fbf2d7a619a2cd8770fcd45ff04bcd532))
* update PR template ([9cb93a9](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/9cb93a98d2c43829a27f23d41a7559b25d0490de))

## [1.1.0](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/compare/v1.0.4...v1.1.0) (2025-11-07)


### Features

* initialize dependabot (coalforge) ([737d02d](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/737d02d0a17c3cd1c6d1dd5d413ebff9b851afab))
* initialize dependabot (coalforge) ([1780edc](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/1780edce51c2e076d158a91cea842623e56987c3))
* initialize release-please (coalforge) ([833aefa](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/833aefa3d3b588eeb7253763b5c1be52e72beb3d))
* initialize release-please (coalforge) ([f83cef7](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/f83cef7b61528721550c1d3bd647435d5f887a02))


### Miscellaneous

* **deps:** bump actions/checkout from 3 to 5 ([c3f9d1a](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/c3f9d1a22a616821321d7090326e405de2dd6be2))
* **deps:** bump actions/checkout from 3 to 5 ([82b1cc8](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/82b1cc82a993450dfd677e2e639c601238222a80))
* **deps:** bump hashicorp/setup-terraform from 1 to 3 ([33ec5d1](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/33ec5d11a413ae3cc03a945cba7222932a0f6904))
* **deps:** bump hashicorp/setup-terraform from 1 to 3 ([5dcf8cb](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/5dcf8cb4c76e08603caddc9e6326c4d107ccd578))
* refresh dependabot.yml & TF sources ([7c0cdd6](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/7c0cdd6e07146cc5989009e163354f4739549b15))
* Sync template files ([56cc3af](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/56cc3afaeb80129bdc9770255d2f4486765d53b9))
* Sync template files from Coalfire-CF/CS-ToolingTemplate ([652c06c](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/652c06cce22d398e0280eee44d05237e1d6b4cf2))
* update README tree ([06d2fcb](https://github.com/Coalfire-CF/terraform-azurerm-vm-windows/commit/06d2fcb5cf70486242eb693b705543ce177f4036))
