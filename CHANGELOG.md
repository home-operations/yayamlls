# Changelog

## [0.3.4](https://github.com/home-operations/yayamlls/compare/0.3.3...0.3.4) (2027-01-02)


### Features

* **release:** publish a signed packslip with each release ([#302](https://github.com/home-operations/yayamlls/issues/302)) ([c2474aa](https://github.com/home-operations/yayamlls/commit/c2474aa3108a268d1daab4184815f8178ae01650))


### Bug Fixes

* **validate:** resolve a relative --root before loading workspace config ([#286](https://github.com/home-operations/yayamlls/issues/286)) ([e472c91](https://github.com/home-operations/yayamlls/commit/e472c91ec740856b44de32a7250fa7580187165f))


### Continuous Integration

* **govulncheck:** run the scan on a schedule ([a2aba34](https://github.com/home-operations/yayamlls/commit/a2aba3425e558959444c4edfae5f86b4926ed4db))
* **release:** compress image layers with zstd ([7af6652](https://github.com/home-operations/yayamlls/commit/7af66528683f261a2612be01d89ff69b1a2bc3b7))
* replace the shared workflow-lint action with zizmor-action ([2270d59](https://github.com/home-operations/yayamlls/commit/2270d59f102462a655ca45b514957d8fd1cfee89))


### Miscellaneous Chores

* **github-action:** update action actions/setup-node (v7.1.0 → v7.2.0) ([#308](https://github.com/home-operations/yayamlls/issues/308)) ([61f6d32](https://github.com/home-operations/yayamlls/commit/61f6d32fbc9730561ca6fa517a51c50626a33937))
* **github-action:** update action anchore/sbom-action (v0.24.3 → v0.24.4) ([#296](https://github.com/home-operations/yayamlls/issues/296)) ([c932dac](https://github.com/home-operations/yayamlls/commit/c932dac0bb7c358f80915f803a6acb481a85bc33))
* **github-action:** update action docker/github-builder (v1.18.1 → v1.19.0) ([#270](https://github.com/home-operations/yayamlls/issues/270)) ([ba1b89b](https://github.com/home-operations/yayamlls/commit/ba1b89b8f3c995ad874cd15d123700d3c15a4fce))
* **github-action:** update action docker/github-builder (v1.21.0 → v1.22.0) ([#330](https://github.com/home-operations/yayamlls/issues/330)) ([bf2de69](https://github.com/home-operations/yayamlls/commit/bf2de69fc4ab73ee2e79e54ee28022ecf908c4b5))
* **github-action:** update action googleapis/release-please-action (v5.0.0 → v5.0.1) ([#316](https://github.com/home-operations/yayamlls/issues/316)) ([688bfd8](https://github.com/home-operations/yayamlls/commit/688bfd8436b2416d1fc38e83571293912eacefe5))
* **github-action:** update action googleapis/release-please-action (v5.0.1 → v5.0.2) ([#321](https://github.com/home-operations/yayamlls/issues/321)) ([b2798fa](https://github.com/home-operations/yayamlls/commit/b2798faf73cade963bb0ec84aca62cf47eeab73b))
* **github-action:** update action googleapis/release-please-action (v5.0.2 → v5.0.3) ([#324](https://github.com/home-operations/yayamlls/issues/324)) ([de74499](https://github.com/home-operations/yayamlls/commit/de7449966a64e0cbebc9feca67cddef1ab9efde5))
* **github-action:** update action jdx/mise-action (v5.2.10 → v5.3.0) ([#289](https://github.com/home-operations/yayamlls/issues/289)) ([da7673f](https://github.com/home-operations/yayamlls/commit/da7673f838dc0b075bc8b01eda8574f2b5cc3578))
* **github-action:** update action jdx/mise-action (v5.2.4 → v5.2.5) ([#262](https://github.com/home-operations/yayamlls/issues/262)) ([3d05ab3](https://github.com/home-operations/yayamlls/commit/3d05ab331a324da4cfc70388ae3a0ab24a685986))
* **github-action:** update action jdx/mise-action (v5.2.6 → v5.2.7) ([#271](https://github.com/home-operations/yayamlls/issues/271)) ([cd4a87c](https://github.com/home-operations/yayamlls/commit/cd4a87cd36970b09768be87a364be69aca8ce84f))
* **github-action:** update action jdx/mise-action (v5.2.7 → v5.2.8) ([#277](https://github.com/home-operations/yayamlls/issues/277)) ([7afc0c3](https://github.com/home-operations/yayamlls/commit/7afc0c35e34acc8a6eee502af510b955b7386959))
* **github-action:** update action jdx/mise-action (v5.2.8 → v5.2.9) ([#281](https://github.com/home-operations/yayamlls/issues/281)) ([26fa48a](https://github.com/home-operations/yayamlls/commit/26fa48ae733f00ded3dd6284fc7fee40fb493b30))
* **github-action:** update action jdx/mise-action (v5.3.0 → v5.4.0) ([#303](https://github.com/home-operations/yayamlls/issues/303)) ([8b2f174](https://github.com/home-operations/yayamlls/commit/8b2f1742fbc524282ca42308dd2605026221f7fa))
* **github-action:** update action jdx/mise-action (v5.6.0 → v5.6.1) ([#323](https://github.com/home-operations/yayamlls/issues/323)) ([77bdfdc](https://github.com/home-operations/yayamlls/commit/77bdfdca0f41b74457058f66ac7a3a9bdc58b604))
* **github-action:** update action jdx/mise-action (v5.6.1 → v5.6.2) ([#329](https://github.com/home-operations/yayamlls/issues/329)) ([f982dbe](https://github.com/home-operations/yayamlls/commit/f982dbeab4bb9f1a6425d2a7cda4f8e3236134bc))
* **github-action:** update action jdx/mise-action (v5.6.2 → v5.7.0) ([#334](https://github.com/home-operations/yayamlls/issues/334)) ([93f1852](https://github.com/home-operations/yayamlls/commit/93f185200cc0f100dff427be329a30b829bef7ef))
* **github-action:** update action jdx/mise-action (v5.7.0 → v5.7.1) ([#336](https://github.com/home-operations/yayamlls/issues/336)) ([f2ad376](https://github.com/home-operations/yayamlls/commit/f2ad376166cfb9f5bbdd87d378bf8ecaf589a29b))
* **github-action:** update action jdx/mise-action (v5.7.1 → v5.8.0) ([#338](https://github.com/home-operations/yayamlls/issues/338)) ([cad36d3](https://github.com/home-operations/yayamlls/commit/cad36d30ce36d54ceeccebe582f57f2824c4b152))
* **github-action:** update action jdx/packslip (v1.11.5 → v1.11.6) ([#306](https://github.com/home-operations/yayamlls/issues/306)) ([c3d40d9](https://github.com/home-operations/yayamlls/commit/c3d40d924b7a1fc081e29d75c6fb308badc8424e))
* **github-action:** update action jdx/packslip (v1.12.0 → v1.12.1) ([#327](https://github.com/home-operations/yayamlls/issues/327)) ([9f8c3a5](https://github.com/home-operations/yayamlls/commit/9f8c3a5b59ac75037b31be5305de529e1ba0d9d0))
* **github-action:** update action jdx/packslip (v1.12.2 → v1.13.0) ([#335](https://github.com/home-operations/yayamlls/issues/335)) ([db0b989](https://github.com/home-operations/yayamlls/commit/db0b98910a3f7f3d28e4ec067f630a6894ad8913))
* **github-action:** update action sigstore/cosign-installer (v4.1.2 → v4.1.3) ([#269](https://github.com/home-operations/yayamlls/issues/269)) ([5b0e8c2](https://github.com/home-operations/yayamlls/commit/5b0e8c21a12b162caa863303ba4fe2a6f8072039))
* **github-action:** update action sigstore/cosign-installer (v4.1.3 → v4.1.4) ([#299](https://github.com/home-operations/yayamlls/issues/299)) ([c8af355](https://github.com/home-operations/yayamlls/commit/c8af355099144e94761de022c8e853d4ce334323))
* **github-action:** update github-actions ([#264](https://github.com/home-operations/yayamlls/issues/264)) ([5625c66](https://github.com/home-operations/yayamlls/commit/5625c66ce88b346a8249b562da1fbedf080d55aa))
* **github-action:** update github-actions ([#288](https://github.com/home-operations/yayamlls/issues/288)) ([eb80024](https://github.com/home-operations/yayamlls/commit/eb80024940c7a27f83e63266c03af77f1a0c5e50))
* **github-action:** update github-actions ([#307](https://github.com/home-operations/yayamlls/issues/307)) ([2dac24c](https://github.com/home-operations/yayamlls/commit/2dac24c851cde5f760afc941d7770ba1b72828ba))
* **github-action:** update github-actions ([#314](https://github.com/home-operations/yayamlls/issues/314)) ([481f026](https://github.com/home-operations/yayamlls/commit/481f0261b98feb07ed8d1ccb762362791fcbc8d5))
* **github-action:** update github-actions ([#332](https://github.com/home-operations/yayamlls/issues/332)) ([3182752](https://github.com/home-operations/yayamlls/commit/3182752129f6aa119d54cbf39cd7490fb5473449))
* **mise:** install oxfmt from GitHub releases ([#278](https://github.com/home-operations/yayamlls/issues/278)) ([9c54a2e](https://github.com/home-operations/yayamlls/commit/9c54a2ebe210a2e91978cf5af45ec0fca7b7c86a))
* **mise:** update mise tools ([#315](https://github.com/home-operations/yayamlls/issues/315)) ([219e91d](https://github.com/home-operations/yayamlls/commit/219e91d776f8745b48d84f5bd083775c813d14e7))
* **mise:** update tool github:oxc-project/oxc (0.75.0 → 0.78.0) ([#279](https://github.com/home-operations/yayamlls/issues/279)) ([b25a0a3](https://github.com/home-operations/yayamlls/commit/b25a0a3722a63854a20c4ffa573f461b68030458))
* **mise:** update tool github:oxc-project/oxc (0.78.0 → 0.79.0) ([#282](https://github.com/home-operations/yayamlls/issues/282)) ([906a40c](https://github.com/home-operations/yayamlls/commit/906a40c55260a9f415ff488d32fe1e251719a6b5))
* **mise:** update tool github:oxc-project/oxc (0.79.0 → 0.80.0) ([#297](https://github.com/home-operations/yayamlls/issues/297)) ([e7e4c95](https://github.com/home-operations/yayamlls/commit/e7e4c95701b03e5f01e09a915905270f894f394e))
* **mise:** update tool github:oxc-project/oxc (0.80.0 → 0.81.0) ([#304](https://github.com/home-operations/yayamlls/issues/304)) ([43c66e2](https://github.com/home-operations/yayamlls/commit/43c66e28b60e122c71757c04a9e92d996f604f06))
* **mise:** update tool github:oxc-project/oxc (0.81.0 → 0.82.0) ([#312](https://github.com/home-operations/yayamlls/issues/312)) ([7942133](https://github.com/home-operations/yayamlls/commit/794213374c9d7c92b34e70bf383c8aa7e7e5bc7b))
* **mise:** update tool github:oxc-project/oxc (0.82.0 → 0.83.0) ([#326](https://github.com/home-operations/yayamlls/issues/326)) ([2a4404d](https://github.com/home-operations/yayamlls/commit/2a4404d466b2c42adefd46b58630729f56d95d9e))
* **mise:** update tool github:oxc-project/oxc (0.83.0 → 0.84.0) ([#333](https://github.com/home-operations/yayamlls/issues/333)) ([bd1e4b6](https://github.com/home-operations/yayamlls/commit/bd1e4b67e1fec247c7e1adeda0e24b190647aa07))
* **mise:** update tool github:oxc-project/oxc (0.84.0 → 0.85.0) ([#337](https://github.com/home-operations/yayamlls/issues/337)) ([c4adaa7](https://github.com/home-operations/yayamlls/commit/c4adaa751bc75b5980fa153d293bd44ee6a4ff23))
* **mise:** update tool go (1.27.3 → 1.27.4) ([#276](https://github.com/home-operations/yayamlls/issues/276)) ([6027a94](https://github.com/home-operations/yayamlls/commit/6027a9497a46c12f5b77a5d6ee0c9e2942fe44a7))
* **mise:** update tool go (1.27.4 → 1.27.5) ([#317](https://github.com/home-operations/yayamlls/issues/317)) ([e54a2b2](https://github.com/home-operations/yayamlls/commit/e54a2b27d64b50e343e613ea235e5faadc08e0b1))
* **mise:** update tool go:golang.org/x/vuln/cmd/govulncheck (1.9.0 → v1.10.0) ([#280](https://github.com/home-operations/yayamlls/issues/280)) ([b11540f](https://github.com/home-operations/yayamlls/commit/b11540f5e26c25d39e68208dda080ac787d94421))
* **mise:** update tool golangci-lint (2.15.0 → 2.16.0) ([#320](https://github.com/home-operations/yayamlls/issues/320)) ([a8e93cf](https://github.com/home-operations/yayamlls/commit/a8e93cf4467cb7d1002e02bdd642eea0f042d0ca))
* **mise:** update tool lefthook (2.2.2 → 2.2.3) ([#298](https://github.com/home-operations/yayamlls/issues/298)) ([fc39a61](https://github.com/home-operations/yayamlls/commit/fc39a619dabd0c5082c02223bae7744a14c5fc61))
* **mise:** update tool lefthook (2.2.3 → 2.2.4) ([#301](https://github.com/home-operations/yayamlls/issues/301)) ([031cb74](https://github.com/home-operations/yayamlls/commit/031cb74a5c9492da007251ecb8596b96a50b587d))
* **mise:** update tool lefthook (2.2.4 → 2.3.0) ([#309](https://github.com/home-operations/yayamlls/issues/309)) ([ebb1a2a](https://github.com/home-operations/yayamlls/commit/ebb1a2ae8e727cea98b8b2768681669167c51063))
* **mise:** update tool lefthook (2.3.0 → 2.3.1) ([#310](https://github.com/home-operations/yayamlls/issues/310)) ([54c9f81](https://github.com/home-operations/yayamlls/commit/54c9f81d6bf7b69bb4bb00449e491785aeac091e))
* **mise:** update tool lefthook (2.3.2 → 2.3.3) ([#325](https://github.com/home-operations/yayamlls/issues/325)) ([8cdee88](https://github.com/home-operations/yayamlls/commit/8cdee882621e52d9d8a05e31fabd31abe0119db8))
* **mise:** update tool zizmor (1.31.1 → 1.32.0) ([#265](https://github.com/home-operations/yayamlls/issues/265)) ([f8bad24](https://github.com/home-operations/yayamlls/commit/f8bad24516a25d8879434d736c1f2f7ea34d03f2))
* **mise:** update tool zizmor (1.32.0 → 1.33.0) ([#290](https://github.com/home-operations/yayamlls/issues/290)) ([16a85f3](https://github.com/home-operations/yayamlls/commit/16a85f3cc814a4d19e9b69c64715ca6e5c061ba4))
* **mise:** update tool zizmor (1.33.0 → 1.33.1) ([#291](https://github.com/home-operations/yayamlls/issues/291)) ([eb07def](https://github.com/home-operations/yayamlls/commit/eb07def532b54e851e839071dd4126674827ca82))
* **mise:** update tool zizmor (1.33.1 → 1.34.0) ([#339](https://github.com/home-operations/yayamlls/issues/339)) ([373833e](https://github.com/home-operations/yayamlls/commit/373833eb7622ed15abe30f5208a85c6501132b17))
* **npm:** update dependency @types/node (24.19.2 → 24.19.3) ([#292](https://github.com/home-operations/yayamlls/issues/292)) ([9f9a599](https://github.com/home-operations/yayamlls/commit/9f9a599aa1aa592a472fee8b0e7b251b021a3498))
* **npm:** update dependency @types/node (24.19.3 → 24.19.4) ([#294](https://github.com/home-operations/yayamlls/issues/294)) ([3755ef4](https://github.com/home-operations/yayamlls/commit/3755ef45595a07d864444575b904f0de6ba144aa))
* **npm:** update dependency @types/node (24.19.4 → 24.19.5) ([#318](https://github.com/home-operations/yayamlls/issues/318)) ([084c219](https://github.com/home-operations/yayamlls/commit/084c219913f35e8189f33c7874f95ecb535259b9))
* **npm:** update dependency @types/vscode (1.144.0 → 1.145.0) ([#266](https://github.com/home-operations/yayamlls/issues/266)) ([7e79ecb](https://github.com/home-operations/yayamlls/commit/7e79ecbd4a5cd8e1a5d6325fc88bd6af9966d43b))
* **npm:** update dependency @types/vscode (1.146.0 → 1.150.0) ([#319](https://github.com/home-operations/yayamlls/issues/319)) ([595757f](https://github.com/home-operations/yayamlls/commit/595757f96b74fb649ff851d906f4d4955449cf3b))
* **npm:** update dependency typescript (7.0.2 → 7.1.2) ([#328](https://github.com/home-operations/yayamlls/issues/328)) ([a9e857a](https://github.com/home-operations/yayamlls/commit/a9e857ab8c9167db9054a8d3e7ba2bbb1c623cae))
* **npm:** update dependency vscode (1.144.0 → 1.145.0) ([#263](https://github.com/home-operations/yayamlls/issues/263)) ([eed2551](https://github.com/home-operations/yayamlls/commit/eed2551b1079faba5be8d54bb79cf58636e62493))
* **npm:** update dependency vscode (1.145.0 → 1.145.1) ([#267](https://github.com/home-operations/yayamlls/issues/267)) ([9aa117e](https://github.com/home-operations/yayamlls/commit/9aa117ea498c5758e9131e8766bee674ac08ca0d))
* **npm:** update dependency vscode (1.145.1 → 1.145.2) ([#268](https://github.com/home-operations/yayamlls/issues/268)) ([421cf2e](https://github.com/home-operations/yayamlls/commit/421cf2eb5f968595044c0de45fb42b5e2462bf72))
* **npm:** update dependency vscode (1.145.2 → 1.145.3) ([#274](https://github.com/home-operations/yayamlls/issues/274)) ([18afaac](https://github.com/home-operations/yayamlls/commit/18afaac8882568667a201ee53c33f7b50679d6f7))
* **npm:** update dependency vscode (1.145.3 → 1.146.0) ([#275](https://github.com/home-operations/yayamlls/issues/275)) ([9c4e91e](https://github.com/home-operations/yayamlls/commit/9c4e91e0c10a3e0e5f2dfbd62eda67d7b98ae3e1))
* **npm:** update dependency vscode (1.146.0 → 1.147.0) ([#283](https://github.com/home-operations/yayamlls/issues/283)) ([c8a69ec](https://github.com/home-operations/yayamlls/commit/c8a69ec6e4dc2b34036df7fbc5677a874ebd4d59))
* **npm:** update dependency vscode (1.147.0 → 1.148.0) ([#295](https://github.com/home-operations/yayamlls/issues/295)) ([39336bd](https://github.com/home-operations/yayamlls/commit/39336bddaac9da934997d2fe9f4d40501e0dabfd))
* **npm:** update dependency vscode (1.148.0 → 1.149.0) ([#305](https://github.com/home-operations/yayamlls/issues/305)) ([35edfe6](https://github.com/home-operations/yayamlls/commit/35edfe68281b42cb8dd16ac8bf48b1592fe4a7af))
* **npm:** update dependency vscode (1.149.0 → 1.149.1) ([#311](https://github.com/home-operations/yayamlls/issues/311)) ([58088f0](https://github.com/home-operations/yayamlls/commit/58088f0aa197408c9c774f28580b7ec48e0bb079))
* **npm:** update dependency vscode (1.149.1 → 1.150.0) ([#313](https://github.com/home-operations/yayamlls/issues/313)) ([e35d9d9](https://github.com/home-operations/yayamlls/commit/e35d9d9c168f6bc713021f65b97781828036beda))
* **npm:** update dependency vscode (1.150.0 → 1.151.0) ([#322](https://github.com/home-operations/yayamlls/issues/322)) ([ee80c47](https://github.com/home-operations/yayamlls/commit/ee80c47fbde09bdbe6a0d243f9afb2ef21641a7f))
* **npm:** update dependency vscode (1.151.0 → 1.151.1) ([#331](https://github.com/home-operations/yayamlls/issues/331)) ([2172796](https://github.com/home-operations/yayamlls/commit/21727961af45a93f9d80e301b2664b94514c630c))

## [0.3.3](https://github.com/home-operations/yayamlls/compare/0.3.2...0.3.3) (2026-10-31)


### Features

* **go:** update module golang.org/x/text (v0.42.0 → v0.43.0) ([#240](https://github.com/home-operations/yayamlls/issues/240)) ([0100a43](https://github.com/home-operations/yayamlls/commit/0100a438e40d097d86a267dd685cfb2d0e228a7e))
* **npm:** update dependency vscode (1.139.1 → 1.143.0) ([#243](https://github.com/home-operations/yayamlls/issues/243)) ([6d67b17](https://github.com/home-operations/yayamlls/commit/6d67b178983d784200f59d1cb2c6d96848e8da08))


### Bug Fixes

* anchor helm values errors, fail validate on them, add trustedSchemaPaths, and harden server ([#257](https://github.com/home-operations/yayamlls/issues/257)) ([dd52eec](https://github.com/home-operations/yayamlls/commit/dd52eec85120677a37ba567bd0a60a78bed94d92))
* bound merge-key lookups, ignore NO_PROXY for proxy exemption, ha… ([#258](https://github.com/home-operations/yayamlls/issues/258)) ([8742bee](https://github.com/home-operations/yayamlls/commit/8742bee5b208809c31d032e6a5c09e8d028e19c9))
* **npm:** update dependency @types/node (24.19.0 → 24.19.1) ([#220](https://github.com/home-operations/yayamlls/issues/220)) ([bd219f4](https://github.com/home-operations/yayamlls/commit/bd219f4782a5a9c81b695c68fe856ba2f5afb02a))
* **npm:** update dependency @types/node (24.19.1 → 24.19.2) ([#231](https://github.com/home-operations/yayamlls/issues/231)) ([f9af86b](https://github.com/home-operations/yayamlls/commit/f9af86b6516102d081213612cf9fff86bb520d27))
* **npm:** update dependency vscode (1.143.0 → 1.143.1) ([#250](https://github.com/home-operations/yayamlls/issues/250)) ([eaf2fb5](https://github.com/home-operations/yayamlls/commit/eaf2fb5f092eebafbf1dbc47a63ddc0558f4da98))
* **release:** generate the brew cask hook with install_steps ([#256](https://github.com/home-operations/yayamlls/issues/256)) ([e0363a4](https://github.com/home-operations/yayamlls/commit/e0363a42a45556a37676a4845a4ba6de3eff5321))


### Documentation

* **agents:** point to the org AI Usage Policy instead of restating it ([1e8e003](https://github.com/home-operations/yayamlls/commit/1e8e00316bdafb5e1c1df360657837307f8a0fdd))
* **agents:** update AI usage policy summary ([fae72aa](https://github.com/home-operations/yayamlls/commit/fae72aa28f760b412ad52c576cd26392d395a61f))


### Continuous Integration

* mark issues and PRs stale after 180 days, close 14 days later ([b89bc49](https://github.com/home-operations/yayamlls/commit/b89bc497223c9a1f7d046c508763336fa1cc3553))
* **renovate:** remove the dispatch workflow ([33d3b14](https://github.com/home-operations/yayamlls/commit/33d3b14800f3d874bae323086365a675635fa736))


### Miscellaneous Chores

* **deps:** bump Go to 1.27.2 and golang.org/x/net to v0.60.0 ([#227](https://github.com/home-operations/yayamlls/issues/227)) ([9226acc](https://github.com/home-operations/yayamlls/commit/9226acc0918ca46513c9ba88e26f834ecd080e28))
* **github-action:** update action actions/setup-node (v7.0.0 → v7.1.0) ([#230](https://github.com/home-operations/yayamlls/issues/230)) ([8fda540](https://github.com/home-operations/yayamlls/commit/8fda540512c0ba6fcbe1f5d41fb0e86d1fc1d2db))
* **github-action:** update action docker/github-builder (v1.18.0 → v1.18.1) ([#248](https://github.com/home-operations/yayamlls/issues/248)) ([248f111](https://github.com/home-operations/yayamlls/commit/248f111510396e8c6ec42b4a653ebd93fb4c68b8))
* **github-action:** update action jdx/mise-action (v4.3.0 → v5.0.0) ([#214](https://github.com/home-operations/yayamlls/issues/214)) ([08cb76a](https://github.com/home-operations/yayamlls/commit/08cb76addd7c0106300862cc5afa440117566d2c))
* **github-action:** update action jdx/mise-action (v5.0.1 → v5.1.1) ([#221](https://github.com/home-operations/yayamlls/issues/221)) ([c0524f5](https://github.com/home-operations/yayamlls/commit/c0524f515c0bf62ddd68ab0618ba78aef42174fc))
* **github-action:** update action jdx/mise-action (v5.1.2 → v5.2.0) ([#241](https://github.com/home-operations/yayamlls/issues/241)) ([e2ca7a9](https://github.com/home-operations/yayamlls/commit/e2ca7a975273276dfbf87e649082eee4acb7e898))
* **github-action:** update action jdx/mise-action (v5.2.1 → v5.2.2) ([#247](https://github.com/home-operations/yayamlls/issues/247)) ([e301dc1](https://github.com/home-operations/yayamlls/commit/e301dc1a0fcb800f8e85fbbcf28139b4a72f6ae1))
* **github-action:** update action jdx/mise-action (v5.2.2 → v5.2.3) ([#251](https://github.com/home-operations/yayamlls/issues/251)) ([1a7347b](https://github.com/home-operations/yayamlls/commit/1a7347b39bf1f0293d012f23ba5f3634fa3a48b2))
* **github-action:** update action jdx/mise-action (v5.2.3 → v5.2.4) ([#255](https://github.com/home-operations/yayamlls/issues/255)) ([6c39740](https://github.com/home-operations/yayamlls/commit/6c39740d849201e8876904df074162b3420aca7d))
* **github-action:** update github-actions ([#217](https://github.com/home-operations/yayamlls/issues/217)) ([5abe421](https://github.com/home-operations/yayamlls/commit/5abe4215bcaacc4dd52a22701ef376498a389885))
* **github-action:** update github-actions ([#224](https://github.com/home-operations/yayamlls/issues/224)) ([996843e](https://github.com/home-operations/yayamlls/commit/996843e880244193d2a52838f5e50343f0660170))
* **github-action:** update github-actions ([#233](https://github.com/home-operations/yayamlls/issues/233)) ([1f8bec8](https://github.com/home-operations/yayamlls/commit/1f8bec842d8e6866510c1f09b6475f65ee420f57))
* **github-action:** update github-actions ([#244](https://github.com/home-operations/yayamlls/issues/244)) ([017a8a4](https://github.com/home-operations/yayamlls/commit/017a8a49df8571d6895a5f7bd5091fafa8114b50))
* **mise:** update mise tools ([#232](https://github.com/home-operations/yayamlls/issues/232)) ([4c5f9a8](https://github.com/home-operations/yayamlls/commit/4c5f9a88328994d6ac9522a60a62a3fcf0f91955))
* **mise:** update tool go (1.27.2 → 1.27.3) ([#246](https://github.com/home-operations/yayamlls/issues/246)) ([6bb53e9](https://github.com/home-operations/yayamlls/commit/6bb53e908c0c32ac9a4592f84725cd205dee1675))
* **mise:** update tool golangci-lint (2.13.2 → 2.14.0) ([#210](https://github.com/home-operations/yayamlls/issues/210)) ([760832c](https://github.com/home-operations/yayamlls/commit/760832c82a61fd8a06507d9b7603e896a26c49b1))
* **mise:** update tool golangci-lint (2.14.0 → 2.15.0) ([#242](https://github.com/home-operations/yayamlls/issues/242)) ([dc1b27c](https://github.com/home-operations/yayamlls/commit/dc1b27c928c467f30edf4383186e94378ee815fd))
* **mise:** update tool lefthook (2.1.14 → 2.1.15) ([#215](https://github.com/home-operations/yayamlls/issues/215)) ([8813966](https://github.com/home-operations/yayamlls/commit/88139667d8d9e6a0c669c19c9d452874b160619e))
* **mise:** update tool lefthook (2.1.15 → 2.1.16) ([#218](https://github.com/home-operations/yayamlls/issues/218)) ([cb4036e](https://github.com/home-operations/yayamlls/commit/cb4036e21e3ae623905faa9662b91b9f75b81002))
* **mise:** update tool lefthook (2.1.16 → 2.1.17) ([#226](https://github.com/home-operations/yayamlls/issues/226)) ([d0b60b4](https://github.com/home-operations/yayamlls/commit/d0b60b48b46afc3a80ba13b8c3b4a28a7269160a))
* **mise:** update tool lefthook (2.1.17 → 2.2.0) ([#228](https://github.com/home-operations/yayamlls/issues/228)) ([62d37d8](https://github.com/home-operations/yayamlls/commit/62d37d8f6f7ad8e7a92b50e7b847330101f6d50d))
* **mise:** update tool lefthook (2.2.1 → 2.2.2) ([#236](https://github.com/home-operations/yayamlls/issues/236)) ([db801cb](https://github.com/home-operations/yayamlls/commit/db801cb0032920ba1249181d9c775108174ece9a))
* **mise:** update tool oxfmt (0.70.0 → 0.71.0) ([#213](https://github.com/home-operations/yayamlls/issues/213)) ([cb07000](https://github.com/home-operations/yayamlls/commit/cb07000e23e8eb8594dc0f20d219dab642c4793c))
* **mise:** update tool oxfmt (0.71.0 → 0.72.0) ([#229](https://github.com/home-operations/yayamlls/issues/229)) ([18cd48e](https://github.com/home-operations/yayamlls/commit/18cd48eb73643335e1eaacf44c9f455695ae84a0))
* **mise:** update tool oxfmt (0.72.0 → 0.73.0) ([#238](https://github.com/home-operations/yayamlls/issues/238)) ([8dffa60](https://github.com/home-operations/yayamlls/commit/8dffa60dff726102482d27b1635488ef7f032b30))
* **mise:** update tool oxfmt (0.73.0 → 0.74.0) ([#245](https://github.com/home-operations/yayamlls/issues/245)) ([068de69](https://github.com/home-operations/yayamlls/commit/068de690ae210f93ed0dc39dfa91bc1f5f2d5d4e))
* **mise:** update tool oxfmt (0.74.0 → 0.75.0) ([#254](https://github.com/home-operations/yayamlls/issues/254)) ([1acff99](https://github.com/home-operations/yayamlls/commit/1acff99d6635e66ea64eb571eb3d1bfdf8c210f4))
* **mise:** update tool zizmor (1.30.1 → 1.31.1) ([#239](https://github.com/home-operations/yayamlls/issues/239)) ([d863465](https://github.com/home-operations/yayamlls/commit/d8634653f6b73e3c238cdb2adbc42cdb2190c0fe))
* **mise:** upgrade lockfile to format revision 3 ([4b42997](https://github.com/home-operations/yayamlls/commit/4b42997edbbfa1d7e70719859a456f0be193880d))
* **npm:** update dependency vscode (1.143.1 → 1.144.0) ([#259](https://github.com/home-operations/yayamlls/issues/259)) ([c39933c](https://github.com/home-operations/yayamlls/commit/c39933c012eedf4f2546b098860293819ff25469))
* **oxfmt:** ignore mise lock sidecars ([cbccc62](https://github.com/home-operations/yayamlls/commit/cbccc62a39da6b8d609aa398fff6b281157678f0))
* **renovate:** extend the org preset from home-operations/.github ([9aa6b96](https://github.com/home-operations/yayamlls/commit/9aa6b96a29c0ca3ef93d39741b55181463daebe1))

## [0.3.2](https://github.com/home-operations/yayamlls/compare/0.3.1...0.3.2) (2026-09-25)


### Features

* **npm:** update dependency @types/node (24.13.6 → 24.19.0) ([#209](https://github.com/home-operations/yayamlls/issues/209)) ([f7db3a8](https://github.com/home-operations/yayamlls/commit/f7db3a8c9204014ecb592cd16648e4161f21ed3a))
* **npm:** update dependency vscode (1.138.0 → 1.139.0) ([#203](https://github.com/home-operations/yayamlls/issues/203)) ([6d876b5](https://github.com/home-operations/yayamlls/commit/6d876b51ae4457cb9c4b85687faf4f7928b75a56))


### Bug Fixes

* **npm:** update dependency vscode (1.139.0 → 1.139.1) ([#207](https://github.com/home-operations/yayamlls/issues/207)) ([1e23380](https://github.com/home-operations/yayamlls/commit/1e233803c4545228d1f08f5bace6ae25de8ea4db))
* **npm:** update dependency vscode-languageclient (10.1.1 → 10.1.2) ([#208](https://github.com/home-operations/yayamlls/issues/208)) ([0d66011](https://github.com/home-operations/yayamlls/commit/0d660119406e195d96ba16dd5398ca1a2d8f82b7))


### Miscellaneous Chores

* **mise:** update tool oxfmt (0.68.0 → 0.70.0) ([#205](https://github.com/home-operations/yayamlls/issues/205)) ([b5d73f0](https://github.com/home-operations/yayamlls/commit/b5d73f02d606816b614958ce670b1f651e028145))
* **mise:** update tool oxfmt (0.69.0 → 0.70.0) ([#206](https://github.com/home-operations/yayamlls/issues/206)) ([7e532cd](https://github.com/home-operations/yayamlls/commit/7e532cd831d4ff9c2a67fe7c25b1fbbb4a060c48))

## [0.3.1](https://github.com/home-operations/yayamlls/compare/0.3.0...0.3.1) (2026-09-19)


### Features

* **go:** update module golang.org/x/text (v0.41.0 → v0.42.0) ([#189](https://github.com/home-operations/yayamlls/issues/189)) ([eee989a](https://github.com/home-operations/yayamlls/commit/eee989a9ec6b58a4b206386890f4b9c2bfb19127))
* **npm:** update dependency @types/vscode (1.137.0 → 1.138.0) ([#197](https://github.com/home-operations/yayamlls/issues/197)) ([afb32b2](https://github.com/home-operations/yayamlls/commit/afb32b2066c4e7d931b72992da6bd9a373f4eca4))
* **npm:** update dependency vscode (1.135.0 → 1.136.0) ([#183](https://github.com/home-operations/yayamlls/issues/183)) ([f39e95f](https://github.com/home-operations/yayamlls/commit/f39e95fbf4b5a6c539786d507c8294e9209fee54))
* **npm:** update dependency vscode (1.136.2 → 1.137.0) ([#192](https://github.com/home-operations/yayamlls/issues/192)) ([bedf27d](https://github.com/home-operations/yayamlls/commit/bedf27d0941fabf7b9a5a5cf100e64a606888008))
* **npm:** update dependency vscode (1.137.0 → 1.138.0) ([#196](https://github.com/home-operations/yayamlls/issues/196)) ([6fa87fc](https://github.com/home-operations/yayamlls/commit/6fa87fcd208ef10b9ed9106dbace028f1504d48a))


### Bug Fixes

* **go:** update module github.com/home-operations/flate (v0.6.1 → v0.6.2) ([#180](https://github.com/home-operations/yayamlls/issues/180)) ([983f838](https://github.com/home-operations/yayamlls/commit/983f838619a92ff4556b191eed725a5b505df589))
* **go:** update module github.com/home-operations/flate (v0.6.2 → v0.6.5) ([#182](https://github.com/home-operations/yayamlls/issues/182)) ([b867e80](https://github.com/home-operations/yayamlls/commit/b867e80d85e77f841bcaa53b0c54c67e1a41b662))
* **npm:** update dependency @types/node (24.13.3 → 24.13.4) ([#191](https://github.com/home-operations/yayamlls/issues/191)) ([3c20891](https://github.com/home-operations/yayamlls/commit/3c208910bfd22cf5fb09d664a0eb5b097f496e84))
* **npm:** update dependency @types/node (24.13.4 → 24.13.5) ([#195](https://github.com/home-operations/yayamlls/issues/195)) ([6c087f9](https://github.com/home-operations/yayamlls/commit/6c087f98e4666d5929426d7ace0f8294330522c4))
* **npm:** update dependency @types/node (24.13.5 → 24.13.6) ([#202](https://github.com/home-operations/yayamlls/issues/202)) ([a0c9a0a](https://github.com/home-operations/yayamlls/commit/a0c9a0a2a8884189505dbb343398c08b3596d34e))
* **npm:** update dependency vscode (1.136.0 → 1.136.1) ([#185](https://github.com/home-operations/yayamlls/issues/185)) ([43bbe13](https://github.com/home-operations/yayamlls/commit/43bbe139a6d820bd3e5b714b643f2bcfbf3ab9df))
* **npm:** update dependency vscode (1.136.1 → 1.136.2) ([#188](https://github.com/home-operations/yayamlls/issues/188)) ([6930bab](https://github.com/home-operations/yayamlls/commit/6930babbb3c6e994f799460d4844ffd6d7a4d768))


### Continuous Integration

* **github-action:** Update action home-operations/.github/actions/workflow-lint (v1.0.3 → v1.0.4) ([#201](https://github.com/home-operations/yayamlls/issues/201)) ([e569195](https://github.com/home-operations/yayamlls/commit/e56919543442ba1e60c01c2fd91de1983c22a134))


### Miscellaneous Chores

* **github-action:** update action anchore/sbom-action (v0.24.1 → v0.24.2) ([#179](https://github.com/home-operations/yayamlls/issues/179)) ([cd1ae03](https://github.com/home-operations/yayamlls/commit/cd1ae034ff7b4fbfc1ac441a84b2ad58ab6a592e))
* **github-action:** update action ubuntu (24.04 → 26.04) ([#200](https://github.com/home-operations/yayamlls/issues/200)) ([1baa5db](https://github.com/home-operations/yayamlls/commit/1baa5db93a905cfb1638c672cb5634cd6ce020bb))
* **mise:** update tool go (1.27.0 → 1.27.1) ([#187](https://github.com/home-operations/yayamlls/issues/187)) ([720ed40](https://github.com/home-operations/yayamlls/commit/720ed4079f7c735b9addc610696c12b57155451e))
* **mise:** update tool go:golang.org/x/vuln/cmd/govulncheck (1.7.0 → v1.8.0) ([#190](https://github.com/home-operations/yayamlls/issues/190)) ([e717e82](https://github.com/home-operations/yayamlls/commit/e717e8283196ece6db422c6d0737cc923d9343e2))
* **mise:** update tool lefthook (2.1.12 → 2.1.14) ([#198](https://github.com/home-operations/yayamlls/issues/198)) ([9eb6614](https://github.com/home-operations/yayamlls/commit/9eb6614ab0ea0d10da86e0d07a530f9ab7476ad2))
* **mise:** update tool oxfmt (0.65.0 → 0.66.0) ([#186](https://github.com/home-operations/yayamlls/issues/186)) ([d9491e5](https://github.com/home-operations/yayamlls/commit/d9491e580ed82f08c50635acc7d5c50d4bfee466))
* **mise:** update tool oxfmt (0.66.0 → 0.67.0) ([#193](https://github.com/home-operations/yayamlls/issues/193)) ([d58085e](https://github.com/home-operations/yayamlls/commit/d58085e517f5bd0b0dae37c9ad29a0934616a4a1))
* **mise:** update tool oxfmt (0.67.0 → 0.68.0) ([#199](https://github.com/home-operations/yayamlls/issues/199)) ([ed8d28f](https://github.com/home-operations/yayamlls/commit/ed8d28fcf0cedf8ce56edd6e0cf123330d7f1925))
* **mise:** update tool zizmor (1.29.0 → 1.30.0) ([#184](https://github.com/home-operations/yayamlls/issues/184)) ([350b256](https://github.com/home-operations/yayamlls/commit/350b25692cfc980e7d7b0ab0151f164a4fa1bfb0))
* **mise:** update tool zizmor (1.30.0 → 1.30.1) ([#194](https://github.com/home-operations/yayamlls/issues/194)) ([0500520](https://github.com/home-operations/yayamlls/commit/05005203e1838dad4e46cea5df52bd0cfe58fb07))

## [0.3.0](https://github.com/home-operations/yayamlls/compare/0.2.0...0.3.0) (2026-08-31)


### ⚠ BREAKING CHANGES

* **go:** Update module github.com/home-operations/flate (v0.4.14 → v0.5.0) ([#151](https://github.com/home-operations/yayamlls/issues/151))
* **npm:** Update dependency typescript (6.0.3 → 7.0.2) ([#101](https://github.com/home-operations/yayamlls/issues/101))

### Features

* **go:** Update module github.com/home-operations/flate (v0.4.14 → v0.5.0) ([#151](https://github.com/home-operations/yayamlls/issues/151)) ([c31bf1f](https://github.com/home-operations/yayamlls/commit/c31bf1f06ee00ae5a0b63114528e16ee3cbe67bb))
* **go:** update module github.com/home-operations/flate (v0.5.1 → v0.6.1) ([#164](https://github.com/home-operations/yayamlls/issues/164)) ([e55753e](https://github.com/home-operations/yayamlls/commit/e55753eb8c3f05481bcc0054afab0193300e0673))
* **go:** update module golang.org/x/text (v0.40.0 → v0.41.0) ([#152](https://github.com/home-operations/yayamlls/issues/152)) ([d370380](https://github.com/home-operations/yayamlls/commit/d37038035c17fb4ec66b7ac50d103515f631e9d2))
* **npm:** Update dependency typescript (6.0.3 → 7.0.2) ([#101](https://github.com/home-operations/yayamlls/issues/101)) ([82a371a](https://github.com/home-operations/yayamlls/commit/82a371a2525a8686a9a20974cdb306288b5a8b64))
* **npm:** update dependency vscode (1.129.1 → 1.132.0) ([#115](https://github.com/home-operations/yayamlls/issues/115)) ([25e382f](https://github.com/home-operations/yayamlls/commit/25e382fd99942ff04948b084c66f416f2a13e489))
* **npm:** update dependency vscode (1.132.0 → 1.133.0) ([#153](https://github.com/home-operations/yayamlls/issues/153)) ([56900d7](https://github.com/home-operations/yayamlls/commit/56900d786702af0f9a236af65f2946ad8c909a30))
* **npm:** update dependency vscode (1.133.0 → 1.134.0) ([#161](https://github.com/home-operations/yayamlls/issues/161)) ([ce32aa2](https://github.com/home-operations/yayamlls/commit/ce32aa2887a323324a7cf73b8453127a641f9043))
* **npm:** update dependency vscode (1.134.0 → 1.135.0) ([#168](https://github.com/home-operations/yayamlls/issues/168)) ([9598cd2](https://github.com/home-operations/yayamlls/commit/9598cd2e6c109cfd154d200f28f787c8187182da))
* **schema:** parse nested expressions in k8s url templates ([#169](https://github.com/home-operations/yayamlls/issues/169)) ([258d3d8](https://github.com/home-operations/yayamlls/commit/258d3d828deb88e564c4c49eed8b41f839c48a73))


### Bug Fixes

* drop UPX compression, packed binaries segfault (upx/upx[#18902](https://github.com/home-operations/yayamlls/issues/18902)) ([#170](https://github.com/home-operations/yayamlls/issues/170)) ([0f30a40](https://github.com/home-operations/yayamlls/commit/0f30a40676a4faf12a36c19b7a570d366e6cbcaf))
* **go:** update module github.com/home-operations/flate (v0.4.12 → v0.4.14) ([#148](https://github.com/home-operations/yayamlls/issues/148)) ([81e8d24](https://github.com/home-operations/yayamlls/commit/81e8d2499dfc7b14da3545a8eeee93186555b62c))
* **go:** update module github.com/home-operations/flate (v0.5.0 → v0.5.1) ([#162](https://github.com/home-operations/yayamlls/issues/162)) ([5837649](https://github.com/home-operations/yayamlls/commit/58376496a7c3c133b153b6c6b8af5ff8342afd9a))
* **go:** update module github.com/santhosh-tekuri/jsonschema/v6 (v6.0.2 → v6.0.3) ([#146](https://github.com/home-operations/yayamlls/issues/146)) ([8b41bd8](https://github.com/home-operations/yayamlls/commit/8b41bd826b93f74ad8e3bd70421aaf32183b1d55))
* **npm:** update dependency vscode-languageclient (10.1.0 → 10.1.1) ([#173](https://github.com/home-operations/yayamlls/issues/173)) ([51fc016](https://github.com/home-operations/yayamlls/commit/51fc0161c1d1f5eb31760bebb6c51e861a6b0629))


### Documentation

* **agents:** derive Go version from go.mod ([72ec68c](https://github.com/home-operations/yayamlls/commit/72ec68c381486f8ec2ff184151efa214e584d579))
* describe the pinned go directive policy ([#158](https://github.com/home-operations/yayamlls/issues/158)) ([798e581](https://github.com/home-operations/yayamlls/commit/798e5815a8155d02c0d7c5ab8b18e5c5c7b71d34))


### Tests

* **lsp:** make the multi-doc test pass without network access ([#178](https://github.com/home-operations/yayamlls/issues/178)) ([edb803b](https://github.com/home-operations/yayamlls/commit/edb803b456910ec24527ef4de4c1e841d419569c))


### Continuous Integration

* **github-action:** Update action docker/github-builder (v1.15.0 → v1.16.0) ([#149](https://github.com/home-operations/yayamlls/issues/149)) ([ade16d6](https://github.com/home-operations/yayamlls/commit/ade16d6aeffb4976fd1285f65edbb3acd0a4af80))
* **github-action:** Update action jdx/mise-action (v4.2.3 → v4.2.4) ([#144](https://github.com/home-operations/yayamlls/issues/144)) ([1acd8eb](https://github.com/home-operations/yayamlls/commit/1acd8eb1bcb3787850604bda71987f9ba42bde10))


### Miscellaneous Chores

* **github-action:** update action anchore/sbom-action (v0.24.0 → v0.24.1) ([#174](https://github.com/home-operations/yayamlls/issues/174)) ([14b684a](https://github.com/home-operations/yayamlls/commit/14b684a5ff72ce5689d973006a7b97c04f23579d))
* **github-action:** update action docker/github-builder (v1.16.0 → v1.17.0) ([#167](https://github.com/home-operations/yayamlls/issues/167)) ([7f42fbf](https://github.com/home-operations/yayamlls/commit/7f42fbf87af39ae655b906dc9b8a4f6bf1487a07))
* **github-action:** update action jdx/mise-action (v4.2.4 → v4.2.5) ([#157](https://github.com/home-operations/yayamlls/issues/157)) ([8db6cd5](https://github.com/home-operations/yayamlls/commit/8db6cd54a192bcf49c1a8353e369f91d684bf659))
* **github-action:** update action jdx/mise-action (v4.2.5 → v4.3.0) ([#172](https://github.com/home-operations/yayamlls/issues/172)) ([9a61ddc](https://github.com/home-operations/yayamlls/commit/9a61ddc8c1c42fa9c7844f9853ac07866cacdc05))
* **go:** bump toolchain and go directive to 1.27 ([#177](https://github.com/home-operations/yayamlls/issues/177)) ([106b71c](https://github.com/home-operations/yayamlls/commit/106b71c467bec38be2fbc2c0714cbdf4029384b1))
* **mise:** update mise tools ([#166](https://github.com/home-operations/yayamlls/issues/166)) ([d80926c](https://github.com/home-operations/yayamlls/commit/d80926c1ce90c6bfe032a8d0db24eaf74d9e1ba4))
* **mise:** update tool go (1.26.5 → 1.26.6) ([#160](https://github.com/home-operations/yayamlls/issues/160)) ([a2297e9](https://github.com/home-operations/yayamlls/commit/a2297e9cee743f301b6df075f769e28ba7b42732))
* **mise:** update tool go:golang.org/x/vuln/cmd/govulncheck (1.6.0 → v1.7.0) ([#156](https://github.com/home-operations/yayamlls/issues/156)) ([c15e73a](https://github.com/home-operations/yayamlls/commit/c15e73a4ea9d8e71894e83bd08a5528565c98250))
* **mise:** update tool golangci-lint (2.13.1 → 2.13.2) ([#175](https://github.com/home-operations/yayamlls/issues/175)) ([376e202](https://github.com/home-operations/yayamlls/commit/376e20205ba0471025b09d30bf57eeb6336cc210))
* **mise:** update tool lefthook (2.1.11 → 2.1.12) ([#176](https://github.com/home-operations/yayamlls/issues/176)) ([50b2ee2](https://github.com/home-operations/yayamlls/commit/50b2ee26b5a924badc0f380cc6baab4c7ecf4404))
* **mise:** Update tool oxfmt (0.61.0 → 0.62.0) ([#147](https://github.com/home-operations/yayamlls/issues/147)) ([d51bf56](https://github.com/home-operations/yayamlls/commit/d51bf562af34063b0d828d41be201b2e3b82a23e))
* **mise:** update tool oxfmt (0.62.0 → 0.63.0) ([#154](https://github.com/home-operations/yayamlls/issues/154)) ([226b19c](https://github.com/home-operations/yayamlls/commit/226b19c08efbc9910fc835ce78d2581484470e4f))
* **mise:** update tool oxfmt (0.63.0 → 0.64.0) ([#163](https://github.com/home-operations/yayamlls/issues/163)) ([0096f26](https://github.com/home-operations/yayamlls/commit/0096f2698bae78caf493ccd80c59038ef59d9654))
* **mise:** update tool oxfmt (0.64.0 → 0.65.0) ([#171](https://github.com/home-operations/yayamlls/issues/171)) ([4f3bc9c](https://github.com/home-operations/yayamlls/commit/4f3bc9caab7c9e90fe9d40146aa8966c72052b97))

## [0.2.0](https://github.com/home-operations/yayamlls/compare/0.1.15...0.2.0) (2026-08-04)


### ⚠ BREAKING CHANGES

* add case operators for k8s url formatting ([#142](https://github.com/home-operations/yayamlls/issues/142))

### Features

* add case operators for k8s url formatting ([#142](https://github.com/home-operations/yayamlls/issues/142)) ([72c3707](https://github.com/home-operations/yayamlls/commit/72c3707777efcfff891c3d06552dd0dbe024a781))

## [0.1.15](https://github.com/home-operations/yayamlls/compare/0.1.14...0.1.15) (2026-08-03)


### Features

* add parameter expressions for k8s url formatting ([#141](https://github.com/home-operations/yayamlls/issues/141)) ([2da9490](https://github.com/home-operations/yayamlls/commit/2da9490d56ae16e91e3ef2ee4a4241200b89d6a4))
* **deps:** update dependency vscode (1.128.0 → 1.129.1) ([#105](https://github.com/home-operations/yayamlls/issues/105)) ([dab05bf](https://github.com/home-operations/yayamlls/commit/dab05bf067fd0deeb4cf5d8add3a5f7de34c6864))


### Bug Fixes

* **ci:** fail the merge gate on cancelled jobs, and key the lint cache on the toolchain ([#127](https://github.com/home-operations/yayamlls/issues/127)) ([e3bcf66](https://github.com/home-operations/yayamlls/commit/e3bcf6609e0a9f572a174cbc8b08969f5f6a0e69))
* **deps:** update module github.com/home-operations/flate (v0.4.10 → v0.4.12) ([#111](https://github.com/home-operations/yayamlls/issues/111)) ([30f8362](https://github.com/home-operations/yayamlls/commit/30f8362d18ca90df5dad672d63b01b6d9023bdf2))
* **go:** update module go (1.26.4 → 1.26.5) ([#139](https://github.com/home-operations/yayamlls/issues/139)) ([b14ca0a](https://github.com/home-operations/yayamlls/commit/b14ca0a0ac68de238725e9c744a3331b0c4a3e7a))
* **vscode:** avoid default settings shadowing .yayamlls.yaml settings ([#128](https://github.com/home-operations/yayamlls/issues/128)) ([5ee44d8](https://github.com/home-operations/yayamlls/commit/5ee44d823f78cae8d1629bcd5d8a3f36f2a10453))


### Documentation

* add AGENTS.md with Go conventions ([#133](https://github.com/home-operations/yayamlls/issues/133)) ([e34c1cb](https://github.com/home-operations/yayamlls/commit/e34c1cb95ea2638cea0fa1e6093f0ae63dfd60a5))


### Styles

* indent markdown at 2 to match embedded yaml ([#112](https://github.com/home-operations/yayamlls/issues/112)) ([057f150](https://github.com/home-operations/yayamlls/commit/057f15023dab205566f7549812fba7843f58db59))


### Build System

* **mise:** add actionlint and refresh the lockfile ([#119](https://github.com/home-operations/yayamlls/issues/119)) ([7fda620](https://github.com/home-operations/yayamlls/commit/7fda62097f920056b9d0485fc3cccd41c54d8790))


### Continuous Integration

* gate pull requests on Build Success and share goreleaser via workflow_call ([#118](https://github.com/home-operations/yayamlls/issues/118)) ([62a9231](https://github.com/home-operations/yayamlls/commit/62a923124a8a4c4fca262dc9d93fc7567e6437eb))
* **github-action:** Update action actions/checkout (v7.0.0 → v7.0.1) ([43474cd](https://github.com/home-operations/yayamlls/commit/43474cdf9ee1f799b320249d0fb73459e9bffb86))
* **github-action:** Update action actions/stale (v10.4.0 → v11.0.0) ([#129](https://github.com/home-operations/yayamlls/issues/129)) ([8bbc2d8](https://github.com/home-operations/yayamlls/commit/8bbc2d8383846a55494eb05b352d6ff67dd8aacc))
* **github-action:** Update action docker/github-builder (v1.13.0 → v1.14.0) ([496a4c3](https://github.com/home-operations/yayamlls/commit/496a4c37c0bc8df10fd2d13d7caedc1c64d5dc4a))
* **github-action:** Update action docker/github-builder (v1.14.0 → v1.15.0) ([#126](https://github.com/home-operations/yayamlls/issues/126)) ([93f7f69](https://github.com/home-operations/yayamlls/commit/93f7f6906954df173fbd7b49b3a3755d95648c23))
* **github-action:** Update action home-operations/.github/actions/workflow-lint (v1.0.2 → v1.0.3) ([#138](https://github.com/home-operations/yayamlls/issues/138)) ([1accef4](https://github.com/home-operations/yayamlls/commit/1accef4bfff7f7e06388fef9f5d00774a06d53ce))
* **github-action:** Update action jdx/mise-action (v4.2.0 → v4.2.1) ([3888031](https://github.com/home-operations/yayamlls/commit/388803182f55a5794ea5839db381ab74b049a00d))
* **github-action:** Update action jdx/mise-action (v4.2.1 → v4.2.2) ([#122](https://github.com/home-operations/yayamlls/issues/122)) ([7def6cc](https://github.com/home-operations/yayamlls/commit/7def6cc501a682d2dc604cc8bc387c553ebf4f37))
* **github-action:** Update action jdx/mise-action (v4.2.2 → v4.2.3) ([#124](https://github.com/home-operations/yayamlls/issues/124)) ([be9552c](https://github.com/home-operations/yayamlls/commit/be9552cf3f731335b04bab1261d39506b7e044fd))
* ignore github-env for the installer action ([#121](https://github.com/home-operations/yayamlls/issues/121)) ([0ffc483](https://github.com/home-operations/yayamlls/commit/0ffc4833b645a6df8ecd43d135fcf35894d190e4))
* lint workflows with the shared composite action ([#120](https://github.com/home-operations/yayamlls/issues/120)) ([d8d6aa7](https://github.com/home-operations/yayamlls/commit/d8d6aa75503b799119415fca387e09b6c5bb1a8b))
* **renovate:** reactive dashboard + config runs in one workflow ([#116](https://github.com/home-operations/yayamlls/issues/116)) ([360be97](https://github.com/home-operations/yayamlls/commit/360be97258c9413b28d8b5da13b08b9a6ec4028b))
* skip release-please churn and stop cancelling main runs ([#109](https://github.com/home-operations/yayamlls/issues/109)) ([96f9a64](https://github.com/home-operations/yayamlls/commit/96f9a64ff847f20ee702434563d331bb33f0b054))
* skip release-please version-bump PRs in checks ([#117](https://github.com/home-operations/yayamlls/issues/117)) ([949c735](https://github.com/home-operations/yayamlls/commit/949c735a387cc0e6e36210e2fe2450a8255c3b0c))
* update workflow-lint and use self-repository syntax ([#135](https://github.com/home-operations/yayamlls/issues/135)) ([85d2da6](https://github.com/home-operations/yayamlls/commit/85d2da6d624ec0ebdaf6f328244f730e05139517))
* wire govulncheck into mise and CI ([#137](https://github.com/home-operations/yayamlls/issues/137)) ([f1fb30c](https://github.com/home-operations/yayamlls/commit/f1fb30c2a0af23a6fdaa57e1220e0233f214b9dc))


### Miscellaneous Chores

* **mise:** prune lockfile to used platforms ([#136](https://github.com/home-operations/yayamlls/issues/136)) ([8288de5](https://github.com/home-operations/yayamlls/commit/8288de5823099b95e23c004b3445bd103c27ed40))
* **mise:** Update tool oxfmt (0.59.0 → 0.60.0) ([#114](https://github.com/home-operations/yayamlls/issues/114)) ([c9515af](https://github.com/home-operations/yayamlls/commit/c9515afbef3cbcce9541070484512ca3ef18d4b7))
* **mise:** Update tool oxfmt (0.60.0 → 0.61.0) ([#123](https://github.com/home-operations/yayamlls/issues/123)) ([1b0dd47](https://github.com/home-operations/yayamlls/commit/1b0dd47c442a1003d76da5cfb63c7cd5ade84939))
* **mise:** Update tool zizmor (1.27.0 → 1.28.0) ([#113](https://github.com/home-operations/yayamlls/issues/113)) ([6e53dd4](https://github.com/home-operations/yayamlls/commit/6e53dd41ab5fea231b69848514b2823ee5454765))
* **mise:** Update tool zizmor (1.28.0 → 1.29.0) ([#134](https://github.com/home-operations/yayamlls/issues/134)) ([85942ec](https://github.com/home-operations/yayamlls/commit/85942ec39edec86b2c3d2fdc6821e4b46f581c1a))
* **npm:** lock file maintenance dependency (npm) ([#130](https://github.com/home-operations/yayamlls/issues/130)) ([582dc17](https://github.com/home-operations/yayamlls/commit/582dc173cdcc709b9640d829c2b5fc4d204c2798))
* **release-please:** standardize the release pull request title pattern ([#132](https://github.com/home-operations/yayamlls/issues/132)) ([01deadd](https://github.com/home-operations/yayamlls/commit/01deadd43ddda515b3932ba3d34c25de672814f3))
* **rust:** lock file maintenance crate (cargo) ([#131](https://github.com/home-operations/yayamlls/issues/131)) ([4ee8fed](https://github.com/home-operations/yayamlls/commit/4ee8fed180c87ebbf6e267ed607d93a618978fbc))
* standardize release-please changelog sections ([#125](https://github.com/home-operations/yayamlls/issues/125)) ([4fa6f24](https://github.com/home-operations/yayamlls/commit/4fa6f24ea7af4c6e5c7ab49453843a7fe655347d))

## [0.1.14](https://github.com/home-operations/yayamlls/compare/0.1.13...0.1.14) (2026-07-15)


### Bug Fixes

* **lsp:** rework folding range logic ([#107](https://github.com/home-operations/yayamlls/issues/107)) ([decb1ba](https://github.com/home-operations/yayamlls/commit/decb1baaf412d39671e6e91e379fc3ea9d630e71))

## [0.1.13](https://github.com/home-operations/yayamlls/compare/0.1.12...0.1.13) (2026-07-13)


### Features

* **deps:** update dependency vscode (1.127.0 → 1.128.0) ([#97](https://github.com/home-operations/yayamlls/issues/97)) ([7cfc2f6](https://github.com/home-operations/yayamlls/commit/7cfc2f62d4e8ced05d84deb46e3342e6bacccd4b))
* **deps:** update module golang.org/x/text (v0.38.0 → v0.39.0) ([#92](https://github.com/home-operations/yayamlls/issues/92)) ([f50eb81](https://github.com/home-operations/yayamlls/commit/f50eb8176a3b06455bf2d939ed10ebe16dce2d59))
* **deps:** update module golang.org/x/text (v0.39.0 → v0.40.0) ([#100](https://github.com/home-operations/yayamlls/issues/100)) ([8e45d6a](https://github.com/home-operations/yayamlls/commit/8e45d6a127d64dd767aa9a871c00b598a66aabe6))


### Bug Fixes

* correctly pass ast when cursor is past mapping key ([cba5fc2](https://github.com/home-operations/yayamlls/commit/cba5fc21478d5797312d8c0e7b8e9212f34add3f))
* **deps:** update dependency @types/node (24.13.2 → 24.13.3) ([#96](https://github.com/home-operations/yayamlls/issues/96)) ([e32801d](https://github.com/home-operations/yayamlls/commit/e32801d03eca4113ff275ae1fb92ee3370ab693a))


### Documentation

* credit GoReleaser Pro in the README ([#94](https://github.com/home-operations/yayamlls/issues/94)) ([ce8facb](https://github.com/home-operations/yayamlls/commit/ce8facb6d68d6d080ed91a1ef506f99abe25622d))

## [0.1.12](https://github.com/home-operations/yayamlls/compare/0.1.11...0.1.12) (2026-07-04)


### Features

* **ci:** goreleaser Pro — split/merge release matrix + versioned casks ([#91](https://github.com/home-operations/yayamlls/issues/91)) ([9e55d96](https://github.com/home-operations/yayamlls/commit/9e55d96912367c5271acec759878551828b3d64d))
* **deps:** update dependency vscode (1.126.0 → 1.127.0) ([#89](https://github.com/home-operations/yayamlls/issues/89)) ([cbce5fd](https://github.com/home-operations/yayamlls/commit/cbce5fd3e7c113ef9026653111dc0b9d83bac278))
* **deps:** update dependency vscode-languageclient (10.0.1 → 10.1.0) ([#90](https://github.com/home-operations/yayamlls/issues/90)) ([4a30e7f](https://github.com/home-operations/yayamlls/commit/4a30e7f714b8683a047e7c233a812688782d67a5))


### Bug Fixes

* **deps:** update dependency @types/node (24.13.2 → 24.13.2) ([#39](https://github.com/home-operations/yayamlls/issues/39)) ([97cd60b](https://github.com/home-operations/yayamlls/commit/97cd60b28dd71c1fbb1bcca5e87940a81de615d2))
* **deps:** update module github.com/home-operations/flate (v0.4.9 → v0.4.10) ([#83](https://github.com/home-operations/yayamlls/issues/83)) ([45b3659](https://github.com/home-operations/yayamlls/commit/45b3659fd46d1ab750f6c0ac7385b5f173189c76))

## [0.1.11](https://github.com/home-operations/yayamlls/compare/0.1.10...0.1.11) (2026-06-26)


### Features

* **deps:** update dependency vscode (1.125.0 → 1.126.0) ([#81](https://github.com/home-operations/yayamlls/issues/81)) ([fd6faa8](https://github.com/home-operations/yayamlls/commit/fd6faa8db2213453c82abc837dde8affb3a6eb9c))


### Bug Fixes

* **deps:** update dependency vscode-languageclient (10.0.0 → 10.0.1) ([#79](https://github.com/home-operations/yayamlls/issues/79)) ([cb158b8](https://github.com/home-operations/yayamlls/commit/cb158b85da99da5f48eb4b1821c8f9bb881ed1bb))

## [0.1.10](https://github.com/home-operations/yayamlls/compare/0.1.9...0.1.10) (2026-06-21)


### Bug Fixes

* **deps:** update dependency typescript (6.0.3 → 6.0.3) ([#40](https://github.com/home-operations/yayamlls/issues/40)) ([1b13722](https://github.com/home-operations/yayamlls/commit/1b137226a6e038291f98fbd1c935dbdd0c04971a))
* **deps:** update module github.com/home-operations/flate (v0.4.7 → v0.4.9) ([#70](https://github.com/home-operations/yayamlls/issues/70)) ([addb447](https://github.com/home-operations/yayamlls/commit/addb44758373048e04e1ead29be05370ffaa5261))
* **diagnostics:** suppress strategic-merge-patch directive false positives ([e35e8d7](https://github.com/home-operations/yayamlls/commit/e35e8d791e85c825c289a2d2a044e48a7a5ed258))


### Code Refactoring

* **diagnostics:** validate post-merge projection of strategic-merge patches ([8828c6f](https://github.com/home-operations/yayamlls/commit/8828c6fe9b205d2d7c34e6d32a58f78d66f1f9d3))

## [0.1.9](https://github.com/home-operations/yayamlls/compare/0.1.8...0.1.9) (2026-06-19)


### Features

* **cli:** validate rendered Flux output with validate --render ([#75](https://github.com/home-operations/yayamlls/issues/75)) ([606cebd](https://github.com/home-operations/yayamlls/commit/606cebd120a08bd11b24c8b99eb1be49b9532f1e))
* **deps:** update dependency vscode (1.124.2 → 1.125.0) ([#71](https://github.com/home-operations/yayamlls/issues/71)) ([6745bcd](https://github.com/home-operations/yayamlls/commit/6745bcd6e54e0549c7cc9cb453554aa571609666))

## [0.1.8](https://github.com/home-operations/yayamlls/compare/0.1.7...0.1.8) (2026-06-15)


### Bug Fixes

* **diagnostics:** apply gofmt and De Morgan lint ([a5a3003](https://github.com/home-operations/yayamlls/commit/a5a30036392e373e2c0b14af75a726fded5257fb))


### Code Refactoring

* **diagnostics:** declarative noise pattern registry ([b0ad261](https://github.com/home-operations/yayamlls/commit/b0ad261efcf8c041a566da5536f7f581e5fe2c5e))

## [0.1.7](https://github.com/home-operations/yayamlls/compare/0.1.6...0.1.7) (2026-06-15)


### Bug Fixes

* **diagnostics:** accept numeric Kubernetes Quantity values ([41225f3](https://github.com/home-operations/yayamlls/commit/41225f3cd50d4f1cecbd8e2385ad4ea0758afea4))

## [0.1.6](https://github.com/home-operations/yayamlls/compare/0.1.5...0.1.6) (2026-06-15)


### Bug Fixes

* **diagnostics:** drop spurious "want null" leaves from nullable anyOf ([#65](https://github.com/home-operations/yayamlls/issues/65)) ([68ae49b](https://github.com/home-operations/yayamlls/commit/68ae49ba6dd608f436d7ec1d0c08f2c991f0b33a))

## [0.1.5](https://github.com/home-operations/yayamlls/compare/0.1.4...0.1.5) (2026-06-15)


### Bug Fixes

* **deps:** update module github.com/home-operations/flate (v0.4.6 → v0.4.7) ([#62](https://github.com/home-operations/yayamlls/issues/62)) ([0147e28](https://github.com/home-operations/yayamlls/commit/0147e28b26a6d9c6aa6218c6b0d2c4a82f157550))
* guard nil ctx, forward validate options, tolerate fingerprint wa… ([#60](https://github.com/home-operations/yayamlls/issues/60)) ([f27483d](https://github.com/home-operations/yayamlls/commit/f27483dd3b1668b9a9dc7b9d7239658ee6c746d2))
* **lint:** drop dead renderedBaselineFor, wrap WalkLeaves signature ([ddaee14](https://github.com/home-operations/yayamlls/commit/ddaee141dc85b767b805701c3ead04ac1241f3ab))
* **lsp:** CRLF and UTF-16 position-mapping correctness ([ec9be34](https://github.com/home-operations/yayamlls/commit/ec9be34f7710aeb4c0714168aa1d346dde85f69a))
* **lsp:** surface .yayamlls.yaml reload errors instead of wiping config ([0db24eb](https://github.com/home-operations/yayamlls/commit/0db24eb8e0625761a1435973cbf0a7087c57e29e))
* **render:** pipeline epoch atomicity, subprocess WaitDelay, broader watched files ([32a1a1b](https://github.com/home-operations/yayamlls/commit/32a1a1b18ee15b506e17d1f25e092a8577076d8b))
* **schema:** make matchSettings selection deterministic ([8f6397f](https://github.com/home-operations/yayamlls/commit/8f6397f3197fa0625ea06d3e60295b8b84f604dc))
* **security:** drop untrusted-workspace renderer commands; surface Configure errors ([6d388ad](https://github.com/home-operations/yayamlls/commit/6d388adf35f7b473cbb9fe6945d7172116062b72))
* **security:** harden schema URL loader ([c42ee6c](https://github.com/home-operations/yayamlls/commit/c42ee6cef6ccef13712c9c9aa523a7c7c95bc4c4))


### Code Refactoring

* dedup GVK/NodeRange/WalkLeaves, shallow DetectGVK, drop dead ParseForCursor ([1fb7d9a](https://github.com/home-operations/yayamlls/commit/1fb7d9a1692f3707aec220e1acfa75b7fdb14ba7))

## [0.1.4](https://github.com/home-operations/yayamlls/compare/0.1.3...0.1.4) (2026-06-14)


### Bug Fixes

* **deps:** update module github.com/home-operations/flate (v0.4.5 → v0.4.6) ([#58](https://github.com/home-operations/yayamlls/issues/58)) ([102b5bf](https://github.com/home-operations/yayamlls/commit/102b5bf74be733c61b1383c30bee7a8896c95595))
* **folding:** guard nil document body to prevent panic ([09b28ce](https://github.com/home-operations/yayamlls/commit/09b28cef7a4a4a82cc49cd49010385925913c754))

## [0.1.3](https://github.com/home-operations/yayamlls/compare/0.1.2...0.1.3) (2026-06-13)


### Bug Fixes

* **deps:** update dependency vscode (1.124.0 → 1.124.2) ([#56](https://github.com/home-operations/yayamlls/issues/56)) ([29265f0](https://github.com/home-operations/yayamlls/commit/29265f0fa95ca2edc4bc5f1c8a16963b14e11dbd))
* **deps:** update module github.com/home-operations/flate (v0.4.1 → v0.4.2) ([#50](https://github.com/home-operations/yayamlls/issues/50)) ([b40ec03](https://github.com/home-operations/yayamlls/commit/b40ec039bfb1b44452bbb2195674455dbe981dc6))
* **deps:** update module github.com/home-operations/flate (v0.4.2 → v0.4.4) ([#55](https://github.com/home-operations/yayamlls/issues/55)) ([fe1da96](https://github.com/home-operations/yayamlls/commit/fe1da96d0e6cce4d816ca656e4d9e9ac99f793ce))
* **deps:** update module github.com/home-operations/flate (v0.4.4 → v0.4.5) ([#57](https://github.com/home-operations/yayamlls/issues/57)) ([bf1fbd0](https://github.com/home-operations/yayamlls/commit/bf1fbd0e0190a2fe6a91d3694562d735b20a1b0c))
* **zed:** bump extension version to 0.1.2 and track it in release-please ([#54](https://github.com/home-operations/yayamlls/issues/54)) ([38e1a63](https://github.com/home-operations/yayamlls/commit/38e1a632b304ff923c0470ea60dda3ca340a6d9f))

## [0.1.2](https://github.com/home-operations/yayamlls/compare/0.1.1...0.1.2) (2026-06-11)


### Features

* **deps:** update dependency vscode (1.123.0 → 1.124.0) ([#47](https://github.com/home-operations/yayamlls/issues/47)) ([2d0d665](https://github.com/home-operations/yayamlls/commit/2d0d66520f07800da501639e18047be0155a84df))
* **deps:** update module github.com/home-operations/flate (v0.3.3 → v0.4.1) ([2543cfc](https://github.com/home-operations/yayamlls/commit/2543cfc08518ef64545765200c3c8eae9321e901))
* **render:** make the render deadline configurable via renderTimeoutMs ([b30f53e](https://github.com/home-operations/yayamlls/commit/b30f53ed082d670e83e5b803c9b7d6d0b1de653b))

## [0.1.1](https://github.com/home-operations/yayamlls/compare/0.1.0...0.1.1) (2026-06-08)


### Features

* **deps:** update dependency vscode (1.91.0 → 1.123.0) ([#41](https://github.com/home-operations/yayamlls/issues/41)) ([d1ac1db](https://github.com/home-operations/yayamlls/commit/d1ac1db78611635486ee4ea68dbf477e7a190071))


### Bug Fixes

* **deps:** update module github.com/home-operations/flate (v0.3.2 → v0.3.3) ([#42](https://github.com/home-operations/yayamlls/issues/42)) ([bce6740](https://github.com/home-operations/yayamlls/commit/bce6740e32de5f9f79c436073a74c2c572ef7139))

## [0.1.0](https://github.com/home-operations/yayamlls/compare/0.0.14...0.1.0) (2026-06-07)


### ⚠ BREAKING CHANGES

* **deps:** Update dependency vscode-languageclient (9.0.1 → 10.0.0) ([#33](https://github.com/home-operations/yayamlls/issues/33))

### Features

* **deps:** update dependency @types/node (24.12.4 → 24.13.1) ([#35](https://github.com/home-operations/yayamlls/issues/35)) ([89981c2](https://github.com/home-operations/yayamlls/commit/89981c22a92b797f3f26259bc6f48225e5c315a1))
* **deps:** Update dependency vscode-languageclient (9.0.1 → 10.0.0) ([#33](https://github.com/home-operations/yayamlls/issues/33)) ([07d8cb3](https://github.com/home-operations/yayamlls/commit/07d8cb301a9664eb23723ac6cb5d8293f4390111))
* embed flate as a library instead of shelling out to its binary ([6577e9c](https://github.com/home-operations/yayamlls/commit/6577e9c1a16513ae5d9f5631d57653ef0b091836))


### Miscellaneous Chores

* **deps:** lock file maintenance ([#36](https://github.com/home-operations/yayamlls/issues/36)) ([411fdab](https://github.com/home-operations/yayamlls/commit/411fdab60224bbf083196eb75d75a15c789cfcb2))
* Update release-please-config.json exclusions ([9d76d26](https://github.com/home-operations/yayamlls/commit/9d76d26365a44dd0250cdf4a56f25d2ec88da322))
* update rlspls workflow name ([b0d2242](https://github.com/home-operations/yayamlls/commit/b0d22422afd848dde72a05a3055a0b81684e8857))


### Code Refactoring

* consolidate duplicated helpers and expand test coverage ([35116b7](https://github.com/home-operations/yayamlls/commit/35116b7bf82d1b380fa1e0d71aff16d7890399a3))

## [0.0.14](https://github.com/home-operations/yayamlls/compare/0.0.13...0.0.14) (2026-06-04)


### Bug Fixes

* **flate:** scope builds by name from a Flux entry path and make render debounce configurable ([747bc05](https://github.com/home-operations/yayamlls/commit/747bc053f585c98c2f7225b8480adcd3ef4eae99))
* make node selection indentation aware ([#34](https://github.com/home-operations/yayamlls/issues/34)) ([cb5a536](https://github.com/home-operations/yayamlls/commit/cb5a5361e9a30b471ad870691f78bf26ad4dadf3))
* **schema:** merge $ref with sibling keywords ([47ed071](https://github.com/home-operations/yayamlls/commit/47ed071213f5320cbf916bb27d5aff666cc049cb))


### Miscellaneous Chores

* move mise to mise folder ([292b8f0](https://github.com/home-operations/yayamlls/commit/292b8f0a5eef079b7ee34ce96d07f142228fa7df))
* remove duplicate lh file ([2a63adb](https://github.com/home-operations/yayamlls/commit/2a63adb52712e9e3d0d33f71be760d4b2e385c39))

## [0.0.13](https://github.com/home-operations/yayamlls/compare/0.0.12...0.0.13) (2026-06-03)


### Features

* **deps:** update module golang.org/x/text (v0.29.0 → v0.37.0) ([#27](https://github.com/home-operations/yayamlls/issues/27)) ([6d3d58e](https://github.com/home-operations/yayamlls/commit/6d3d58e563dbeac6e343c9abc3d1fa7b5272fe37))

## [0.0.12](https://github.com/home-operations/yayamlls/compare/0.0.11...0.0.12) (2026-06-03)


### Features

* add gram installation guide ([09337ba](https://github.com/home-operations/yayamlls/commit/09337ba6fd91d05706c6263f9c05da20630f8cff))
* add kubernetes.enabled toggle for generic YAML mode ([11906e4](https://github.com/home-operations/yayamlls/commit/11906e43a3f44b6a4bbfd2e9ce4cc4e54aa299e5))
* **mise:** update tool oxfmt (0.52.0 → 0.53.0) ([e1728df](https://github.com/home-operations/yayamlls/commit/e1728df21ebf0ee04a7102309b72a8a0fa0584d8))
* **mise:** update tool oxfmt (0.52.0 → 0.53.0) ([ab27e22](https://github.com/home-operations/yayamlls/commit/ab27e22eb0a267af7408178805bcbf61dfc570d7))


### Bug Fixes

* **mise:** update tool go (1.26.3 → 1.26.4) ([60c667c](https://github.com/home-operations/yayamlls/commit/60c667c7c4d10bf3143f39de1cfa493269d8dad1))

## [0.0.11](https://github.com/home-operations/yayamlls/compare/0.0.10...0.0.11) (2026-06-01)


### Bug Fixes

* **zed:** set extension version to 0.0.10 ([edc395d](https://github.com/home-operations/yayamlls/commit/edc395db54346b256bbbd0250a39256704f98be8))


### Miscellaneous Chores

* **vscode:** add MIT license for VSCode extension ([58b4c5a](https://github.com/home-operations/yayamlls/commit/58b4c5a0d5a882ac2d6e5cd79227f74516eb59dd))
* **zed:** add workflow to keep Cargo.lock in sync and update for 0.0.10 ([603d0c0](https://github.com/home-operations/yayamlls/commit/603d0c0e3a0ba2d7f21594d5683d5cae58b337bc))

## [0.0.10](https://github.com/home-operations/yayamlls/compare/0.0.9...0.0.10) (2026-06-01)


### ⚠ BREAKING CHANGES

* **deps:** Update dependency typescript (5.9.3 → 6.0.3) ([#21](https://github.com/home-operations/yayamlls/issues/21))
* **deps:** Update module github.com/santhosh-tekuri/jsonschema/v5 (v5.3.1 → v6.0.2) ([#22](https://github.com/home-operations/yayamlls/issues/22))
* **github-release:** Update release node (20.20.2 → 24.16.0) ([#23](https://github.com/home-operations/yayamlls/issues/23))

### Features

* **deps:** Update dependency typescript (5.9.3 → 6.0.3) ([#21](https://github.com/home-operations/yayamlls/issues/21)) ([c0756cc](https://github.com/home-operations/yayamlls/commit/c0756ccd0c2bd64561689fbd43e8dceee0cb69eb))
* **deps:** update module github.com/goccy/go-yaml (v1.11.3 → v1.19.2) ([#20](https://github.com/home-operations/yayamlls/issues/20)) ([81d9fe3](https://github.com/home-operations/yayamlls/commit/81d9fe3ad430e5ae902519066ce99fa7161e13f1))
* **deps:** Update module github.com/santhosh-tekuri/jsonschema/v5 (v5.3.1 → v6.0.2) ([#22](https://github.com/home-operations/yayamlls/issues/22)) ([0c730df](https://github.com/home-operations/yayamlls/commit/0c730df25059686192a282d1bb63cfdd3307dbc6))
* flux substitution support ([e517f18](https://github.com/home-operations/yayamlls/commit/e517f187c02efdfd4b2f3e891a8092c6bd1299ab))
* **github-release:** Update release node (20.20.2 → 24.16.0) ([#23](https://github.com/home-operations/yayamlls/issues/23)) ([8ecf62c](https://github.com/home-operations/yayamlls/commit/8ecf62c8928c004fc767eaf24dcd46a91cc643b2))


### Bug Fixes

* **mise:** update tool lefthook (2.1.8 → 2.1.9) ([015a330](https://github.com/home-operations/yayamlls/commit/015a3305ce21206f0f4f0946d71297e8fc53c84d))

## [0.0.9](https://github.com/home-operations/yayamlls/compare/0.0.8...0.0.9) (2026-05-31)


### Features

* **lsp:** add quick-fix code action to suppress a diagnostic ([e7fe753](https://github.com/home-operations/yayamlls/commit/e7fe75360fdd993c42a36024aa86c4a8bcb4fe7e))
* **lsp:** advertise supported codeAction kinds ([62b2ef1](https://github.com/home-operations/yayamlls/commit/62b2ef13fbd21bf66d46f6bc145db7b4c0fa450b))
* **lsp:** open rendered output via window/showDocument ([e9fdec4](https://github.com/home-operations/yayamlls/commit/e9fdec41cef67f7932df817a10c2788f6af4b478))
* **lsp:** open rendered output via window/showDocument ([5d8f9e5](https://github.com/home-operations/yayamlls/commit/5d8f9e56648bf5cde119a3186031a53ea45a5d74))


### Miscellaneous Chores

* **docs:** update neovim lsp instructions for 0.11+ ([d966720](https://github.com/home-operations/yayamlls/commit/d966720b033a6c271030b3437002d614f1720b6d))
* **docs:** update neovim lsp instructions for 0.11+ ([a4657dd](https://github.com/home-operations/yayamlls/commit/a4657ddeb807a535e02b113624a6612ad1d17726))
* implement oxfmt ([4945553](https://github.com/home-operations/yayamlls/commit/494555369a94c495b8f46d856aa760caa2f10830))
* remove default draft-pull-request from release-please config ([66db1b0](https://github.com/home-operations/yayamlls/commit/66db1b062b09860afa98598f1e393e410d372846))

## [0.0.8](https://github.com/home-operations/yayamlls/compare/0.0.7...0.0.8) (2026-05-31)


### Bug Fixes

* **lsp:** don't block the message loop on schema fetches ([d35ba98](https://github.com/home-operations/yayamlls/commit/d35ba98d2fc88b54b0afdef3a345a9b07ea19b95))


### Documentation

* Explain new name in first line of readme ([b3c93ec](https://github.com/home-operations/yayamlls/commit/b3c93ecadb64a7a07c71b6a72e4a7542e23d793f))
* Explain new name in first line of readme ([f82cb5e](https://github.com/home-operations/yayamlls/commit/f82cb5ee20899cd7b185334238728166d7442024))

## [0.0.7](https://github.com/home-operations/yayamlls/compare/0.0.6...0.0.7) (2026-05-30)


### Features

* Ability to set flux repo root ([e7c7657](https://github.com/home-operations/yayamlls/commit/e7c7657d886fb5e3789ba8ecc72f196710d453e2))

## [0.0.6](https://github.com/home-operations/yamlls/compare/0.0.5...0.0.6) (2026-05-29)


### Features

* add validate command ([866f1ea](https://github.com/home-operations/yamlls/commit/866f1eab4b8ff7ee9846e6c15a3210de4001a25e))


### Performance Improvements

* improve multidoc speed ([ea82273](https://github.com/home-operations/yamlls/commit/ea82273abaa16ff8b63c0d962f63da57f4df594b))
* parallelize validation ([ef6d054](https://github.com/home-operations/yamlls/commit/ef6d0544dbe20d1c1da064fced85bfe13e94151c))


### Miscellaneous Chores

* fix lint ([a5f8d07](https://github.com/home-operations/yamlls/commit/a5f8d07587d7eb665161e7803e520433cf705875))

## [0.0.5](https://github.com/home-operations/yamlls/compare/0.0.4...0.0.5) (2026-05-29)


### Features

* handle cancelRequest ([6f4ccc7](https://github.com/home-operations/yamlls/commit/6f4ccc7418289b6eafd55eafe1d44a37420b0283))


### Bug Fixes

* **config:** carry kubernetes settings through Merge ([0709a67](https://github.com/home-operations/yamlls/commit/0709a6782c2918b23bd713abb653c0b4a442a4d6))
* **diagnostics:** anchor YAML parse errors at their reported position ([98148d0](https://github.com/home-operations/yamlls/commit/98148d09cce3570f84a428ab763d442bee8875da))
* **document:** count UTF-16 code units when applying incremental edits ([91c5074](https://github.com/home-operations/yamlls/commit/91c5074dbc27a94854d21ca30edddfa054e45068))
* **document:** replace documents instead of mutating to avoid a render-goroutine data race ([9ff0002](https://github.com/home-operations/yamlls/commit/9ff00027260db33daf114c492c0c7e92ac56a2e0))
* **flate:** guard binary resolution with the mutex to remove a data race ([1c90dad](https://github.com/home-operations/yamlls/commit/1c90dadc2de3be80402d07922a85a1a84872398c))
* **lsp:** emit diagnostic and symbol ranges in UTF-16 columns ([33ebed3](https://github.com/home-operations/yamlls/commit/33ebed37d47eb57b2563e26e076403460bd421b8))
* **lsp:** publish empty diagnostics array so clients clear stale entries ([96fd32f](https://github.com/home-operations/yamlls/commit/96fd32f08134c1661b9209cf2d6b508c87788036))
* **lsp:** track workspace and override settings layers so a folder change preserves client config ([702fde9](https://github.com/home-operations/yamlls/commit/702fde973b5f5d48f7b8e8b9f0f1e76d5ea1dace))
* **render:** bound the render cache per-URI and evict it on document close ([7520dfa](https://github.com/home-operations/yamlls/commit/7520dfaf5d5867fb5c9b9e0ac2dbfecd67886a72))
* **render:** cancel the render context when the debounced render finishes ([87aa49a](https://github.com/home-operations/yamlls/commit/87aa49a561cb58e0f7705e690aaf737f2df156ad))
* **render:** drop superseded renders so stale results can't overwrite fresh diagnostics ([72591c7](https://github.com/home-operations/yamlls/commit/72591c7235d1ceaf19c39c2e1915b8672af81370))
* **render:** require a group boundary in MatchesKind to avoid over-matching ([953ec5b](https://github.com/home-operations/yamlls/commit/953ec5b349ddbed861fa1cc5e9be9897cbf5ccbe))
* **render:** stay silent when the flate binary is not installed ([cce2192](https://github.com/home-operations/yamlls/commit/cce21929a73303fd8e205106cb0f610ea0e2b05d))
* **schema:** bound schema fetches and release the store lock during compile ([49b55a0](https://github.com/home-operations/yamlls/commit/49b55a0982958989da52700a3d577f4025757adf))
* **schema:** load the schema catalog in the background instead of on the request path ([555ae2c](https://github.com/home-operations/yamlls/commit/555ae2c6619a7399351bc29ce5672d94dbd340d4))
* **schema:** lowercase {kind} and {version} placeholders per the documented contract ([ad2bf22](https://github.com/home-operations/yamlls/commit/ad2bf22c5fdd7ed6dbe096958ac524fdab9c8600))
* **schema:** resolve patternProperties and recursive/dynamic refs during traversal ([e4ea274](https://github.com/home-operations/yamlls/commit/e4ea27432effa4764f06138fd288d27a5c0350c2))
* **uri:** convert Windows file URIs and drive paths correctly ([a4b3be4](https://github.com/home-operations/yamlls/commit/a4b3be446643909969b17aba1e1971f0a0139ca6))
* **yamlast:** build valid JSON pointers from goccy paths with quoted or slashed keys ([af2bdbc](https://github.com/home-operations/yamlls/commit/af2bdbcc13c1beadf496bb257d7000967248ff14))
* **yamlast:** map cursor positions in UTF-16 and clamp past-end-of-line offsets ([624d44a](https://github.com/home-operations/yamlls/commit/624d44afc5c4966caa84e4e3d2e9b0775ce5ca97))
* **yamlast:** resolve JSON pointers by AST traversal so numeric and dotted keys map correctly ([0fb1df9](https://github.com/home-operations/yamlls/commit/0fb1df95ca7a90a0caed491434b1d61cf478705b))


### Styles

* **lsp:** alias the uri import to avoid shadowing local variables ([df48e10](https://github.com/home-operations/yamlls/commit/df48e10860cea1fdff5f481f451a3db07a1577a4))

## [0.0.4](https://github.com/home-operations/yamlls/compare/0.0.3...0.0.4) (2026-05-24)


### Miscellaneous Chores

* yoink flate release setup ([670f23c](https://github.com/home-operations/yamlls/commit/670f23ca6cde2298e1f6f4f922a703befeef224f))

## [0.0.3](https://github.com/home-operations/yamlls/compare/0.0.2...0.0.3) (2026-05-23)


### Bug Fixes

* analyze correctly when files has multiple schema ([6f458a2](https://github.com/home-operations/yamlls/commit/6f458a2b36140481ab60ba2768f8c03e5454ba45))


### Miscellaneous Chores

* refactor Homebrew cask configuration in goreleaser ([dea67bf](https://github.com/home-operations/yamlls/commit/dea67bfe004c6eced22dd0ccf2550e5b682f8647))

## [0.0.2](https://github.com/home-operations/yamlls/compare/0.0.1...0.0.2) (2026-05-22)


### Features

* homebrew tap via goreleaser homebrew_casks ([84b4c46](https://github.com/home-operations/yamlls/commit/84b4c46b7b6b4844e35b6763697e9a34bea2dbb7))
* **lsp:** code actions, code lenses, render diff, .yamlls.yaml self-validate ([77e1aef](https://github.com/home-operations/yamlls/commit/77e1aef26f8547fb090a94381ad85c6d3ad8da4a))
* **lsp:** foldingRange, documentLink, documentSymbol, workspaceFolders ([f7223f6](https://github.com/home-operations/yamlls/commit/f7223f68991f820cdcf056d424eedd2b388c1022))


### Miscellaneous Chores

* strip explanatory cruft from comments and docs ([83105a7](https://github.com/home-operations/yamlls/commit/83105a73190b7db16a4758f0c73a20c2e3a13e22))
* strip explanatory cruft from the new lsp features ([a0e4d28](https://github.com/home-operations/yamlls/commit/a0e4d28627351439772cb8b825bf460a5533f84b))

## 0.0.1 (2026-05-22)


### Features

* initial yamlls language server ([e8438c3](https://github.com/home-operations/yamlls/commit/e8438c38ca9f013ead00707053f8c140578f35b5))
* **schema:** configurable kubernetes.schemaUrl template ([762086c](https://github.com/home-operations/yamlls/commit/762086c915171fc9b48d1ffb0b2a0c5049ce13d9))
* **schema:** default kubernetes.schemaUrl to home-operations mirror ([4e738db](https://github.com/home-operations/yamlls/commit/4e738db6b2dbcc6db483dea87edd0aa4dc83a6d5))


### Bug Fixes

* resolve Kubernetes schema per-document for multi-doc files ([1c78538](https://github.com/home-operations/yamlls/commit/1c785389fe4b50c2e1db418cca60a1a62514ef15))
* skip leading `---` separator when scanning for modeline ([daa02b4](https://github.com/home-operations/yamlls/commit/daa02b4aa0259f9efecf5955f8e15337dedf7727))


### Documentation

* surface CLI flags, comment out optional config, fix VSCode example ([0b1b13c](https://github.com/home-operations/yamlls/commit/0b1b13c48a509358e85f0c27e1aa331ba8c54e96))


### Miscellaneous Chores

* release 0.0.1 ([5c3293b](https://github.com/home-operations/yamlls/commit/5c3293b3b97e93af4b5f4717eefc6a3c4a06a63d))

## Changelog
