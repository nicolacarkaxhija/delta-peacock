# Changelog

## [0.13.0](https://github.com/nicolacarkaxhija/delta-peacock/compare/delta-peacock-v0.12.0...delta-peacock-v0.13.0) (2026-11-29)


### Features

* **exclusions:** add an opt in verdict that answers each listed sentence ([#59](https://github.com/nicolacarkaxhija/delta-peacock/issues/59)) ([30b22f3](https://github.com/nicolacarkaxhija/delta-peacock/commit/30b22f385055d02ed1f55ddef8a882324c421b75))


### Bug Fixes

* **findings:** accept the engine's grouped findings in the vendored schema ([#66](https://github.com/nicolacarkaxhija/delta-peacock/issues/66)) ([a3c054a](https://github.com/nicolacarkaxhija/delta-peacock/commit/a3c054aa2ccd34a61971456fd27ff75bf757a660))
* **review:** count an unplaced violation held under evidence apart from the confidence floor ([#62](https://github.com/nicolacarkaxhija/delta-peacock/issues/62)) ([4c68aaa](https://github.com/nicolacarkaxhija/delta-peacock/commit/4c68aaa97eb6d8f1808e5111e2743a8cf69b5861))
* **review:** count each finding held under evidence under its own reason ([#64](https://github.com/nicolacarkaxhija/delta-peacock/issues/64)) ([7fd6af7](https://github.com/nicolacarkaxhija/delta-peacock/commit/7fd6af7d3814c5e76221c88dc8ebcb76c954de09))
* **review:** drop a model finding on a line the change only re-indents ([#63](https://github.com/nicolacarkaxhija/delta-peacock/issues/63)) ([a2db43d](https://github.com/nicolacarkaxhija/delta-peacock/commit/a2db43d074f1c0e4b433bbaa25d36592eef94406))
* **review:** hold an unplaced violation in every posting mode so it never gates ([#65](https://github.com/nicolacarkaxhija/delta-peacock/issues/65)) ([f416ca2](https://github.com/nicolacarkaxhija/delta-peacock/commit/f416ca2ba6cd0cebc084bde66213c35ebfc6c38f))

## [0.12.0](https://github.com/nicolacarkaxhija/delta-peacock/compare/delta-peacock-v0.11.1...delta-peacock-v0.12.0) (2026-11-27)


### Features

* **review:** add review.posting: evidence (environment variable DELTA_PEACOCK_REVIEW_POSTING), an opt in that posts a violation on its evidence (a placed quote, a whole sentence of its rule text, an explicit exclusion verdict) instead of its reported confidence; audit follows the same rule and, since it asks no exclusion verdict, holds a violation whose guideline lists exclusions; the default stays confidence and will change to evidence in a later release ([39648cc](https://github.com/nicolacarkaxhija/delta-peacock/commit/39648cc8c2b8767cc510e48a208a9824b25a60a6))


### Bug Fixes

* **exclusions:** a finding whose exclusion verdict is unreadable used to be posted as if no exclusion applied; it is now held: never posted, not counted for the gate or the exit code, its earlier comment, thread and task left as they are, and the log and the summary name it as held; when held findings reach exclusions.warnHeldShare of the checked ones (default 0.25, environment variable DELTA_PEACOCK_EXCLUSIONS_WARN_HELD_SHARE) both warn that the review is incomplete ([ea83ebb](https://github.com/nicolacarkaxhija/delta-peacock/commit/ea83ebb6b7f2630fc3aae1b911f989dbf4a5f65f))

## [0.11.1](https://github.com/nicolacarkaxhija/delta-peacock/compare/delta-peacock-v0.11.0...delta-peacock-v0.11.1) (2026-11-17)


### Bug Fixes

* **checks:** narrow the unit test timeout rule to fake values and page files ([#52](https://github.com/nicolacarkaxhija/delta-peacock/issues/52)) ([80bf04a](https://github.com/nicolacarkaxhija/delta-peacock/commit/80bf04a5b6333e8dd1b60a3490ee90a77e1f8592))
* **publish:** limit inline comments to the first of each repeating rule above a threshold ([#49](https://github.com/nicolacarkaxhija/delta-peacock/issues/49)) ([23db739](https://github.com/nicolacarkaxhija/delta-peacock/commit/23db739781cfd46a1a8af3e56cf573a4c0fc4ed6))
* **review:** accept taxonomy tags and any value of an open axis in the tag check ([#48](https://github.com/nicolacarkaxhija/delta-peacock/issues/48)) ([a81f272](https://github.com/nicolacarkaxhija/delta-peacock/commit/a81f27260100fddd4b9336b9987b72c484492b59))
* **scm:** find the github pull request from the branch and ask for a number only to publish ([#53](https://github.com/nicolacarkaxhija/delta-peacock/issues/53)) ([13fb276](https://github.com/nicolacarkaxhija/delta-peacock/commit/13fb2767397a14061183cd0676dffbbe55142bee))

## [0.11.0](https://github.com/nicolacarkaxhija/delta-peacock/compare/delta-peacock-v0.10.1...delta-peacock-v0.11.0) (2026-11-05)


### Features

* **packs:** add semgrep rules for the logger, cartridge and test id guidelines ([7a38c61](https://github.com/nicolacarkaxhija/delta-peacock/commit/7a38c61a30c99e0e2a5be75d70ba750b828d22d9))
* **review:** run the guidelines' semgrep rules in a pre pass before the model ([26063a6](https://github.com/nicolacarkaxhija/delta-peacock/commit/26063a60295c9a3c7b4f0934e36c55f3eba10bd9))
* **review:** run the guidelines' semgrep rules in a pre pass before the model ([50adec4](https://github.com/nicolacarkaxhija/delta-peacock/commit/50adec47dc5cf6a6e2e851358432f6e110196819))


### Bug Fixes

* **config:** name the semgrep timeout default and keep the installer comment on one line ([81616c5](https://github.com/nicolacarkaxhija/delta-peacock/commit/81616c56a63e56b1273d73296ff56d91e202be6e))
* **review:** send the model the whole diff on any pre pass failure and guard the installer ([4c47844](https://github.com/nicolacarkaxhija/delta-peacock/commit/4c47844b2770e51329ae825e3c5f34c9014e5806))

## [0.10.1](https://github.com/nicolacarkaxhija/delta-peacock/compare/delta-peacock-v0.10.0...delta-peacock-v0.10.1) (2026-11-04)


### Bug Fixes

* **cost:** count each review pass at its reply cap, up to four times the old estimate per batch ([68c8285](https://github.com/nicolacarkaxhija/delta-peacock/commit/68c8285c4c8fe10874604033a0c955787ef5c6e5))
* **review:** bound the retry of a cap hit by review.maxOutputTokens ([978abe6](https://github.com/nicolacarkaxhija/delta-peacock/commit/978abe62c57ae9cb27909b795a643fcbf94b614c))
* **review:** name the output ceiling and give each cap constant its reason ([2c4e5c2](https://github.com/nicolacarkaxhija/delta-peacock/commit/2c4e5c2eecf3144a8727f41091e520f3f5859761))
* **review:** retry an output cap hit at twice the cap and size the cap per pass ([eae74f5](https://github.com/nicolacarkaxhija/delta-peacock/commit/eae74f5c100a34bd9fcc068cffb26d6a4022dbe8))
* **review:** retry an output cap hit at twice the cap and size the cap per pass ([3fa431d](https://github.com/nicolacarkaxhija/delta-peacock/commit/3fa431d15071c0eaebe0854b6691537b5ea7b04c))

## [0.10.0](https://github.com/nicolacarkaxhija/delta-peacock/compare/delta-peacock-v0.9.6...delta-peacock-v0.10.0) (2026-11-04)


### Features

* **backtest:** add an intake that turns the engine's false positives into cases ([a0750c1](https://github.com/nicolacarkaxhija/delta-peacock/commit/a0750c12ff10046ee4100f54998929968833e889))
* **review:** add a script that checks the vendored findings schema against the engine's ([cbc12f9](https://github.com/nicolacarkaxhija/delta-peacock/commit/cbc12f996139056f023057662ea253b5cf7b91b5))
* **review:** write findings for the editor and add the false positive intake ([2eeb930](https://github.com/nicolacarkaxhija/delta-peacock/commit/2eeb930a0d2302d84ddc78ad2c16fe9ad50542c5))
* **review:** write the findings file for the editor with --findings ([f6ad338](https://github.com/nicolacarkaxhija/delta-peacock/commit/f6ad3383eabfa68c8d652a3206bc894675a9a170))
* **review:** write the reviewer's own fingerprint and judge only the marked finding ([f19f933](https://github.com/nicolacarkaxhija/delta-peacock/commit/f19f93374abd524e603ee8821ed4ae690452eb73))


### Bug Fixes

* **review:** keep reply headroom in every batch and report unreadable replies per file ([68d791b](https://github.com/nicolacarkaxhija/delta-peacock/commit/68d791b2ed1af16738d0a9fff250a4091f92140d))
* **review:** record finding fingerprints, mask the patch and write an empty findings file first ([4933cd0](https://github.com/nicolacarkaxhija/delta-peacock/commit/4933cd0c7163cebe8fa02440cc5d669e1c57261d))
* **review:** write an empty findings file on early returns and check what a record names ([033ebe9](https://github.com/nicolacarkaxhija/delta-peacock/commit/033ebe9343c07434df13f99ec41df671ab118363))
* Split near-limit diffs into smaller review batches and report unreviewed files ([230f566](https://github.com/nicolacarkaxhija/delta-peacock/commit/230f5662331fb0a4f26f337a844f76bd24e65afb))

## [0.9.6](https://github.com/nicolacarkaxhija/delta-peacock/compare/delta-peacock-v0.9.5...delta-peacock-v0.9.6) (2026-10-30)


### Bug Fixes

* **review:** accept listed forms and keep tasks to major findings ([#34](https://github.com/nicolacarkaxhija/delta-peacock/issues/34)) ([2f302c9](https://github.com/nicolacarkaxhija/delta-peacock/commit/2f302c92f707eee3d6739005fce2279d9f1f276f))

## [0.9.5](https://github.com/nicolacarkaxhija/delta-peacock/compare/delta-peacock-v0.9.4...delta-peacock-v0.9.5) (2026-10-28)


### Bug Fixes

* **review:** accept axis tags the config builds in code and forms a Good example uses ([#32](https://github.com/nicolacarkaxhija/delta-peacock/issues/32)) ([2d682f1](https://github.com/nicolacarkaxhija/delta-peacock/commit/2d682f1155a0da7724efa63cda965a12b5b241e6))

## [0.9.4](https://github.com/nicolacarkaxhija/delta-peacock/compare/delta-peacock-v0.9.3...delta-peacock-v0.9.4) (2026-10-23)


### Bug Fixes

* **publish:** leave one line on a run without findings, naming commit and scope ([#30](https://github.com/nicolacarkaxhija/delta-peacock/issues/30)) ([6b3acf4](https://github.com/nicolacarkaxhija/delta-peacock/commit/6b3acf45bee6a64595418c1dc817bd975605a62a))

## [0.9.3](https://github.com/nicolacarkaxhija/delta-peacock/compare/delta-peacock-v0.9.2...delta-peacock-v0.9.3) (2026-10-22)


### Bug Fixes

* **model:** omit temperature for models that reject it ([#28](https://github.com/nicolacarkaxhija/delta-peacock/issues/28)) ([326f404](https://github.com/nicolacarkaxhija/delta-peacock/commit/326f404b4fa191ea69bc8cff1085e5b5ac2a8c06))

## [0.9.2](https://github.com/nicolacarkaxhija/delta-peacock/compare/delta-peacock-v0.9.1...delta-peacock-v0.9.2) (2026-10-15)


### Bug Fixes

* **model:** count failed attempts toward the cost cap and honour Retry-After ([ade9268](https://github.com/nicolacarkaxhija/delta-peacock/commit/ade9268b579a967cdd9bbc88bf3a478424341f58))
* **model:** ignore an empty Retry-After and count a failed ensemble member's tokens ([595c1be](https://github.com/nicolacarkaxhija/delta-peacock/commit/595c1be252da6b500488007ae3cbd807c9aecc71))
* **model:** pass the retry delay to ensemble members and name the fail default in the docs ([04ec8fa](https://github.com/nicolacarkaxhija/delta-peacock/commit/04ec8fa8b24c9ec047fedaaa9dd7bb7e134458ff))
* **model:** retry an unreachable model three times, then fail the review with the reason ([f27d611](https://github.com/nicolacarkaxhija/delta-peacock/commit/f27d611b74855a8d49c6d26fe872c063e9b68645))
* **model:** retry an unreachable model, then fail the review with the reason ([1d5c8e8](https://github.com/nicolacarkaxhija/delta-peacock/commit/1d5c8e8a14af39f7437445ce86a3f72068cc11bb))

## [0.9.1](https://github.com/nicolacarkaxhija/delta-peacock/compare/delta-peacock-v0.9.0...delta-peacock-v0.9.1) (2026-10-13)


### Bug Fixes

* **packs:** let a skip the configuration decides pass without a ticket ([0c95933](https://github.com/nicolacarkaxhija/delta-peacock/commit/0c95933180cab90491831951d0bddbf2d792b9fa))
* **review:** drop a finding that asks its line for text the line already holds ([2a4da25](https://github.com/nicolacarkaxhija/delta-peacock/commit/2a4da258b09541314b43750a3112f2b2accef734))
* **review:** drop findings that ask for text the line holds, with backtest cases from judged findings ([4cbdb21](https://github.com/nicolacarkaxhija/delta-peacock/commit/4cbdb21c2d304bf620696aaabea57f233847fa64))

## [0.9.0](https://github.com/nicolacarkaxhija/delta-peacock/compare/delta-peacock-v0.8.0...delta-peacock-v0.9.0) (2026-10-08)


### Features

* **scm:** link the guideline and the finding's comment in a Bitbucket task ([20b990f](https://github.com/nicolacarkaxhija/delta-peacock/commit/20b990fdf2d6a6be8c6ebd97181178ff4a34a7c5))
* **scm:** link ticket keys in comments, summaries and resolved traces ([96d04dd](https://github.com/nicolacarkaxhija/delta-peacock/commit/96d04ddca7858b62003eee9b1d6c4451d02b2811))

## [0.8.0](https://github.com/nicolacarkaxhija/delta-peacock/compare/delta-peacock-v0.7.0...delta-peacock-v0.8.0) (2026-10-08)


### Features

* **checks:** decide a guideline from the syntax tree ([f72e38b](https://github.com/nicolacarkaxhija/delta-peacock/commit/f72e38b652d3c645c4f1da4afa20a9d602c72a61))

## [0.7.0](https://github.com/nicolacarkaxhija/delta-peacock/compare/delta-peacock-v0.6.0...delta-peacock-v0.7.0) (2026-10-08)


### Features

* **review:** exclusions in the judge prompt ([a320aa2](https://github.com/nicolacarkaxhija/delta-peacock/commit/a320aa2d85e70ddee4c0d86291a387f7314d0325))


### Bug Fixes

* **review:** decide exclusions the same way every time ([a745939](https://github.com/nicolacarkaxhija/delta-peacock/commit/a7459392c0ed1ca7af8741b23bcf2d32dc7b0132))
* **review:** keep findings on changed lines only ([6517320](https://github.com/nicolacarkaxhija/delta-peacock/commit/65173205bb82b52663cec0336ffe0d3cd6b7a97d))

## [0.6.0](https://github.com/nicolacarkaxhija/delta-peacock/compare/delta-peacock-v0.5.0...delta-peacock-v0.6.0) (2026-10-08)


### Features

* **backtest:** count a finding a few lines beside the expected span with --anchor-window ([b06075f](https://github.com/nicolacarkaxhija/delta-peacock/commit/b06075f1d3343a030b5b9d5e79893fd6476258e3))
* **cost:** post and count the fact findings of a review the cost cap stops ([71a009d](https://github.com/nicolacarkaxhija/delta-peacock/commit/71a009d9785e55d242de14c1b06aca81eb45754a))
* **cost:** stop a review's model calls once their actual cost reaches the cap ([29e798c](https://github.com/nicolacarkaxhija/delta-peacock/commit/29e798c9dcb232abe77b4432ebe0ac7b1cd1f667))
* **review:** hold every finding against the exclusions its guideline lists ([513a85d](https://github.com/nicolacarkaxhija/delta-peacock/commit/513a85d55aacb9454b53ec34823412462c40c526))


### Bug Fixes

* **review:** name the exclusion check limits ([ce7919c](https://github.com/nicolacarkaxhija/delta-peacock/commit/ce7919c933caa92d5e6f3f06eb925814e8b7cf69))
* **review:** send each batch only its own files' context and cache the shared prompt prefix ([8c65fa9](https://github.com/nicolacarkaxhija/delta-peacock/commit/8c65fa95d55ab3e085c7a9564414c5f56b602fdc))

## [0.5.0](https://github.com/nicolacarkaxhija/delta-peacock/compare/delta-peacock-v0.4.0...delta-peacock-v0.5.0) (2026-10-07)


### Features

* **checks:** decide a guideline by a pattern over added lines ([9f136ea](https://github.com/nicolacarkaxhija/delta-peacock/commit/9f136eaf70e5d4c580c569fb80517a2d6e335b11))

## [0.4.0](https://github.com/nicolacarkaxhija/delta-peacock/compare/delta-peacock-v0.3.0...delta-peacock-v0.4.0) (2026-10-07)


### Features

* **scm:** link every commit, file, guideline and finding comment the reviewer writes ([980b9fa](https://github.com/nicolacarkaxhija/delta-peacock/commit/980b9fa44d813066569de92d5be52a0c7b94f4a5))


### Bug Fixes

* **scm:** name the short hash length ([cdb332c](https://github.com/nicolacarkaxhija/delta-peacock/commit/cdb332c3ff3f44eb9498355411f7539868a3e3c4))

## [0.3.0](https://github.com/nicolacarkaxhija/delta-peacock/compare/delta-peacock-v0.2.0...delta-peacock-v0.3.0) (2026-10-07)


### ⚠ BREAKING CHANGES

* **checks:** let a doc comment span lines under the comments check
* **checks:** address the undeclared tag sentence to the test author
* **checks:** name the web first form in the sentence the assertion check quotes

### Features

* **bench:** review a case with the packs its packs.json names ([18c66b5](https://github.com/nicolacarkaxhija/delta-peacock/commit/18c66b5220f7759b2cbd9bcb9d3b99ec2d53a0ac))
* **checks:** address the undeclared tag sentence to the test author ([46c391a](https://github.com/nicolacarkaxhija/delta-peacock/commit/46c391abc7d0abd9b28bae7e0b6f0f37c929f456))
* **checks:** let a doc comment span lines under the comments check ([c81f5bd](https://github.com/nicolacarkaxhija/delta-peacock/commit/c81f5bddc90a44f8cfe0eb0a63a4c69b5eaa7468))
* **checks:** name the web first form in the sentence the assertion check quotes ([845da96](https://github.com/nicolacarkaxhija/delta-peacock/commit/845da96796ccd5cc0644160fe976644e68147e74))
* **packs:** ship a commits pack for subjects, scope and change texts ([924a0d5](https://github.com/nicolacarkaxhija/delta-peacock/commit/924a0d598013755d5a5ba1f16764ae03873a2753))
* **packs:** ship a playwright pack and typescript rules that quote every static check sentence ([40f507c](https://github.com/nicolacarkaxhija/delta-peacock/commit/40f507cf9ea651a69e5f6f7790d837543b9ec381))


### Bug Fixes

* install production dependencies in the image without lifecycle scripts ([a66aab9](https://github.com/nicolacarkaxhija/delta-peacock/commit/a66aab9943ed5338161095f3946e45ca406ed4e1))

## [0.2.0](https://github.com/nicolacarkaxhija/delta-peacock/compare/delta-peacock-v0.1.13...delta-peacock-v0.2.0) (2026-10-01)


### Features

* **action:** composite GitHub Action wrapper ([9244436](https://github.com/nicolacarkaxhija/delta-peacock/commit/92444365a4deb964b2c25b632188dd0a9ee7b973))
* adjusted-line accounting and multi-fence json recovery ([4f74ee8](https://github.com/nicolacarkaxhija/delta-peacock/commit/4f74ee86af9bf028d7d4564d2648dcccb5d7ed04))
* agentic context tools riding the model tool loop ([548c561](https://github.com/nicolacarkaxhija/delta-peacock/commit/548c561027545b783ca5de37c93df287f8f44c3c))
* **ask:** terminal questions about the changeset, one-shot or a session ([c8de542](https://github.com/nicolacarkaxhija/delta-peacock/commit/c8de542f3abecd9405b580a91df64a898581d63c))
* **audit:** whole-tree review with baseline adoption ([be3eed5](https://github.com/nicolacarkaxhija/delta-peacock/commit/be3eed53d841954fd32ea16b8d369832aa1c8e0b))
* **backtest:** replay real pull requests against the human judgement ([9b262e5](https://github.com/nicolacarkaxhija/delta-peacock/commit/9b262e56c75505ba4f9484adfa91674cb47b1361))
* **backtest:** score the facts only mode in bench and backtest with --provider none ([60eff5e](https://github.com/nicolacarkaxhija/delta-peacock/commit/60eff5ea037cea303ac3d2b8c9221494eb8ce8d1))
* bedrock, openrouter and openai-compatible model adapters ([e01d89a](https://github.com/nicolacarkaxhija/delta-peacock/commit/e01d89a8924d99635fbd9f2072bfdcd1dacb53af))
* bench command over self-contained cases with seed discriminators ([886c353](https://github.com/nicolacarkaxhija/delta-peacock/commit/886c353885375bd7bff3557317e395e397978cad))
* bench variant comparison, platform-aware init and doctor nuance ([b4998d8](https://github.com/nicolacarkaxhija/delta-peacock/commit/b4998d8a99ff48e9127e77ef0574d4e0af10c010))
* **bench:** apply the structural verifier like a review does ([eafd4ff](https://github.com/nicolacarkaxhija/delta-peacock/commit/eafd4ff7fc2aa33852c388f118fe57940dcfcd1e))
* **bench:** compare plus-joined layered context variants ([26d3920](https://github.com/nicolacarkaxhija/delta-peacock/commit/26d3920dcf8c12955097175bf2801eda365d2cf2))
* benchmark scoring and harness with injected review function ([48076cc](https://github.com/nicolacarkaxhija/delta-peacock/commit/48076ccda37380b9e07be32e0c453e8ab9b0d49a))
* **bench:** min-f1 gate and a live smoke workflow ([19ba966](https://github.com/nicolacarkaxhija/delta-peacock/commit/19ba9663d4363d2dbe36d4d99bc49e2a6c30f12b))
* bitbucket cloud adapter passing the scm contract ([d53770a](https://github.com/nicolacarkaxhija/delta-peacock/commit/d53770a761dde9c235861db246a36001eb817392))
* **cache:** on-disk response cache for unchanged changesets ([91f406d](https://github.com/nicolacarkaxhija/delta-peacock/commit/91f406da0b3b87ca2a18d56cceb6ec44a13b91b0))
* **checks:** decide a number named as a timeout, delay, retry or limit without a model ([ff106dc](https://github.com/nicolacarkaxhija/delta-peacock/commit/ff106dc88acc12c15aa628238bfa960bd449fbf8))
* **checks:** inline timeouts, template attribute selectors and browser state reads ([3084edb](https://github.com/nicolacarkaxhija/delta-peacock/commit/3084edbc8b791c9f7c7c942d62e46972ee9e36c1))
* **checks:** quote the guideline sentence on every check finding ([18da6f5](https://github.com/nicolacarkaxhija/delta-peacock/commit/18da6f527649f49fe07c7161ece065346dd8015c))
* cli walking skeleton with version and help ([356fcf3](https://github.com/nicolacarkaxhija/delta-peacock/commit/356fcf3ca5e7145f52dfa5d30ae070743da4eaec))
* concurrent ensemble review with union dedup and judge fallback ([5f9fcc4](https://github.com/nicolacarkaxhija/delta-peacock/commit/5f9fcc40be7dc1a283c4c53306ae6e0d4e29737a))
* confidence filtering, general pass and proposed guidelines ([211286c](https://github.com/nicolacarkaxhija/delta-peacock/commit/211286cac25becf1965585b8ddb260c1a09247c3))
* confidence floor and general pass settings ([6eaaaee](https://github.com/nicolacarkaxhija/delta-peacock/commit/6eaaaee8cd08302c41ff16d434e43a5f3d7e7729))
* config command and testable cli runner ([4994e28](https://github.com/nicolacarkaxhija/delta-peacock/commit/4994e281404ec3e6b6f740ebb964f68f8265e867))
* **config:** add typed accessors for credentials and CI detection ([f67dd20](https://github.com/nicolacarkaxhija/delta-peacock/commit/f67dd203ecfe3b9e85733a051cff0045fc0c3393))
* **config:** review.packs setting ([b3a5401](https://github.com/nicolacarkaxhija/delta-peacock/commit/b3a5401840d6daa0187e2e55fde65ed2eaaa6a47))
* context strategy settings with repo map as the default ([51600fc](https://github.com/nicolacarkaxhija/delta-peacock/commit/51600fcc59a4468ac7c6b76e5edc88e162c88069))
* **context:** add AST-based scope enricher for changed lines ([5617c20](https://github.com/nicolacarkaxhija/delta-peacock/commit/5617c209ee99a42b4876da03653058c3651b4175))
* **context:** async-capable context port and an embedding seam ([934df46](https://github.com/nicolacarkaxhija/delta-peacock/commit/934df468092bd59cd05036a36ce6241d691b565b))
* **context:** boundary-aware retrieval chunking ([39f7b82](https://github.com/nicolacarkaxhija/delta-peacock/commit/39f7b82a9a9ae86c9872aac5ed3e168637fdc09d))
* **context:** compose layered strategies in priority order ([e83ee8a](https://github.com/nicolacarkaxhija/delta-peacock/commit/e83ee8a9de4175f45f4cb5c594c91e42253c5642))
* **describe:** marker-fenced pull request description section ([c8d7c3c](https://github.com/nicolacarkaxhija/delta-peacock/commit/c8d7c3c46f1ac05ce531aff5dd5db920b7fe5bc0))
* deterministic repo map context provider ([f431fbf](https://github.com/nicolacarkaxhija/delta-peacock/commit/f431fbf00bd6a4f95f75be4cea94e588e8ab211b))
* **diagnostics:** capture rejected-candidate payloads and add --explain-drops ([548afcb](https://github.com/nicolacarkaxhija/delta-peacock/commit/548afcbdd1291191554f11cd8cdcfeabacdef1db))
* **diagnostics:** record rejected-candidate payloads in the JSON report ([e1788eb](https://github.com/nicolacarkaxhija/delta-peacock/commit/e1788ebae624b5694c4800df61cdd679b0e0acc3))
* doctor validates config, git, guidelines, model and scm ([9ccdcf8](https://github.com/nicolacarkaxhija/delta-peacock/commit/9ccdcf8a12278b07c201e5287a5bc36dfc06bb3b))
* ensemble config surface with json env coercion ([bf5bd58](https://github.com/nicolacarkaxhija/delta-peacock/commit/bf5bd58d55352a69317b2da2279670c6fd40fbec))
* experimental lexical retrieval provider with a tree-keyed cache ([1b25d3c](https://github.com/nicolacarkaxhija/delta-peacock/commit/1b25d3c683e87700a52270724eb627f811b2323f))
* finding, gate and fingerprint domain core ([7c9a265](https://github.com/nicolacarkaxhija/delta-peacock/commit/7c9a265b9da24c4beb10ea86d9fd7af81fa33b7c))
* findings carry optional replacement suggestions ([1e35bec](https://github.com/nicolacarkaxhija/delta-peacock/commit/1e35bec96d2d5f540a7b2dab6cb9b52f183c208e))
* **fix:** apply report suggestions to the working tree or a patch ([e669024](https://github.com/nicolacarkaxhija/delta-peacock/commit/e66902478d15ab74f759bcc3f46c0ea6d0ecc2a5))
* github adapter with pagination and actionable error mapping ([891fcfe](https://github.com/nicolacarkaxhija/delta-peacock/commit/891fcfe1c60d6a84c6970d78292ec9ad17dd9e35))
* guideline loader with frontmatter contract and title derivation ([346e02f](https://github.com/nicolacarkaxhija/delta-peacock/commit/346e02f3b09a82f32fdceceb908980ee0ac08d14))
* guidelines from the target ref with scoping and lint ([bae0a5a](https://github.com/nicolacarkaxhija/delta-peacock/commit/bae0a5a07ab53e70f473c7d549bba7940c9c689b))
* guidelines ref setting with string source coercions ([37deed0](https://github.com/nicolacarkaxhija/delta-peacock/commit/37deed0c79f06bb91bc10d315466cdef98dc855d))
* **guidelines:** add 'local' ref to read guidelines from a filesystem dir ([8448fba](https://github.com/nicolacarkaxhija/delta-peacock/commit/8448fba04661757e64e7cda441bd72f83007d69e))
* **guidelines:** coverage stats with stale-scope detection ([d937646](https://github.com/nicolacarkaxhija/delta-peacock/commit/d937646c42830631fb3bc2a51e0446e4ce41470c))
* **guidelines:** import command for legacy corpora ([cb18f28](https://github.com/nicolacarkaxhija/delta-peacock/commit/cb18f281e82ea9296dff330c42694fe730b9fc7b))
* **guidelines:** lint warns on a guideline over the token budget ([a3b2be6](https://github.com/nicolacarkaxhija/delta-peacock/commit/a3b2be66460e44ba6945755dcadb28ec21a08b40))
* **guidelines:** make the missing-scope frontmatter contract configurable ([4205155](https://github.com/nicolacarkaxhija/delta-peacock/commit/42051554776c0af9e0546ea3f5bfd0552aac7fa9))
* **guidelines:** pack init command ([ee932db](https://github.com/nicolacarkaxhija/delta-peacock/commit/ee932dbad0be6261ef19f42bc34fc0a0c34c44bb))
* **guidelines:** pack lint on shared validation checks ([2bfb8d1](https://github.com/nicolacarkaxhija/delta-peacock/commit/2bfb8d19df7e7b8d34907e0060c4d8cbd8f436dc))
* **guidelines:** pack resolution and merge precedence ([3b2be24](https://github.com/nicolacarkaxhija/delta-peacock/commit/3b2be244a72907e60174bf3ad054606fad1c2436))
* hardened diff acquisition with fetch, anchor and filters ([b0b6780](https://github.com/nicolacarkaxhija/delta-peacock/commit/b0b6780170d0e848ec30eb38b7829f3dea1febe3))
* **harvest:** deterministic drafts from recurring uncited candidates (opt-in) ([ee13190](https://github.com/nicolacarkaxhija/delta-peacock/commit/ee13190cc2c66cc387d4dc4c9403e0e0b1f8dd7b))
* idempotent publication with fingerprint markers and status ([54f268f](https://github.com/nicolacarkaxhija/delta-peacock/commit/54f268f98ea18d2a299d12e2cbd331148af0a0d9))
* in-process cost guard with caps, counter and cost explorer source ([6648f9d](https://github.com/nicolacarkaxhija/delta-peacock/commit/6648f9d94e9aa11f861b952bdc7efae7a3e52c05))
* init scaffolds config, example guideline and ci snippet ([ddf4fae](https://github.com/nicolacarkaxhija/delta-peacock/commit/ddf4fae4ae61fde2bb551dc3dfbd445ec3c229ad))
* **init:** --starter seeds the corpus from a curated pack ([aa5befd](https://github.com/nicolacarkaxhija/delta-peacock/commit/aa5befd7ba634cb6da9bef5a7240e1c3cf05694e))
* **init:** gitlab ci detection and snippet, docs cover the third adapter ([d648d2a](https://github.com/nicolacarkaxhija/delta-peacock/commit/d648d2ae724009a31cbc02b424e0e6a23041afd9))
* **init:** guided setup walkthrough behind --walkthrough ([0a87920](https://github.com/nicolacarkaxhija/delta-peacock/commit/0a87920e473ec01894c0efc107fd42725cc16c8e))
* layered config loader with aggregate errors and credential guard ([94e8b58](https://github.com/nicolacarkaxhija/delta-peacock/commit/94e8b584ba8478a462d3cc57d0a3a33773205246))
* **learn:** harvest team reactions into guideline drafts ([6be8b35](https://github.com/nicolacarkaxhija/delta-peacock/commit/6be8b35c7b9187b8dc8c34965facc48dcd153aae))
* merge-base diff engine with ref safety ([e34d00e](https://github.com/nicolacarkaxhija/delta-peacock/commit/e34d00ebc8c8ccafcc4cb365a4e29ff30aa42df0))
* model port with anthropic adapter behind a fetch seam ([cfdf4bd](https://github.com/nicolacarkaxhija/delta-peacock/commit/cfdf4bd5bfede8f35d5f622ef677114e3a9709f3))
* observation kind with capped severity that never gates ([980376d](https://github.com/nicolacarkaxhija/delta-peacock/commit/980376dac973f444e760931ac720176e75024b22))
* **output:** sarif and gitlab code quality artifacts ([c5fdb4d](https://github.com/nicolacarkaxhija/delta-peacock/commit/c5fdb4d4f35822142e5468c758b6379f77e8c3ac))
* **packs:** ship curated security and typescript seed packs ([a69739b](https://github.com/nicolacarkaxhija/delta-peacock/commit/a69739b2998f8ff0a71526fa4eb57ce780b81bf4))
* project context and tools flow through the review pipeline ([7a67c3f](https://github.com/nicolacarkaxhija/delta-peacock/commit/7a67c3fefee9d8704ab4c33f430d235af989b37e))
* **prompt:** teach the reviewer about redactions and literal grounding ([7b218aa](https://github.com/nicolacarkaxhija/delta-peacock/commit/7b218aa5fd91b5d45b72b9e7346cb88a96893673))
* **rag:** embeddings retrieval backend behind an embedding port ([c7f0967](https://github.com/nicolacarkaxhija/delta-peacock/commit/c7f09675b014287db92136c684511a0ed251c7c8))
* **rag:** persistent cross-run embedding index ([8983373](https://github.com/nicolacarkaxhija/delta-peacock/commit/898337353c49b44260ba1cbe3bbca93a9bd00fac))
* redaction pattern config with json env coercion ([08c5c87](https://github.com/nicolacarkaxhija/delta-peacock/commit/08c5c8710ef3be9e8fc0c32e943da8d3c300c157))
* **redact:** widen built-in shapes and add opt-in strict mode ([c28e151](https://github.com/nicolacarkaxhija/delta-peacock/commit/c28e151d0d4ab432308cdb14711ed70b79a8bc97))
* **report:** findings carry the flagged line's text as a fix anchor ([89b8db2](https://github.com/nicolacarkaxhija/delta-peacock/commit/89b8db23b9a5a0f99c3d7fe58f1fe4931f2036f7))
* review blocks on budget before any model call and records spend ([6e8ec1d](https://github.com/nicolacarkaxhija/delta-peacock/commit/6e8ec1d6aeee140e98ff001447a424edd72800b7))
* review command honors diff hardening end to end ([0a811af](https://github.com/nicolacarkaxhija/delta-peacock/commit/0a811af07725511f8ad26f4a8c68fa176cba3657))
* review command wired end to end with gate exit codes ([e62d958](https://github.com/nicolacarkaxhija/delta-peacock/commit/e62d958157793e44967a00a9f4d98a37829ba475))
* review config gains fetch, anchor, path filter and size settings ([2b19700](https://github.com/nicolacarkaxhija/delta-peacock/commit/2b1970095a525779225e4bbca30eb66c1934a38b))
* review judges by target-ref guidelines filtered to the change ([b2c7de8](https://github.com/nicolacarkaxhija/delta-peacock/commit/b2c7de846704040f336d96b510093a1ecb63696c))
* review pipeline runs the ensemble and attributes member usage ([4cab168](https://github.com/nicolacarkaxhija/delta-peacock/commit/4cab16818523618473921b1d072892e5f8a6164b))
* review prompt, tolerant parser, renderer and json report ([e0aa3c1](https://github.com/nicolacarkaxhija/delta-peacock/commit/e0aa3c138a8dbae066d0638030255e50bcd21836))
* review publishes to the scm behind a hard dry-run guarantee ([18253c6](https://github.com/nicolacarkaxhija/delta-peacock/commit/18253c68e7c536e7536e9e31dd552e04b2908abf))
* review redacts the diff and reports counts ([00f0e84](https://github.com/nicolacarkaxhija/delta-peacock/commit/00f0e84ed812e9cde7ce6a1d309a0cd03a402b32))
* **review:** baseline file for accepted legacy findings ([af3e519](https://github.com/nicolacarkaxhija/delta-peacock/commit/af3e5198f4c991b375a6b0ac075d05115c200164))
* **review:** bootstrap an empty corpus into guideline drafts ([7633391](https://github.com/nicolacarkaxhija/delta-peacock/commit/76333917fdefcdc95c91bf83bab81a9872c0e750))
* **review:** calibration pass with a full audit trail ([3fe01fa](https://github.com/nicolacarkaxhija/delta-peacock/commit/3fe01fac30d516f1e4a8888e70d09586926e7976))
* **review:** candidate gates and matcher catalog for mechanical guidelines ([480f2a6](https://github.com/nicolacarkaxhija/delta-peacock/commit/480f2a6409222d51b167a403a1263b14c9a963b2))
* **review:** drop findings whose structural claim the AST contradicts ([e96ef35](https://github.com/nicolacarkaxhija/delta-peacock/commit/e96ef358570165b24cf2669e9985c87c1c4e37ba))
* **review:** fall back to facts only when the model cannot run and ask for a person's approval ([27c8855](https://github.com/nicolacarkaxhija/delta-peacock/commit/27c8855a6a0e6418f1c1179cb649095086c11701))
* **review:** full_files context, verified guideline quotes, plain statuses and bitbucket tasks ([8859aa1](https://github.com/nicolacarkaxhija/delta-peacock/commit/8859aa1b33ed5b446383bc63463c161e35a09146))
* **review:** linter-overlap awareness without parsing configs ([39a3420](https://github.com/nicolacarkaxhija/delta-peacock/commit/39a3420cc902e0262a6e9db78f2f2b71146f004a))
* **review:** output language for finding prose ([bf942f7](https://github.com/nicolacarkaxhija/delta-peacock/commit/bf942f7f3c8e5d814cf00f803c0862e807eb83fe))
* **review:** prompt budget ledger with ordered degradation ([117713d](https://github.com/nicolacarkaxhija/delta-peacock/commit/117713da5ba0f96f407676895202c8ab3b6cbeb2))
* **review:** review facts only with model provider none and leave each judgement to a person ([c465a48](https://github.com/nicolacarkaxhija/delta-peacock/commit/c465a486ddd006e2d0b50802efc549aab58e02ff))
* **review:** stable prompt prefix and deterministic scope enforcement ([bd3e22d](https://github.com/nicolacarkaxhija/delta-peacock/commit/bd3e22dd276c331b658a991ee1c2e5a64ec3c51e))
* **review:** staged mode for pre-commit hooks ([4b1344e](https://github.com/nicolacarkaxhija/delta-peacock/commit/4b1344e9997087b1a7e753cdc02e36a1e577f267))
* scm api diff fallback with degraded-mode notices ([537a941](https://github.com/nicolacarkaxhija/delta-peacock/commit/537a941b2a1be4a7d68d8f853270e07324520e29))
* scm port and provider config with dry-run setting ([9d31d7b](https://github.com/nicolacarkaxhija/delta-peacock/commit/9d31d7b2e841ef4d1b088c8b39aaf7d250d98b99))
* **scm:** bitbucket code insights with commentless publication ([edb921d](https://github.com/nicolacarkaxhija/delta-peacock/commit/edb921dbdbfbd5b57929552343f5397c535e834a))
* **scm:** comment signals — reactions and replies on past reviewer comments ([1b53583](https://github.com/nicolacarkaxhija/delta-peacock/commit/1b535835b5ad58ee4d1ad4850d09cb29956aff78))
* **scm:** gitlab adapter ([29046b6](https://github.com/nicolacarkaxhija/delta-peacock/commit/29046b65234684369dae4ffa55f5921677cc196b))
* **scm:** markerless bitbucket comments, display name and plainer review wording ([fe44b73](https://github.com/nicolacarkaxhija/delta-peacock/commit/fe44b73d5c4957b77d9526acfbad980fc40bb425))
* **scm:** pull request author handle on every adapter ([06e682c](https://github.com/nicolacarkaxhija/delta-peacock/commit/06e682cd3e21194184c2eb4d259c9fcbf80c496c))
* **scm:** pull request text read and update on every adapter ([3d76aab](https://github.com/nicolacarkaxhija/delta-peacock/commit/3d76aaba4b80ca4c1aa1da151363552c48b71073))
* secret and pii redaction with extensible patterns ([802321f](https://github.com/nicolacarkaxhija/delta-peacock/commit/802321f1f88f5a9aec27a5addbb43fa4c07a0174))
* severity scale and config schema with cross-field rules ([6c94ca5](https://github.com/nicolacarkaxhija/delta-peacock/commit/6c94ca52159d4f3e3dec39eff161947b26936749))
* **stats:** attribute ledger records to pull request, scope and model, price per model id ([c189c66](https://github.com/nicolacarkaxhija/delta-peacock/commit/c189c66c31150789f5923970e332890df4f45399))
* **stats:** opt-in per-contributor ledger, normalized and honest ([8ebd9a9](https://github.com/nicolacarkaxhija/delta-peacock/commit/8ebd9a9c3b16fd92865e834d0ad0f64aa91a3c49))
* **waive:** a CLI to insert an in-code waiver, sibling of fix ([d9bedba](https://github.com/nicolacarkaxhija/delta-peacock/commit/d9bedbaded002a986ea7fadc729f43971664584f))
* **waiver:** excuse a matching finding from the gate, reported not silent ([dc68683](https://github.com/nicolacarkaxhija/delta-peacock/commit/dc68683c6fb41c33a2e675db85f1caff4c946304))
* **waiver:** parse and match in-code waiver directives ([0655bfb](https://github.com/nicolacarkaxhija/delta-peacock/commit/0655bfba043bdea9591a1d0b22bad43c95e1c0db))
* **waiver:** record waived findings in the report ([9ebddaf](https://github.com/nicolacarkaxhija/delta-peacock/commit/9ebddaf32aec5e6933e9ba4b8af394d92aacfb66))


### Bug Fixes

* anchor reviews fall back to full when target commits merged in ([88d3637](https://github.com/nicolacarkaxhija/delta-peacock/commit/88d36370b589bf412afca6035ee22a819a957a99))
* bearer redaction stays within one line ([cecf861](https://github.com/nicolacarkaxhija/delta-peacock/commit/cecf861cf270b71c3c7da0fe1cddc4e18abcc516))
* **bench:** build the same review input as audit does ([9fe8d79](https://github.com/nicolacarkaxhija/delta-peacock/commit/9fe8d79a0c3bf3cabceae83972603bd1cf35b8fa))
* **bench:** don't abort the whole corpus over one crashed case ([01e94ef](https://github.com/nicolacarkaxhija/delta-peacock/commit/01e94efbefbe79c2a5c67fdaca3cbc92913571a0))
* **bench:** route requests through the shared context+tools path ([c0bef5a](https://github.com/nicolacarkaxhija/delta-peacock/commit/c0bef5ab59e26a2eb19a4f7741c699f1714842a9))
* **bitbucket:** send the absolute url and refname the build status API requires ([160191a](https://github.com/nicolacarkaxhija/delta-peacock/commit/160191aaed4893340c94c9de7b5cb3dd1c1bc669))
* **checks:** static checks decide comment, number and copy facts, release 0.1.13 ([#83](https://github.com/nicolacarkaxhija/delta-peacock/issues/83)) ([7f4fdf0](https://github.com/nicolacarkaxhija/delta-peacock/commit/7f4fdf01cec70d219f56ee9e2f604cc2a9b85696))
* collision-safe markers, last-line matching and all-clear reconciliation ([68171cc](https://github.com/nicolacarkaxhija/delta-peacock/commit/68171cc63a428b7ce682865207fa9268eb8fd5d5))
* config problems aggregate across credential guard and schema ([90313aa](https://github.com/nicolacarkaxhija/delta-peacock/commit/90313aa3ed9898441d10be1b5c6fda8bc97aaf44))
* **config:** require baseUrl for every openai-compatible model ref ([3f0435d](https://github.com/nicolacarkaxhija/delta-peacock/commit/3f0435d50aeb52c9af46510c4d089c742a54c7ea))
* **context:** refuse symlinks and paths resolving outside the checkout in read_file_range ([477a402](https://github.com/nicolacarkaxhija/delta-peacock/commit/477a402bb2e9871d972b4965dd0c7870758aee62))
* **cost:** price each planned diff batch as its own call ([205608a](https://github.com/nicolacarkaxhija/delta-peacock/commit/205608a9812872cb527742a961dc244a3868929f))
* docs checker ignores code fences and enforces single registry entry ([cbaa6fb](https://github.com/nicolacarkaxhija/delta-peacock/commit/cbaa6fb0686b6cbe24bc59188ef5f8606a12626a))
* **domain:** key an observation's fingerprint on file+line+kind, not title ([7758b81](https://github.com/nicolacarkaxhija/delta-peacock/commit/7758b81698186cc58f7c90e4da739a0c692a6ac6))
* **fix:** match CRLF anchor text against the file's lines ([f42bc33](https://github.com/nicolacarkaxhija/delta-peacock/commit/f42bc33a66037ba37fec70e5a8d0a180c4f44d44))
* **git:** do not re-prefix a target that already names a remote ref ([3b2bcb7](https://github.com/nicolacarkaxhija/delta-peacock/commit/3b2bcb7ea33a5c70c2487aafe097acac7bc38d09))
* **git:** scope the SCM-API diff fallback to a shallow or absent clone ([dae23ea](https://github.com/nicolacarkaxhija/delta-peacock/commit/dae23ea5d685d4e1263fae0248d3625c602fef5a))
* guidelines directory absence is a tool error ([a822ca1](https://github.com/nicolacarkaxhija/delta-peacock/commit/a822ca162059dc6869be61208388949552cd20ae))
* **guidelines:** accept language as an alias for languages ([eb31b04](https://github.com/nicolacarkaxhija/delta-peacock/commit/eb31b04897dd7fc250227e474695514ccbaa9622))
* **lockfile:** back off with a real timer instead of busy-spinning ([a413bd4](https://github.com/nicolacarkaxhija/delta-peacock/commit/a413bd460e7797a88c43245f6280b0895f1318d6))
* **lock:** reclaim stale locks and never write unlocked ([222c3d4](https://github.com/nicolacarkaxhija/delta-peacock/commit/222c3d4ab86b1f59122474ec75e44781ceecccef))
* **model:** cap reply length, aligned with the cost estimate ([0cce81c](https://github.com/nicolacarkaxhija/delta-peacock/commit/0cce81cacd272f2a14fa23bb101dc83838104bec))
* **model:** force a final answering step once the agentic tool rounds are spent ([128f076](https://github.com/nicolacarkaxhija/delta-peacock/commit/128f076ac24ab3e4ad6295a2c4601dd99206eaaf))
* **model:** pin sampling temperature to zero by default ([dafe365](https://github.com/nicolacarkaxhija/delta-peacock/commit/dafe365d190ce37b8e426232eb46a5e7a0004182))
* pinned guideline refs never fall back and quoted paths survive ([dd81181](https://github.com/nicolacarkaxhija/delta-peacock/commit/dd8118174af19cc0b589907bdb7fd5d0eeda6d71))
* **review:** budget context per batch instead of dropping it for all ([2855a65](https://github.com/nicolacarkaxhija/delta-peacock/commit/2855a658148cdacdc242d88c3a6e9d9b45685606))
* **review:** cap batches by file count and tokens, not just the window ([71482e4](https://github.com/nicolacarkaxhija/delta-peacock/commit/71482e40611e630b7cba9a23d35e6ef50c7ef267))
* **review:** dedupe findings within a single model reply, not just across batches ([58dc024](https://github.com/nicolacarkaxhija/delta-peacock/commit/58dc0244df09ca16d548457b28441bb256028fcb))
* **review:** don't drop the whole review over one unparseable batch ([4ac0fe5](https://github.com/nicolacarkaxhija/delta-peacock/commit/4ac0fe517a6b23fb88a8feb1247ba9be54bdf15b))
* **review:** follow constants to their reason, drop unfit tags, check rerun cleanup ([8008711](https://github.com/nicolacarkaxhija/delta-peacock/commit/8008711df952ad5f10f75b0dddcd87f879430a02))
* **review:** ground findings in fetched files, quoted lines and declared tags ([dbb8950](https://github.com/nicolacarkaxhija/delta-peacock/commit/dbb89504386d0fb42a63128eb9a659f08b4afe1d))
* **review:** keep valid findings past a malformed or truncated element ([eb6c507](https://github.com/nicolacarkaxhija/delta-peacock/commit/eb6c507b68703af39611f04898de90d3506ac5cc))
* **review:** log context and spend, fit tags by description, keep resolved traces ([a5c4c2a](https://github.com/nicolacarkaxhija/delta-peacock/commit/a5c4c2a1546d9542834c081164d3fcf9d01adec5))
* **review:** make calibration advisory-only per ADR 0008 ([a9eb7fe](https://github.com/nicolacarkaxhija/delta-peacock/commit/a9eb7fe137e3008be6319de2e5a2c091dcd0677c))
* **review:** pack batches to fit their own context budget ([ec9fe95](https://github.com/nicolacarkaxhija/delta-peacock/commit/ec9fe952840564b9fa159a880cfd49b84733e993))
* **review:** relocate findings to the line their own snippet is on ([5664b60](https://github.com/nicolacarkaxhija/delta-peacock/commit/5664b60d00cd2379f7910a783b329cdac0dc9b0f))
* **review:** stop relocated findings piling onto one line ([01c148e](https://github.com/nicolacarkaxhija/delta-peacock/commit/01c148e8244bf6b53c59ab94482ec7e89919f0db))
* **scm:** make publishReview the single dry-run choke point ([8103f09](https://github.com/nicolacarkaxhija/delta-peacock/commit/8103f09c61be4b586bd9719b7de46ef595196161))
* **scm:** markerless bitbucket inline comments and describe section ([d2c721b](https://github.com/nicolacarkaxhija/delta-peacock/commit/d2c721b976d3f910238573190e6d53f8e5ca8391))
* **scm:** one severity scale on bitbucket, annotations and texts alike ([57b2db8](https://github.com/nicolacarkaxhija/delta-peacock/commit/57b2db89340f72308728fefed3af32e569631d42))
* **site:** close head and open body so prettier parses the landing page ([56e7654](https://github.com/nicolacarkaxhija/delta-peacock/commit/56e76541dcdf4ab123a987c2dfe138781c46dd40))
* spend counter survives concurrent writers ([af8dcc1](https://github.com/nicolacarkaxhija/delta-peacock/commit/af8dcc1c09d8f93b806aa1102abdbed18446afb1))
* strip a stray control byte from the fingerprint source ([1080daa](https://github.com/nicolacarkaxhija/delta-peacock/commit/1080daa137a18cde293d51b4d9225f91d79dcfc8))
* total ensemble failure names each member's reason ([8df86c1](https://github.com/nicolacarkaxhija/delta-peacock/commit/8df86c15826bb9dac85f46fe60b0ebb20a5a8733))
* traversal-proof file reads, trusted-only rag cache, resilient walkers ([9a88351](https://github.com/nicolacarkaxhija/delta-peacock/commit/9a88351df6b15dd028e30d4efa1b06c5df328ffc))

## 0.1.13 (2026-09-28)

Mechanical facts are decided by static checks, never by the model: the replay of this repository's own pull requests 52 to 82 and the consumer's pull request 73 showed wrong dash, line count, number and copy findings and missed ones.

### Bug Fixes

- A guideline that says every sentence of a check word for word is checked by it without a binding in `review.checks`; an explicit binding still wins. A model can no longer call a comma, a semicolon or parentheses a dash, or miss a comment that spans lines.
- New `numbers` check for guidelines on timeouts, delays, retry counts, limits and thresholds: inline numbers (template expressions, regex quantifiers and shell defaults included) and named numeric constants in TypeScript, JavaScript and shell. Zero, one, unit factors, list indexes, formatting arguments and names that state a conversion are no candidates; the judge names each number's kind, reads every comment next to a named constant, and lets one settle it only when it gives a cause for the amount rather than naming what the value counts. A comment sentence that ties the value to a document, URL or standard it names, or says what a smaller or larger value fails, settles the constant as a fact, without a model call.
- New `rows` check for data rows: a test that repeats another test but for its literals is a copy; one test body looped over rows is never one.

## 0.1.12 (2026-09-28)

A finding from a static check now shows which rule it applies, as a model finding does.

### Features

- Every check declares the guideline sentence it enforces, one per kind of candidate, and each finding it produces quotes it: a `Guideline: ...` line under the reason in the comment, the end of the Code Insights annotation, and `guidelineQuote` on the stats ledger's finding line. Model findings get the same line.
- At startup the review confirms that each bound guideline says its check's sentences word for word; a missing sentence stops the run with a configuration error before any model call or post, and `doctor` fails with the same message.

## 0.1.11 (2026-09-26)

Three misses from the Bitbucket consumer's pull requests 39 and 44 close in the static checks, not in the prompt.

### Features

- `timeouts` check for a no inline timeouts guideline: `waitForTimeout(...)`, a sleep helper or `setTimeout` with a literal number, and a `timeout`, `delay` or `intervals` option holding a literal number or a local numeric constant. The fix names the repository's `timeouts` file, or a web first wait for a sleep.
- `selectors` reads template literal selectors: an attribute selector such as `[data-ref="${title}"]` is CSS, `[data-testid^="..."]` or a `hookAttribute()` prefix is a test id prefix with a `getByTestId` regex as the fix, and a derived hook built with a `suffix` now needs the same reason comment as any CSS.
- `assertions` flags an awaited page object method inside `expect` whose body reads the browser, such as a cookie lookup, and direct `cookies()`, `evaluate()`, `storageState()` and `boundingBox()` reads, with `expect.poll` as the fix.

### Bug Fixes

- One comment above a run of multi-line declarations covers each of them, as it already did for single line ones.

## 0.1.10 (2026-09-26)

One severity scale on Bitbucket: a QA reads the same word in the annotation table, the report card, the summary, the status and the comment.

### Bug Fixes

- Code Insights annotations map BLOCKER and CRITICAL to CRITICAL, MAJOR to HIGH, MINOR to MEDIUM and INFO to LOW; a MAJOR finding showed as MEDIUM before.
- On Bitbucket the report card, its counts, the summary comment, the commit status, the comment headings and the tasks use the annotation words: `1 finding: 1 high. Blocked: a high finding must be resolved.` The gate, the JSON report and the stats ledger keep the reviewer's scale, and an earlier comment heading is rewritten in place on the next run.
- A gate line with one blocking finding reads `Blocked: a major finding must be resolved.`

## 0.1.9 (2026-09-26)

Mechanical guidelines move from the model to static checks: the checks find the lines, the model judges only the ones that turn on prose, and every fix comes from a catalog. Seventeen replayed pull requests, three repeats each: no wrong finding, no drift, every expected finding with its expected fix.

### Features

- `review.checks` binds a guideline id to a static check: `selectors`, `comments`, `assertions` or `tags`. A checked guideline yields findings only on the added lines its check flags; a finding the open review reports under it is dropped as `checked`. See the static checks guide.
- `selectors` flags a `.locator(...)` whose selector is CSS, a plain test id wrapped in CSS, or test ids joined into a CSS list, when no comment on the line, above it, above its statement, heading its group, in the enclosing doc comment or on a used constant's declaration gives a reason. A helper call with a `suffix` builds a derived hook getByTestId cannot read and is no candidate.
- `comments` flags a comment that spans lines, uses a dash as punctuation, or tells the story of the change; `assertions` flags a snapshot read inside `expect` or passed to its matcher, following a page object method to its body; `tags` flags an undeclared tag in the tag option and a tag in the title.
- Measured facts become findings without a model call. A CSS selector near a comment that names no reason, and a comment that may narrate, go to a judge that may drop the candidate only by copying the guideline sentence and a listed comment. An unreadable verdict is asked once more with the same request; a second one leaves no finding and counts as `errors.judgeFailed` in the stats ledger.
- Titles, bodies, quoted sentences and suggestions come from a catalog per shape: `getByTestId('id')` for a test id, one `getByTestId` regex or `or()` for a list, the web first matcher for what was read (`toHaveURL`, `toBeVisible`, `toHaveText`, `toHaveCount`), the tag list without an undeclared tag. The judge's own reason joins only when it names no other matcher or locator.
- `backtest` replays real pull requests through the review command and fails on a wrong finding, drift across repeats, a missing log line, a rerun cleanup fault, or recall under the stored baseline.
- Ledger records carry the pull request, its conventional scope and type, and the model id; `cost.rates` prices each model id on its own.

### Bug Fixes

- A reason on a constant's declaration covers its uses, and a feature tag that shares no word with the test is dropped as unfit.
- A fixed finding resolves its task before its comment is rewritten to the resolution trace, instead of deleting the comment and failing on the task.
- The log names the context strategies used and prints the spend line.

## 0.1.8 (2026-09-25)

Three wrong findings from the second and third reviewed pull requests on the Bitbucket consumer, a context strategy, plain commit statuses and pull request tasks.

### Features

- `full_files` context strategy: the whole post-change text of every changed text file goes into the prompt under `context.maxTokens`, smallest first, the largest truncated with a marker; deleted, binary, oversized and out-of-tree paths are skipped. It layers through `context.providers`, for example `[full_files, agentic]`.
- Commit status descriptions open with the verdict in one plain line: `Passed. No findings in 4 changed files.`, `3 findings, 1 major. See the comments.`, `Passed. No reviewable files in this change.`, `Skipped. The monthly cost cap is reached.`, `Failed. The review could not complete: <reason>.` The status keeps its name from `review.displayName`.
- A run the cost guard stops now says so on the pull request: the summary opens with `The review was skipped: <reason>.` and the status fails unless `gate.failOn` is `none`.
- `scm.tasks` (Bitbucket, default off): one pull request task per posted finding, attached to its comment. The reviewer never opens a second task for a finding, resolves its own task once the anchored line changed, and does not post again a finding whose task a person resolved.

### Bug Fixes

- Every violation quotes in `guidelineQuote` the guideline sentence it applies; a finding whose quote is not in the guideline (after whitespace, emphasis and wrapping quotes are ignored) is dropped as `misquoted` and counted as a reviewer error in the stats ledger and the report. This stops rules the guideline never states, such as a semicolon ban read into "commas or colons, not dashes".
- A suggestion keeps every piece of information of the line it replaces; shortening a comment may not drop its reason.
- A reason comment counts on the flagged line, the line above, or the doc comment of the enclosing declaration or of the group of declarations it heads; the reviewer no longer asks for it to move.
- A reply that writes `null` for an optional field (`"suggestion": null`) no longer loses the finding as malformed.

### Benchmark

- A case with no guidelines of its own uses a shared `bench/guidelines` folder beside `cases/`. An expected finding may require words in the suggestion (`suggestionIncludes`).
- `bench` runs the ensemble and the calibration pass when they are configured, retries an unreadable reply once like a review does, reads declared tags from the case's `files/` tree, and records tokens per model and dropped misquotes per case in the report.

### Documentation

- The monthly cap in CI: the counter restarts with every pipeline run, `spendSource: aws-cost-explorer` needs `ce:GetCostAndUsage`, and a Bitbucket Downloads counter is sketched as an option.
- Pull request tasks and the host rules that make them blocking: Bitbucket's merge check for resolved tasks, GitHub's required conversation resolution.

## 0.1.7 (2026-09-25)

Root causes of the first reviewed pull requests on a Bitbucket consumer, each with a contract test.

### Bug Fixes

- The answering step after the last tool round sees the fetched files. Bedrock drops every tool call and result from a step that declares no tools, so the model answered from memory and invented a tag. That step is now one plain message: the review prompt, every fetched result as data, and the instruction that no further tool calls are allowed. The captured 0.1.4 reply fixture proves the request carries all six results.
- Every finding quotes its source line (`quote`). The reviewer looks the line up in the file at the reviewed commit and moves the finding there. A quote that is missing, absent from the file or found on several lines puts the finding in the summary with a note, never on a line it may not mean, and an Insights annotation on its file only. A suggestion replaces exactly the quoted line or is left out with a note. This replaces the backtick snippet relocation.
- Code that a guideline's own Good example shows verbatim is never a finding under that guideline; the prompt says so for structural matches too. A suggestion that names a tag the repository does not declare, or imports a file or package the repository does not have, is left out with a note.
- The declared feature tags and axis tags of the reviewed repository's `test-runner.config.ts` go into the prompt as the only tags that exist. The file is read as text, never run; `review.repoConfigPath` names another file, and an empty value turns it off.
- A reply with no JSON is asked once more, tools off, with the fetched files as text. If that fails too, or the model call fails, the summary says `The review could not complete: <reason>.` and the commit status fails, instead of the step exiting with no word on the pull request.
- `delta-peacock.config.yaml` is read from the target branch whenever the host names it (`DELTA_PEACOCK_REVIEW_TARGET` or `--target`), like the guidelines, so a pull request cannot loosen its own review. The working tree serves while the target has no config yet, and `DELTA_PEACOCK_CONFIG_FROM=source` keeps it for local runs.

### Wording

- One summary template for every outcome, opening with its verdict and no heading: `No issues found in this change.`, `Nothing in scope was changed.`, `The review could not complete: <reason>.`, or a count line with one line per finding. The display name stays in the commit status and the Insights report title only.
- Where an Insights card carries the result (Bitbucket), a run without findings posts no summary comment and only turns an earlier summary clean; `review.summaryWhenClean: true` posts it anyway.
- Finding titles and reasons lose dashes as punctuation, a trailing guideline id and openers such as "According to the guideline". The `Not posted` footnote names only what was actually held back.

### Documentation

- CI recipes: verify a committed release tarball against the checksum file from the target branch.

## 0.1.6 (2026-09-25)

### Bug Fixes

- Bitbucket shows no `<!-- delta-peacock:... -->` text anywhere. Inline comments are matched by author, file, line and the guideline id in their first line; a finding that persists updates its comment in place, and several findings on one line with one guideline keep their own comments across re-runs and reorders instead of being rewritten.
- A finding that is gone resolves its Bitbucket thread when someone replied, rather than deleting the discussion; it is deleted otherwise. A thread someone resolved is left alone and its finding is not posted again.
- `describe` on Bitbucket fences its section with a visible `### Change summary` heading and a closing `_Generated summary; replaced on every run._` line. A section written by an earlier version with hidden markers is replaced in place; GitHub and GitLab keep the hidden markers.

### Developer experience

- The fake Bitbucket refuses any comment or description write that contains `<!--`, so every Bitbucket test enforces the markerless contract.

## 0.1.5 (2026-09-25)

### Features

- `review.displayName` (default `Code review`) names the summary heading, the commit status on every host and the Bitbucket Code Insights report title, so the tool's own name never reaches the pull request's readers. `review.guidePath` (default `docs/reviews.md`) is linked from a blocked summary when the file exists.
- The summary reads `No issues found in this change.` when clean, otherwise a count line (`2 findings: 1 major, 1 minor`) and one line per finding. The gate appears only when it blocks (`Blocked: 1 major finding must be resolved.`); the commit status description says the same.
- Inline comments open with the severity as a bold word and the guideline id linked to `<guidelinesDir>/<id>.md` on the target branch, give the reason in at most two sentences, and fence a suggested change (one-click `suggestion` on GitHub, a plain block on Bitbucket).
- Code Insights publish by default on Bitbucket (`scm.codeInsights: false` opts out): the display name as title, `PASSED` or `FAILED`, a total plus per-severity counts, and one annotation per finding linked to its guideline. All-clear runs publish the report too.

### Bug Fixes

- Bitbucket printed the hidden `<!-- delta-peacock:... -->` markers as text. There the reviewer now recognises its own comments by author (the token's user) plus their fixed first line and posts no marker; a repository access token, which cannot call `GET /user`, learns its user from a draft comment deleted at once. Pre 0.1.5 summaries and inline comments are replaced in place, never duplicated. GitHub and GitLab keep the marker.
- `learn` and `stats --backfill` read the new comment format and Bitbucket's unmarked comments.
- An all-clear run honours `scm.comments: false`.

### Notices

- The GitHub status context and the GitLab status name change from `delta-peacock` to the display name; update a required status check that names the old one.

## 0.1.4 (2026-09-25)

### Bug Fixes

- The agentic context no longer ends a review mid-investigation: once `context.maxToolRounds` is spent the model gets one more step with tools switched off and is told to answer. Haiku 4.5 on a real Bitbucket pull request used all six rounds on tool calls, so the reply was prose with no JSON and the review failed with `every batch's reply failed to parse`.
- The reply parser takes the first findings object from anywhere in the reply, skipping braces in surrounding prose, and accepts a bare array of findings, fenced or not. An empty array inside prose never reads as a clean review.

### Developer experience

- `DELTA_PEACOCK_DUMP_REPLY=<file>` appends each raw model reply, step by step, as one JSON line.

## 0.1.3 (2026-09-25)

### Bug Fixes

- The Bitbucket build status carries the absolute `url` the real API requires (the pipeline run from `BITBUCKET_BUILD_NUMBER`, `BITBUCKET_WORKSPACE` and `BITBUCKET_REPO_SLUG`, else the pull request page) plus `name` and `refname`, so the POST no longer answers 400; unmapped SCM errors now quote the response body.

## 0.1.2 (2026-09-25)

### Features

- `bench` applies the structural verifier like `review` does, reading each case's `files/` tree. The seed packs carry no scope-shaped rule.
- The npm tarball bundles every runtime dependency at its lockfile version and installs offline with `--ignore-scripts`. Build it with `pnpm pack:bundled`; the release workflow publishes that tarball.

### Bug Fixes

- `read_file_range` refuses symlinks and any path resolving outside the checkout, so a committed link to a file such as `/proc/self/environ` never reaches the model.
- The landing page closes `head` and opens `body`, so `pnpm format:check` passes.

### Developer experience

- Git hooks rerun `pnpm install` after a checkout or merge that changes `pnpm-lock.yaml`, and stay a no-op otherwise.
- A CodeTour (`.tours/getting-around.tour`) walks the review pipeline in the editor; `vsls-contrib.codetour` is a recommended extension.

### Documentation

- README, guides and the landing page match the current CLI; the release checklist runs the reference bench and the offline tarball check instead of the live-smoke dispatch.

## 0.1.1 (2026-09-23)

### Tests

- Branch coverage gate restored: 95.56% of branches against the 95% gate, up from 93.99%.

## 0.1.0 (2026-09-23)

First npm release.

### Features

- `delta-peacock` CLI: `review`, `audit`, `describe`, `ask`, `fix`, `waive`, `learn`, `stats`, `guidelines`, `doctor`, `init`, `bench`, `config`.
- Guideline-anchored findings: each finding cites a markdown guideline and inherits its severity; the gate is a deterministic exit code (`0` pass, `1` tool error, `2` gate failure).
- Guidelines read from the merge target so a pull request cannot weaken them.
- SCM adapters for GitHub, GitLab and Bitbucket Cloud plus local mode, with idempotent fingerprinted comments and Bitbucket Code Insights.
- Model providers: Anthropic, Amazon Bedrock, OpenRouter and any OpenAI-compatible host, with multi-model ensemble review.
- Reports as JSON, SARIF 2.1.0 and GitLab Code Quality.
- Cost guard with per-review and monthly caps, secret and PII redaction, response cache, `--dry-run` guarantee.
- Curated starter packs (`security`, `typescript`) and the config JSON Schema ship in the package.

### Requirements

- Node.js 22.12 or newer.
