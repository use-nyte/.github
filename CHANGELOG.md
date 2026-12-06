# Changelog

## [1.5.3](https://github.com/use-nyte/.github/compare/v1.5.2...v1.5.3) (2026-12-06)


### Bug Fixes

* **ci:** remove Renovate concurrent PR limit ([8bffb8d](https://github.com/use-nyte/.github/commit/8bffb8d4e967391aa0cae0bed0c056cb2626f999))

## [1.5.2](https://github.com/use-nyte/.github/compare/v1.5.1...v1.5.2) (2026-12-06)


### Bug Fixes

* **ci:** trigger server release PRs after main CI ([2398f9f](https://github.com/use-nyte/.github/commit/2398f9f6c07336a2d63f1d001b2dd4d945b5feb1))

## [1.5.1](https://github.com/use-nyte/.github/compare/v1.5.0...v1.5.1) (2026-12-05)


### Bug Fixes

* **ci:** grant pull request write access to CI reports ([4a8e9ba](https://github.com/use-nyte/.github/commit/4a8e9ba99069d294a775a51436e9eb316e2063a8))

## [1.5.0](https://github.com/use-nyte/.github/compare/v1.4.0...v1.5.0) (2026-12-05)


### Features

* **ci:** add documentation rebuild dispatch ([8ab7f25](https://github.com/use-nyte/.github/commit/8ab7f25e45aa715def5283bf02f52820d89fc2ab))

## [1.4.0](https://github.com/use-nyte/.github/compare/v1.3.0...v1.4.0) (2026-12-05)


### Features

* **ci:** request a review from myself when Nyte Automation creates pull requests ([0eb609e](https://github.com/use-nyte/.github/commit/0eb609e8815faeae719be1f00105a09f8431e714))

## [1.3.0](https://github.com/use-nyte/.github/compare/v1.2.0...v1.3.0) (2026-11-28)


### Features

* **ci:** rebase a pull request when the checkbox is clicked ([dbdafe7](https://github.com/use-nyte/.github/commit/dbdafe7395b2cf97d2cdc6ab57216d7ac25b35cb))

## [1.2.0](https://github.com/use-nyte/.github/compare/v1.1.2...v1.2.0) (2026-11-28)


### Features

* **actions:** allow repos to dispatch automations ([3bdfa4a](https://github.com/use-nyte/.github/commit/3bdfa4a702a18b3f077b7b69a7dbf1758a5602f0))


### Bug Fixes

* **ci:** ignore unexpected key from actionlint that github supports ([3fc04d1](https://github.com/use-nyte/.github/commit/3fc04d11bc39e653fefdbb6aa7cb67b4289a5229))

## [1.1.2](https://github.com/use-nyte/.github/compare/v1.1.1...v1.1.2) (2026-11-28)


### Bug Fixes

* **templates:** update pull requests and issue templates for easier completion ([016453d](https://github.com/use-nyte/.github/commit/016453df22ce51d20ef6b265ba244c5da1603170))

## [1.1.1](https://github.com/use-nyte/.github/compare/v1.1.0...v1.1.1) (2026-11-25)


### Bug Fixes

* **ci:** recognize Nyte Automation release pull requests ([a9f0d20](https://github.com/use-nyte/.github/commit/a9f0d207ffdaec7e0282e7ebdf46ea1f31f8d74e))

## [1.1.0](https://github.com/use-nyte/.github/compare/v1.0.1...v1.1.0) (2026-11-25)


### Features

* **ci:** centralize component release preparation ([e4a6bbd](https://github.com/use-nyte/.github/commit/e4a6bbd5969a486f58d32cca321baf7098a9a24b))
* **ci:** support optional documentation builds in node CI ([7d7cac0](https://github.com/use-nyte/.github/commit/7d7cac0858768987bcd4784f5546cf533eb39262))

## [1.0.1](https://github.com/use-nyte/.github/compare/v1.0.0...v1.0.1) (2026-11-24)


### Bug Fixes

* **templates:** added a space for better user experience ([3663e0d](https://github.com/use-nyte/.github/commit/3663e0da9c57010174c4e3c932b1eace9d4b6959))

## 1.0.0 (2026-11-23)


### Features

* added .github config ([f2aeb32](https://github.com/use-nyte/.github/commit/f2aeb325f2052b6582f4c8743be37809a99c9a74))
* added github release shared workflow ([2a8303e](https://github.com/use-nyte/.github/commit/2a8303e2489173690593fa0bd10c4ef910befc83))
* **ci:** add reusable Node.js validation workflow ([27f0164](https://github.com/use-nyte/.github/commit/27f016459b8bb7d34d850d888356e6b7e91e0457))
* **ci:** add reusable PR CI reporter ([778614f](https://github.com/use-nyte/.github/commit/778614f96911c23611534976602e6046e315d619))
* **ci:** introduce versioned shared workflow releases ([3102a62](https://github.com/use-nyte/.github/commit/3102a628c619bfcacde6eba52663c4dc63460f58))
* create shared eslint workflow ([a1dde01](https://github.com/use-nyte/.github/commit/a1dde01c50b9996a10861f1770d82704c07f454f))
* create shared nodejs package workflow ([e8b3470](https://github.com/use-nyte/.github/commit/e8b34701eea240aa2926e982e8135d05afdb7cd1))
* create shared prettier workflow ([5587a9d](https://github.com/use-nyte/.github/commit/5587a9dcbc3475a62ada28cf08730d66b216169a))


### Bug Fixes

* **actions:** respect caller pnpm versions ([#4](https://github.com/use-nyte/.github/issues/4)) ([a817fd7](https://github.com/use-nyte/.github/commit/a817fd7625b3968722c283ad2fb091414f74621a))
* already in working directory ([449dc12](https://github.com/use-nyte/.github/commit/449dc123a3dfb0a79e125915a8f5465e8bfdf61e))
* **ci:** fail when a configured script is missing ([b39a267](https://github.com/use-nyte/.github/commit/b39a2675ba942ec25730a2fa5fc96377b4d73ef3))
* **ci:** set the release type for release-please ([b7b4807](https://github.com/use-nyte/.github/commit/b7b4807fc07b7588b81c3e0486f43cdad77c1eed))
* commit would cause unnecessary conflicts ([f5baa82](https://github.com/use-nyte/.github/commit/f5baa82dd21bdbf4dce6ac1638ec17f8a62cf48a))
* give permission to read packages ([882ec83](https://github.com/use-nyte/.github/commit/882ec831d5bc3de351cf25b73e13d97afb420ad4))
* install packages using bot auth token ([0d7ea56](https://github.com/use-nyte/.github/commit/0d7ea56731ac4f415f8efff40f2fea3f9f8e3524))
* plugin must also use node_modules path ([e2b9e58](https://github.com/use-nyte/.github/commit/e2b9e58a1e838878c2b95b964cdfdbbbf9f3246a))
* point to config file ([8ede0db](https://github.com/use-nyte/.github/commit/8ede0dbd225fc0324a3c30b6ddfa956c8261ffee))
* set auth token ([3f6b2c0](https://github.com/use-nyte/.github/commit/3f6b2c0193d8cb022b0e46f18f0c437c5ddeafca))
* set working directory and workspace directory ([12cf191](https://github.com/use-nyte/.github/commit/12cf191995700a28c4c54f885de65106933ac61f))
* use the npm package instead of cloning repo ([667ab2d](https://github.com/use-nyte/.github/commit/667ab2d0d4727bb50a1b153e0a7959610095baf5))
* use the npm package instead of latest branch ([ba723b9](https://github.com/use-nyte/.github/commit/ba723b958278baa2fd0ee8813c767852265d9dee))
