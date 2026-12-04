# @siteimprove/alfa-selenium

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

### Minor Changes

- **Added:** A new integration for scraping pages with Selenium is now available. ([#74](https://github.com/Siteimprove/alfa-integrations/pull/74))
