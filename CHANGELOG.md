# Changelog

## [0.11.0](https://github.com/blennies/unbikit/compare/v0.11.0...v0.11.0) (2026-12-18)


### Bug Fixes

* **demo:** Convert video player to a custom element to avoid issues from view transitions ([#109](https://github.com/blennies/unbikit/issues/109)) ([ba0f06f](https://github.com/blennies/unbikit/commit/ba0f06f7724f01a5f10c83e6610356ba462088f6))
* **demo:** Fix video rendering in Safari/WebKit ([#160](https://github.com/blennies/unbikit/issues/160)) ([8904bc0](https://github.com/blennies/unbikit/commit/8904bc0dac2286c0874905ed8631cad04dc44b72))
* Fix warnings raised by Oxc lint (including missing `await`s) ([#58](https://github.com/blennies/unbikit/issues/58)) ([90d7f34](https://github.com/blennies/unbikit/commit/90d7f3492fb7d26636b97413c800f75d643b0030))


### Miscellaneous Chores

* Push empty commit to create a release PR for 0.10.3 ([26cced0](https://github.com/blennies/unbikit/commit/26cced01a1dd1c70ec3d064ba1c4112754f92039))


### Build System

* **deps-dev:** Update dependencies ([8904bc0](https://github.com/blennies/unbikit/commit/8904bc0dac2286c0874905ed8631cad04dc44b72))
* **deps-dev:** Update dependencies ([e924b7f](https://github.com/blennies/unbikit/commit/e924b7f901e4632431f9dec93614c5d1764c7d9e))


### Continuous Integration

* Use the benchmarker built in to Vitest instead of importing one separately ([92ec127](https://github.com/blennies/unbikit/commit/92ec127a070c720f01e12ed57492424170150623))

## [0.11.0](https://github.com/blennies/unbikit/compare/v0.10.7...v0.11.0) (2026-12-18)

### Bug Fixes

- Fix video rendering in Safari/WebKit on the demo site
  ([#160](https://github.com/blennies/unbikit/issues/160))
  ([8904bc0](https://github.com/blennies/unbikit/commit/8904bc0dac2286c0874905ed8631cad04dc44b72))

### Maintenance

- Update build dependencies and development flow
  ([8904bc0](https://github.com/blennies/unbikit/commit/8904bc0dac2286c0874905ed8631cad04dc44b72))

## [0.10.7](https://github.com/blennies/unbikit/compare/v0.10.6...v0.10.7) (2026-09-08)

### Maintenance

- Update build dependencies and improve code quality metrics
  ([#141](https://github.com/blennies/unbikit/issues/141))
  ([92ec127](https://github.com/blennies/unbikit/commit/92ec127a070c720f01e12ed57492424170150623))

## [0.10.6](https://github.com/blennies/unbikit/compare/v0.10.5...v0.10.6) (2026-07-31)

### Documentation Fixes

- Fix the page search feature on the documentation site so that the feature continues to function
  after a page transition
  ([e924b7f](https://github.com/blennies/unbikit/commit/e924b7f901e4632431f9dec93614c5d1764c7d9e))

## [0.10.5](https://github.com/blennies/unbikit/compare/v0.10.3...v0.10.5) (2026-05-25)

### Bug Fixes

- Fix the video player on the demo site so it correctly handles moving between different pages of
  the site
  ([#109](https://github.com/blennies/unbikit/issues/109))
  ([ba0f06f](https://github.com/blennies/unbikit/commit/ba0f06f7724f01a5f10c83e6610356ba462088f6))

### Maintenance

- Update build dependencies
  ([#109](https://github.com/blennies/unbikit/issues/109))
  ([ba0f06f](https://github.com/blennies/unbikit/commit/ba0f06f7724f01a5f10c83e6610356ba462088f6))

## [0.10.3](https://github.com/blennies/unbikit/compare/v0.10.2...v0.10.3) (2026-04-07)

### Maintenance

- Update build dependencies
  ([26cced0](https://github.com/blennies/unbikit/commit/26cced01a1dd1c70ec3d064ba1c4112754f92039))

## [0.10.2](https://github.com/blennies/unbikit/compare/v0.10.1...v0.10.2) (2026-02-08)

### Maintenance

- Update broken links in documentation
  ([a66206a](https://github.com/blennies/unbikit/commit/a66206a6e882ba3dab32012c0c6ee4662c1fb88b))
- Update build dependencies, including moving to Vite v8
  ([a66206a](https://github.com/blennies/unbikit/commit/a66206a6e882ba3dab32012c0c6ee4662c1fb88b))

## [0.10.1](https://github.com/blennies/unbikit/compare/v0.10.0...v0.10.1) (2025-12-08)

### Bug Fixes

- Fix warnings raised by Oxc lint
  ([#58](https://github.com/blennies/unbikit/issues/58))
  ([90d7f34](https://github.com/blennies/unbikit/commit/90d7f3492fb7d26636b97413c800f75d643b0030))

  This includes adding missing `await`s that were highlighted by Oxc lint, which could indicate
  actual bugs.

## [0.10.0](https://github.com/blennies/unbikit/compare/v0.9.0...v0.10.0) (2025-12-01)

### Bug Fixes

- Use both BIK version and revision to determine whether to swap UV planes
  ([ff6db2f](https://github.com/blennies/unbikit/commit/ff6db2f1f4e9e0a3f680a8020ddb23282da24eb8))

### Performance Improvements

- Unpack constants when the decoder is first used, not at import time
  ([ff6db2f](https://github.com/blennies/unbikit/commit/ff6db2f1f4e9e0a3f680a8020ddb23282da24eb8))
- Improve performance via extensive use of generators and other optimizations
  ([ff6db2f](https://github.com/blennies/unbikit/commit/ff6db2f1f4e9e0a3f680a8020ddb23282da24eb8))

### Bundle Size Reductions

- Many internal changes to reduce minified/bundled size
  ([#53](https://github.com/blennies/unbikit/issues/53))
  ([ff6db2f](https://github.com/blennies/unbikit/commit/ff6db2f1f4e9e0a3f680a8020ddb23282da24eb8))

## [0.9.0](https://github.com/blennies/unbikit/compare/v0.8.0...v0.9.0) (2025-11-25)

### ⚠ BREAKING CHANGES

- Rename the audio track flag `useDCT` to `usesDCT` in the API
  ([#51](https://github.com/blennies/unbikit/issues/51))
  ([6b2a4de](https://github.com/blennies/unbikit/commit/6b2a4dec8c2dd3eedd59987a97243887b14a1160))

### Performance Improvements

- Optimize processing of image blocks in the critical path
  ([6b2a4de](https://github.com/blennies/unbikit/commit/6b2a4dec8c2dd3eedd59987a97243887b14a1160))
- Reduce state in the bit-stream reader and Huffman table implementations to improve performance
  and reduce memory usage
  ([6b2a4de](https://github.com/blennies/unbikit/commit/6b2a4dec8c2dd3eedd59987a97243887b14a1160))

### Bundle Size Reductions

- Refactor various code sections to reduce minified bundle size
  ([6b2a4de](https://github.com/blennies/unbikit/commit/6b2a4dec8c2dd3eedd59987a97243887b14a1160))

## [0.8.0](https://github.com/blennies/unbikit/compare/v0.7.0...v0.8.0) (2025-11-24)

### ⚠ BREAKING CHANGES

- Remove the API that required a "stream provider" function
  ([8a4a44e](https://github.com/blennies/unbikit/commit/8a4a44e7c5de7737c48afe3a4f7df9dfc6f94b2c))
- Rename `fileSize` in the API interface `BikHeader` to `totalSize`
  ([8a4a44e](https://github.com/blennies/unbikit/commit/8a4a44e7c5de7737c48afe3a4f7df9dfc6f94b2c))

### Features

- Add the function `createBikDecoder()` to the API which creates a decoder using a
  `Blob`/`File`/`Request`/`URL` as a video source
  ([#47](https://github.com/blennies/unbikit/issues/47))
  ([8a4a44e](https://github.com/blennies/unbikit/commit/8a4a44e7c5de7737c48afe3a4f7df9dfc6f94b2c))

  This change makes the API much more straightforward to setup and use. The decoder uses the
  Fetch/Blob API to generate streams as required, rather than requiring a function to be provided
  that implements this functionality.

## [0.7.0](https://github.com/blennies/unbikit/compare/v0.6.2...v0.7.0) (2025-11-23)

### Features

- Remove CommonJS build and rely on the "require(esm)" feature of modern runtimes/bundlers
  ([#45](https://github.com/blennies/unbikit/issues/45))
  ([b71ee11](https://github.com/blennies/unbikit/commit/b71ee11efccde47a4fda8abcda6688d98b408ca7))

  **BREAKING CHANGE:** CommonJS users instead need a modern bundler or runtime (like all Node.js
  versions supported by unbikit) that supports the use of `require()` with the ESM build.

## [0.6.2](https://github.com/blennies/unbikit/compare/v0.6.1...v0.6.2) (2025-11-21)

### Documentation Fixes

- Small fix for badges in the README that won't display
  ([#42](https://github.com/blennies/unbikit/issues/42))
  ([92d522a](https://github.com/blennies/unbikit/commit/92d522aafe70e19d1107b79735ccde7ee395af08))

## [0.6.1](https://github.com/blennies/unbikit/compare/v0.6.0...v0.6.1) (2025-11-21)

### Performance Improvements

- Optimize IDCT and IRDFT implementations of the video and audio decoders
  ([#39](https://github.com/blennies/unbikit/issues/39))
  ([82cccdc](https://github.com/blennies/unbikit/commit/82cccdcd7588303341728cd5bb55f1a79234441b))

  The video decoder uses a 2D DCT-III (inverse of DCT-II, sometimes just called IDCT)
  implementation, and the audio decoder uses either a 1D Inverse Real Discrete Fourier
  Transform (IRDFT) or a 1D Inverse Discrete Cosine Transform (IDCT). More sine and cosine
  lookup tables have been added to the audio decoder, and various code optimizations have
  been made to the 2D IDCT of the video decoder.

  FPS improvements of up to 20% have been observed with complex videos that make heavy use of
  the IDCT/IRDFT algorithms.

## [0.6.0](https://github.com/blennies/unbikit/compare/v0.5.0...v0.6.0) (2025-11-20)

### Performance Improvements

- Optimize block copy operations in videos
  ([#35](https://github.com/blennies/unbikit/issues/35))
  ([5b531b7](https://github.com/blennies/unbikit/commit/5b531b7397d8fac5541568d0ab22e884602f43f8))

  This change gives a **_major_** increase to decoding speed for most videos. FPS (frames per second)
  improvements of between 20% and 1,200% can be seen in the benchmarks ("hz" represents the median FPS):

  ```sh
  > unbikit@0.6.0 bench
  > vitest bench --run

  RUN  v4.0.10

  ✓ tests/main.bench.ts > benchmark 72906ms
      name                                    hz     min      max    mean     p75     p99    p995    p999     rme  samples
    · decode of a frame of testfile01     755.62  0.0723  10.1624  1.5887  1.7413  3.4561  3.7919  4.8968  ±0.64%    10000
    · decode of a frame of testfile02  25,939.23  0.0252   4.4826  0.3243  0.0380  2.2814  2.8931  3.8021  ±4.02%    10000
    · decode of a frame of testfile03  48,525.00  0.0104   3.5536  0.1862  0.3992  0.7494  1.6234  2.3394  ±2.69%    10000
    · decode of a frame of testfile04   2,185.17  0.0303   6.8059  1.5158  2.1640  4.4432  5.2130  6.0582  ±1.31%    10000
    · decode of a frame of testfile05   3,699.67  0.0450   7.6835  0.8676  1.4391  2.4982  3.2387  5.8404  ±1.70%    10000
    · decode of a frame of testfile06   4,129.25  0.0291   4.2722  0.9196  1.3440  3.0265  3.1956  3.4895  ±1.48%    10000
    · decode of a frame of testfile07   2,488.67  0.0118   7.5235  1.7021  2.1133  4.0822  4.3607  6.4656  ±0.94%    10000


  > unbikit@0.5.0 bench
  > vitest bench --run

  RUN  v4.0.10

  ✓ tests/main.bench.ts > benchmark 85055ms
      name                                   hz     min      max    mean     p75     p99    p995     p999     rme  samples
    · decode of a frame of testfile01    624.68  0.3201   161.58  1.7983  1.9422  3.5596  4.0219   4.9948  ±1.83%    10000
    · decode of a frame of testfile02  4,741.15  0.1519   9.0390  0.4753  0.2243  2.4211  3.9970   7.0758  ±3.05%    10000
    · decode of a frame of testfile03  3,818.20  0.1803   6.9488  0.3642  0.5529  0.8825  2.4169   3.7548  ±1.69%    10000
    · decode of a frame of testfile04    711.86  0.4686  45.0704  1.8906  2.4002  4.5546  5.2643   6.7018  ±1.53%    10000
    · decode of a frame of testfile05    709.65  0.7739  14.8372  1.6529  2.1308  3.1394  4.3492  12.5871  ±1.07%    10000
    · decode of a frame of testfile06    916.90  0.5484  11.1577  1.3421  1.6770  3.1628  3.4305  10.7946  ±1.14%    10000
    · decode of a frame of testfile07  1,504.80  0.1389  26.1466  0.7944  0.8737  1.4899  2.6282   3.3601  ±1.62%    10000
  ```

- Remove redundant operations from decoder `reset()` method
  ([5b531b7](https://github.com/blennies/unbikit/commit/5b531b7397d8fac5541568d0ab22e884602f43f8))

  **BREAKING CHANGE:** API change for `reset()` method.

### Bundle Size Reductions

- Change method names and some other small changes
  ([5b531b7](https://github.com/blennies/unbikit/commit/5b531b7397d8fac5541568d0ab22e884602f43f8))

## [0.5.0](https://github.com/blennies/unbikit/compare/v0.4.0...v0.5.0) (2025-11-19)

### Features

- Add support for decoding interlaced videos
  ([#33](https://github.com/blennies/unbikit/issues/33))
  ([5aa71a1](https://github.com/blennies/unbikit/commit/5aa71a1fb82811655097648dacb4c07ae65e5934))
- Add video flags for scaling and grayscale to the decoder's header data
  ([5aa71a1](https://github.com/blennies/unbikit/commit/5aa71a1fb82811655097648dacb4c07ae65e5934))

### Bundle Size Reductions

- Reduce lengths of error messages
  ([5aa71a1](https://github.com/blennies/unbikit/commit/5aa71a1fb82811655097648dacb4c07ae65e5934))
- Replace internal runtime checks with type checks where possible
  ([5aa71a1](https://github.com/blennies/unbikit/commit/5aa71a1fb82811655097648dacb4c07ae65e5934))

### Robustness

- Limit number of audio channels to a reasonable value (8) to guard against corrupted files
  ([5aa71a1](https://github.com/blennies/unbikit/commit/5aa71a1fb82811655097648dacb4c07ae65e5934))

## [0.4.0](https://github.com/blennies/unbikit/compare/v0.3.0...v0.4.0) (2025-11-18)

### Features

- Add demo with an example video player and documentation
  ([e747e37](https://github.com/blennies/unbikit/commit/e747e374df125b27d1e6ecd7cf06fa45643bb2ad)),
  closes [#26](https://github.com/blennies/unbikit/issues/26)
- Add support for CSS view transitions
  ([e747e37](https://github.com/blennies/unbikit/commit/e747e374df125b27d1e6ecd7cf06fa45643bb2ad))

### Bundle Size Reductions

- Optimize build settings to reduce the minified size of the decoder
  ([e747e37](https://github.com/blennies/unbikit/commit/e747e374df125b27d1e6ecd7cf06fa45643bb2ad))

## [0.3.0](https://github.com/blennies/unbikit/compare/v0.2.0...v0.3.0) (2025-11-14)

### Features

- Handle unsupported BIK versions and indicate status via the `isSupported` property
  ([818ae04](https://github.com/blennies/unbikit/commit/818ae04eabf7ce46c08df361f6b19404f80c70c8))

## [0.2.0](https://github.com/blennies/unbikit/compare/unbikit-v0.1.0...unbikit-v0.2.0) (2025-11-13)

### Features

- Add `skipFrames()` method for skipping multiple decoded frames
  ([6d564dd](https://github.com/blennies/unbikit/commit/6d564dd873da1c95e5cbfb4bdb1ec16d865dcf73))

Regression testing has also been improved significantly.

## 0.1.0 (2025-11-12)

### Features

- Add initial implementation of the `.bik` video decoder
  ([124c3b9](https://github.com/blennies/unbikit/commit/124c3b952e8944ace6beb7f8d0e34ee7a77bae93))

  Consists of a stream reader, header parser, demuxer, and audio/video decoders. Version 1 of the
  `.bik` video format is supported, except for revision `b`. DCT and DFT compressed audio are both
  supported. Each outputted frame combines a single video frame with a chunk of decoded audio.
