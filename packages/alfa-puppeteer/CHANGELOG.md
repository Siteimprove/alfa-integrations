# @siteimprove/alfa-puppeteer

## 0.84.5

### Patch Changes

- **Changed:** Update Alfa ([#501](https://github.com/Siteimprove/alfa-integrations/pull/501))

## 0.84.4

## 0.84.3

### Patch Changes

- **Changed:** Update Alfa to v0.120.0 ([#490](https://github.com/Siteimprove/alfa-integrations/pull/490))

## 0.84.2

### Patch Changes

- **Changed:** Update Alfa ([#443](https://github.com/Siteimprove/alfa-integrations/pull/443))

## 0.84.1

### Patch Changes

- **Changed:** Update Alfa. ([#422](https://github.com/Siteimprove/alfa-integrations/pull/422))

## 0.84.0

### Patch Changes

- **Changed:** Update Alfa ([#393](https://github.com/Siteimprove/alfa-integrations/pull/393))

## 0.83.0

### Patch Changes

- **Changed:** Update Alfa to v0.115.1 ([#380](https://github.com/Siteimprove/alfa-integrations/pull/380))

## 0.82.1

## 0.82.0

## 0.81.10

### Patch Changes

- **Changed:** Update Alfa. ([#324](https://github.com/Siteimprove/alfa-integrations/pull/324))

## 0.81.9

### Patch Changes

- **Changed:** Update Alfa. ([#323](https://github.com/Siteimprove/alfa-integrations/pull/323))

## 0.81.8

## 0.81.7

### Patch Changes

- **Changed:** Update Alfa. ([#321](https://github.com/Siteimprove/alfa-integrations/pull/321))

## 0.81.6

### Patch Changes

- **Changed:** Update Alfa. ([#312](https://github.com/Siteimprove/alfa-integrations/pull/312))

## 0.81.5

### Patch Changes

- **Changed:** Update Alfa. ([#311](https://github.com/Siteimprove/alfa-integrations/pull/311))

## 0.81.4

### Patch Changes

- **Changed:** Update Alfa. ([#261](https://github.com/Siteimprove/alfa-integrations/pull/261))

## 0.81.3

### Patch Changes

- **Changed:** Fixed peer dependencies. ([`522e62850ba862e2b81595446c75b5b4d6c9e86b`](https://github.com/Siteimprove/alfa-integrations/commit/522e62850ba862e2b81595446c75b5b4d6c9e86b))

## 0.81.2

### Patch Changes

- **Changed:** Update Alfa to v0.111.0 ([#254](https://github.com/Siteimprove/alfa-integrations/pull/254))

## 0.81.1

### Patch Changes

- **Changed:** Update Alfa ([#241](https://github.com/Siteimprove/alfa-integrations/pull/241))

## 0.81.0

### Patch Changes

- **Changed:** Update Alfa. ([#230](https://github.com/Siteimprove/alfa-integrations/pull/230))

## 0.80.6

### Patch Changes

- **Changed:** Update Alfa. ([#205](https://github.com/Siteimprove/alfa-integrations/pull/205))

## 0.80.5

### Patch Changes

- **Changed:** Update Alfa ([#192](https://github.com/Siteimprove/alfa-integrations/pull/192))

## 0.80.4

### Patch Changes

- **Changed:** Update Alfa ([#188](https://github.com/Siteimprove/alfa-integrations/pull/188))

## 0.80.3

### Patch Changes

- **Changed:** Update Alfa ([`41ac293cb7aeb103600ca1895042f45de35d2c52`](https://github.com/Siteimprove/alfa-integrations/commit/41ac293cb7aeb103600ca1895042f45de35d2c52))

## 0.80.2

### Patch Changes

- **Changed:** Update Alfa. ([#168](https://github.com/Siteimprove/alfa-integrations/pull/168))

## 0.80.1

### Patch Changes

- **Changed:** Alfa has been updated. ([#158](https://github.com/Siteimprove/alfa-integrations/pull/158))

## 0.80.0

### Minor Changes

- **Changed:** Alfa has been updated. ([#156](https://github.com/Siteimprove/alfa-integrations/pull/156))

## 0.79.4

### Patch Changes

- **Changed:** Update Alfa. ([#153](https://github.com/Siteimprove/alfa-integrations/pull/153))

## 0.79.3

### Patch Changes

- **Changed:** Update Alfa to 0.103.2. ([#151](https://github.com/Siteimprove/alfa-integrations/pull/151))

## 0.79.2

### Patch Changes

- **Changed:** Update Alfa to 0.103.1. ([#150](https://github.com/Siteimprove/alfa-integrations/pull/150))

## 0.79.1

### Patch Changes

- **Changed:** Update Alfa to 0.103.0. ([#148](https://github.com/Siteimprove/alfa-integrations/pull/148))

## 0.79.0

### Minor Changes

- **Added:** `.toPage`, `.toNode`, or `#scrape` now accept a `dom.Native.Options` parameter; currently to enforce anonymous cross-origin on `<link>` elements before scraping the page. CLI now accepts a `--enforce-anonymous-cross-origin` flag to enforce this behavior. ([#144](https://github.com/Siteimprove/alfa-integrations/pull/144))

### Patch Changes

- **Changed:** Update Alfa to 0.102.0. ([#146](https://github.com/Siteimprove/alfa-integrations/pull/146))

## 0.78.2

### Patch Changes

- **Changed:** Update Alfa to ^0.101.0. ([#143](https://github.com/Siteimprove/alfa-integrations/pull/143))

## 0.78.1

### Patch Changes

- **Changed:** Update Alfa to ^0.100.1. ([#137](https://github.com/Siteimprove/alfa-integrations/pull/137))

## 0.78.0

### Patch Changes

- **Changed:** Update Alfa ([#134](https://github.com/Siteimprove/alfa-integrations/pull/134))

## 0.77.3

## 0.77.2

## 0.77.1

## 0.77.0

### Patch Changes

- **Changed:** Update Puppeteer vo v24. ([#124](https://github.com/Siteimprove/alfa-integrations/pull/124))

## 0.76.2

### Patch Changes

- **Changed:** Update Alfa to ^0.97.0 ([#118](https://github.com/Siteimprove/alfa-integrations/pull/118))

## 0.76.1

### Patch Changes

- **Added:** The page URL is now correctly filled when grabbing the page. ([#116](https://github.com/Siteimprove/alfa-integrations/pull/116))

  A full `Request` and `Response` are build, with sensible values:
  - The request is assumed to be a GET.
  - The response is assumed to be a 200 OK with HTMl content.

  These values are not always correct, but should be in most cases. It is not really possible to build better values because the actual request and response may be long lost by the time one decides to call `.toPage`.

## 0.76.0

## 0.75.0

### Patch Changes

- **Changed:** Update Alfa ([#111](https://github.com/Siteimprove/alfa-integrations/pull/111))

- **Changed:** Update Alfa to ^0.96.0 ([#113](https://github.com/Siteimprove/alfa-integrations/pull/113))

## 0.74.3

### Patch Changes

- **Changed:** Update Alfa ([#104](https://github.com/Siteimprove/alfa-integrations/pull/104))

## 0.74.2

### Patch Changes

- **Changed:** Update Alfa ([#100](https://github.com/Siteimprove/alfa-integrations/pull/100))

## 0.74.1

### Patch Changes

- **Changed:** Update Alfa ([#99](https://github.com/Siteimprove/alfa-integrations/pull/99))

## 0.74.0

### Patch Changes

- **Changed:** Update Alfa ([#98](https://github.com/Siteimprove/alfa-integrations/pull/98))

## 0.73.4

### Patch Changes

- **Changed:** Update Alfa ([#95](https://github.com/Siteimprove/alfa-integrations/pull/95))

## 0.73.3

### Patch Changes

- **Changed:** Update Alfa ([#94](https://github.com/Siteimprove/alfa-integrations/pull/94))

## 0.73.2

### Patch Changes

- **Changed:** Update Alfa and yarn ([#87](https://github.com/Siteimprove/alfa-integrations/pull/87))

## 0.73.1

## 0.73.0

### Minor Changes

- **Changed:** Reverting publication process. Use this version. ([`0d018f8`](https://github.com/Siteimprove/alfa-integrations/commit/0d018f84d1fe0f714f397de88c4bd3e6434cba57))

## 0.72.2

## 0.72.1

## 0.72.0

### Minor Changes

- **Changed:** Dummy minor version to experiment with publish flow, use the previous or next minor version instead. ([`4daf29d`](https://github.com/Siteimprove/alfa-integrations/commit/4daf29d55745310b6ac845f963b306a4f0e57b08))

## 0.71.2

### Patch Changes

- **Changed:** Update Alfa to ^0.92.0 ([#78](https://github.com/Siteimprove/alfa-integrations/pull/78))

## 0.71.1

## 0.71.0

## 0.70.1

### Patch Changes

- **Changed:** Update Alfa ([#75](https://github.com/Siteimprove/alfa-integrations/pull/75))

## 0.70.0

### Minor Changes

- **Changed:** Update Alfa ([#68](https://github.com/Siteimprove/alfa-integrations/pull/68))

## 0.69.1

## 0.69.0

## 0.68.4

## 0.68.3

### Patch Changes

- **Changed:** Update Alfa ([#54](https://github.com/Siteimprove/alfa-integrations/pull/54))

## 0.68.2

### Patch Changes

- **Changed:** Update Alfa. ([#53](https://github.com/Siteimprove/alfa-integrations/pull/53))

## 0.68.1

### Patch Changes

- **Changed:** Update Alfa ([#52](https://github.com/Siteimprove/alfa-integrations/pull/52))

## 0.68.0

### Minor Changes

- - **Breaking:** TS resolution has been changed to `Node16`, target to `es2022`. ([#50](https://github.com/Siteimprove/alfa-integrations/pull/50))

- - **Breaking:** Alfa is now distributed as ESM rather than CJS modules; projects using it must be ESM or use dynamic `import()`. ([#50](https://github.com/Siteimprove/alfa-integrations/pull/50))

    ⚠️ This is the last of a series of changes on the internal structure and build process of distributed packages that was started with v0.67.0.

## 0.67.0

### Minor Changes

- **Breaking:** The .js files are now built in the dist folder rather than in src. ([#49](https://github.com/Siteimprove/alfa-integrations/pull/49))

  ⚠️ This is the first of a series of changes on the internal structure and build process of distributed packages. It is probably better to not use this version and wait until more of these internal changes have been done to jump directly to the final result. We are internally releasing these changes for validation purpose only.

  This should not impact consumers, the package.json files should be set correctly to consume these files.

## 0.66.3

### Patch Changes

- **Changed:** Update Alfa. ([#47](https://github.com/Siteimprove/alfa-integrations/pull/47))

## 0.66.2

### Patch Changes

- **Changed:** Update Alfa ([#46](https://github.com/Siteimprove/alfa-integrations/pull/46))

## 0.66.1

### Patch Changes

- **Changed:** Update Alfa to ^0.83.1 ([#45](https://github.com/Siteimprove/alfa-integrations/pull/45))

## 0.66.0

### Minor Changes

- **Added:** Package dependency graphs are now included in the documentation. ([#43](https://github.com/Siteimprove/alfa-integrations/pull/43))

### Patch Changes

- **Changed:** Update Alfa. ([#44](https://github.com/Siteimprove/alfa-integrations/pull/44))

## 0.65.2

### Patch Changes

- **Changed:** Update Alfa ([#42](https://github.com/Siteimprove/alfa-integrations/pull/42))

## 0.65.1

### Patch Changes

- **Changed:** Update Alfa. ([#41](https://github.com/Siteimprove/alfa-integrations/pull/41))

## 0.65.0

### Patch Changes

- **Changed:** Update Alfa to ^0.79.1 ([#40](https://github.com/Siteimprove/alfa-integrations/pull/40))

## 0.64.11

### Patch Changes

- **Changed:** Update Alfa to ^0.77.0 ([#38](https://github.com/Siteimprove/alfa-integrations/pull/38))

- **Changed:** Updated Alfa. ([#39](https://github.com/Siteimprove/alfa-integrations/pull/39))

## 0.64.10

### Patch Changes

- **Changed:** Update Alfa to ^0.76.0 ([#37](https://github.com/Siteimprove/alfa-integrations/pull/37))

## 0.64.9

### Patch Changes

- **Changed:** Update Alfa to ^0.75.0 ([#36](https://github.com/Siteimprove/alfa-integrations/pull/36))

## 0.64.8

### Patch Changes

- **Changed:** Update Alfa to ^0.74.0 ([#34](https://github.com/Siteimprove/alfa-integrations/pull/34))

## 0.64.7

### Patch Changes

- **Changed:** Update Alfa ([#33](https://github.com/Siteimprove/alfa-integrations/pull/33))

## 0.64.6

### Patch Changes

- **Changed:** Update to Alfa v0.73.0 ([#32](https://github.com/Siteimprove/alfa-integrations/pull/32))

## 0.64.5

### Patch Changes

- **Changed:** Update Alfa to v0.72.0 ([#31](https://github.com/Siteimprove/alfa-integrations/pull/31))

## 0.64.4

### Patch Changes

- **Changed:** Each package now has peer dependencies to the main Alfa packages it uses. ([#30](https://github.com/Siteimprove/alfa-integrations/pull/30))

  This should ease problem with code downstream that tries to Ix, e.g., `Option` from different versions of the package and fail to build.

- **Changed:** Update Alfa to version 0.71.0. ([#30](https://github.com/Siteimprove/alfa-integrations/pull/30))

## 0.64.3

### Patch Changes

- **Changed:** Update Alfa. ([#29](https://github.com/Siteimprove/alfa-integrations/pull/29))

## 0.64.2

## 0.64.1

### Patch Changes

- **Changed:** Update Alfa. ([`c8699c0`](https://github.com/Siteimprove/alfa-integrations/commit/c8699c081dfa36b407dbecc51baf1e11739e2537))

## 0.64.0

### Minor Changes

- **Added:** `Playwright.toNode` and `Puppeteer.toNode` now accept an option `Device` parameter. ([#26](https://github.com/Siteimprove/alfa-integrations/pull/26))

  Without it, no layout information will be recorded.

### Patch Changes

- **Changed:** Update to Alfa v0.68.0 ([#26](https://github.com/Siteimprove/alfa-integrations/pull/26))

## 0.63.1

### Patch Changes

- **Fixed:** Set up correct permissions in the release workflow ([`c47b1c9`](https://github.com/Siteimprove/alfa-integrations/commit/c47b1c9b3eb79ded5c872f3e31d0b33c9140c039))

## 0.63.0

### Minor Changes

- **Changed:** Update release flow to newer version ([#24](https://github.com/Siteimprove/alfa-integrations/pull/24))

### Patch Changes

- **Changed:** Update Alfa to version 0.67.0 ([#24](https://github.com/Siteimprove/alfa-integrations/pull/24))

## 0.62.11

### Patch Changes

- **Changes:** Updated Alfa to v0.66.0 ([`f8c0275`](https://github.com/Siteimprove/alfa-integrations/commit/f8c0275d9eadc6e98ad9aa9f2a17bb95b12d4859))

## 0.62.10

### Patch Changes

- **Added:** Updated Alfa to v0.65.0 ([#19](https://github.com/Siteimprove/alfa-integrations/pull/19))

  Functions that are building `Element` directly now add an empty box to them.

## 0.62.9

### Patch Changes

- **Changed:** Update Alfa to 0.64.0 ([#17](https://github.com/Siteimprove/alfa-integrations/pull/17))

## 0.62.8

### Patch Changes

- Update Alfa to 0.63.1 ([#10](https://github.com/Siteimprove/alfa-integrations/pull/10))

## 0.62.7

### Patch Changes

- **Updated:** Adapt to latest Alfa ([#9](https://github.com/Siteimprove/alfa-integrations/pull/9))

  Replace the `Result#get`/`Result#getErr` with the new `Unsafe` versions.

## 0.62.6

### Patch Changes

- Update Puppeteer ([#7](https://github.com/Siteimprove/alfa-integrations/pull/7))

  Update Puppeteer to latest version which allow to correctly scrape the `rotate` property.

## 0.62.5

## 0.62.4
