# Changelog

## [2.2.1](https://github.com/lcnascimento/gh-workflows/compare/v2.2.0...v2.2.1) (2026-12-08)


### Performance Improvements

* **setup-runtime:** share tool and dependency caches across jobs ([b0bf067](https://github.com/lcnascimento/gh-workflows/commit/b0bf0673a5454261d740108326f54c4f728295e1))
* **setup-runtime:** share tool and dependency caches across jobs ([cd9d602](https://github.com/lcnascimento/gh-workflows/commit/cd9d6025defe2d6b30b070f118711520b60af185))

## [2.2.0](https://github.com/lcnascimento/gh-workflows/compare/v2.1.0...v2.2.0) (2026-12-08)


### Features

* **ci:** run discover on the caller's runner ([23cd395](https://github.com/lcnascimento/gh-workflows/commit/23cd395e7570e026a9b891b56aebe7b64e7856f5))
* **ci:** run discover on the caller's runner ([7ede656](https://github.com/lcnascimento/gh-workflows/commit/7ede6567d80662bcb2b2b9455c70323b8d17ff56))

## [2.1.0](https://github.com/lcnascimento/gh-workflows/compare/v2.0.0...v2.1.0) (2026-12-07)


### Features

* **setup-runtime:** cache Go, pnpm and .bin between runs ([d21e6fb](https://github.com/lcnascimento/gh-workflows/commit/d21e6fb32743f9ad4b0a681c6ecd80e368a04547))
* **setup-runtime:** cache Go, pnpm and .bin between runs ([7cdb073](https://github.com/lcnascimento/gh-workflows/commit/7cdb0736545db2a26beef4d01bf5abf02cfe9fa8))

## [2.0.0](https://github.com/lcnascimento/gh-workflows/compare/v1.3.0...v2.0.0) (2026-11-16)


### ⚠ BREAKING CHANGES

* **relay:** the reviewer-login input is replaced by reviewer-logins, a newline-separated list of logins.
* **ci-failure-comment:** the reviewer input is replaced by reviewers.

### Features

* **ci-failure-comment:** wake the bot on open threads of any reviewer ([d8d19b1](https://github.com/lcnascimento/gh-workflows/commit/d8d19b1398b06fa912dbf5518b8c0ec1344fb968))
* **relay:** take a list of reviewer logins ([6c8a57a](https://github.com/lcnascimento/gh-workflows/commit/6c8a57ad6672410de8b48ffaaa5d1ab72026945f))


### Bug Fixes

* **ci-failure-comment:** count a reviewer listed twice once ([42387f7](https://github.com/lcnascimento/gh-workflows/commit/42387f7823c30bf5beba3c2af4c883e8764c2abb))

## [1.3.0](https://github.com/lcnascimento/gh-workflows/compare/v1.2.0...v1.3.0) (2026-11-13)


### Features

* **ci-failure-comment:** wake the bot on open threads of the reviewer ([b040be8](https://github.com/lcnascimento/gh-workflows/commit/b040be8f4b2f2cbe43f6b327a82e83618797af99))
* **relay:** relay pull_request_review events of the reviewer login ([e57188d](https://github.com/lcnascimento/gh-workflows/commit/e57188d40ab754ef0b0542fb86bd527728639f2c))
* **relay:** wake the bot on open threads of the reviewer ([a5a1b12](https://github.com/lcnascimento/gh-workflows/commit/a5a1b12212d24c776a1a9a35b722b3a398da371b))


### Bug Fixes

* **ci-failure-comment:** count threads whose author was deleted ([c9bc757](https://github.com/lcnascimento/gh-workflows/commit/c9bc75717914e45530945bdf7aeeca1300ba8885))
* **ci-failure-comment:** match logins case-insensitively and count newest threads ([6f3738c](https://github.com/lcnascimento/gh-workflows/commit/6f3738c398d26f48b797f4826e41332bf6dc01a7))

## [1.2.0](https://github.com/lcnascimento/gh-workflows/compare/v1.1.0...v1.2.0) (2026-11-13)


### Features

* **ci:** run discover on ubuntu-latest ([01f0404](https://github.com/lcnascimento/gh-workflows/commit/01f0404fb0a8662a5c833364802f3d61fc4813f6))
* **ci:** run discover on ubuntu-latest ([3e560c6](https://github.com/lcnascimento/gh-workflows/commit/3e560c676b006d3182f9b78b3e21c3ce38f6ca94))

## [1.1.0](https://github.com/lcnascimento/gh-workflows/compare/v1.0.0...v1.1.0) (2026-11-13)


### Features

* **ci-failure-comment:** filter by author, list failed jobs and post a final notice at the limit ([b2c9310](https://github.com/lcnascimento/gh-workflows/commit/b2c93101c0fdb16cf2708b0a6fd6f12786e9ad15))
* **relay:** add the reusable relay that wakes the Cyrus bot on CI failures ([fdfd2b2](https://github.com/lcnascimento/gh-workflows/commit/fdfd2b2366d09110b65585c7a5417d9db2e757b3))
* **relay:** wake the Cyrus bot on CI failures and SonarQube gate failures ([0fab9cb](https://github.com/lcnascimento/gh-workflows/commit/0fab9cbcb2577bce1a446a5274dd20cbf1df5fbe))
* **relay:** wake the Cyrus bot when the SonarQube Code Analysis check fails ([ede9b82](https://github.com/lcnascimento/gh-workflows/commit/ede9b820b9d44aa0ffa1d93351a8cf85add27f7f))


### Bug Fixes

* **ci-failure-comment:** count only markers that end a comment from a bot other than the mentioned one ([685dcd3](https://github.com/lcnascimento/gh-workflows/commit/685dcd360240d1f6771e812211f731f3ba2ab329))
* **ci-failure-comment:** omit the failed jobs heading when no job failed ([98ec749](https://github.com/lcnascimento/gh-workflows/commit/98ec74974094823efc733d6be815ff4f50acade4))
* **ci-failure-comment:** read the event from a path the step can set ([2c588ff](https://github.com/lcnascimento/gh-workflows/commit/2c588ff44124930387c329c073db8121a8d0ce98))
* **relay:** pick the runner, enter only on failures and keep a unique concurrency group without a head SHA ([58e7026](https://github.com/lcnascimento/gh-workflows/commit/58e7026a601aad59054fa59d19a2af1fb05ccc5d))

## 1.0.0 (2026-11-13)


### Features

* **ci-failure-comment:** mention a bot on the pull request whose CI failed ([82de0e9](https://github.com/lcnascimento/gh-workflows/commit/82de0e9e99e41bf1ab3076084017617f3a2a75d7))
* **ci:** optional test levels, coverage artifact and doppler (HLB-206) ([4eac7ea](https://github.com/lcnascimento/gh-workflows/commit/4eac7ea24de79edfe0d3c13552e587cc520314fc))
* **ci:** run setup, lint, format and test.unit of the Makefile Contract ([6cfb021](https://github.com/lcnascimento/gh-workflows/commit/6cfb0210d59ed5ca9b396e165a84f1a798cd9fe7))
* **lint-workflows:** run actionlint and zizmor over the caller workflows ([19c8920](https://github.com/lcnascimento/gh-workflows/commit/19c892047df80f245a870f68531def49f38b4881))
* **renovate:** add the shared Renovate preset extended by consumers and this repo ([8cac33f](https://github.com/lcnascimento/gh-workflows/commit/8cac33f3a929a983af1b5a5151cfe37609f861bf))
* reusable workflows v1.0.0 ([6904686](https://github.com/lcnascimento/gh-workflows/commit/690468671f08fd65f78c5bf674b4423ae59c1476))
* **setup-runtime:** install Node, uv and OpenTofu from their manifests ([b5bcd44](https://github.com/lcnascimento/gh-workflows/commit/b5bcd4487f93c04c7f299aaec5dd51bd20a33826))
* **sonarqube:** add sonarqube.yml and nest it in ci.yml ([6aaad3a](https://github.com/lcnascimento/gh-workflows/commit/6aaad3af793a2b07f10d34f3d09701226025e9fd))


### Bug Fixes

* **ci:** lint the workflows at the repository root ([ea4daf0](https://github.com/lcnascimento/gh-workflows/commit/ea4daf05e0d77b0f8f316901d3f0cc0c22f256e6))
* **ci:** pass the Doppler token only to the doppler run step ([0f86165](https://github.com/lcnascimento/gh-workflows/commit/0f86165e485630e38cf8ea0a40081a4c546f99cf))
* **examples:** accept the workflow_run trigger of ci-failure ([b9b0c20](https://github.com/lcnascimento/gh-workflows/commit/b9b0c2014f220ac503f12679cae5c6c31838241e))
* **sonarqube:** download each coverage prefix into its own directory ([34e16f7](https://github.com/lcnascimento/gh-workflows/commit/34e16f7220834dc762fdfd3ad1e7e2a9013acc23))
* **sonarqube:** resolve the project key once in sonar-args ([f56beaa](https://github.com/lcnascimento/gh-workflows/commit/f56beaacc25fcca4988594bd7772d93035f724e8))
* **sonarqube:** tolerate a run without coverage artifacts ([6e2ab09](https://github.com/lcnascimento/gh-workflows/commit/6e2ab09e286d69a9176a7f669fef646e5873c4e2))
