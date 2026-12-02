# zenwave-releases: dual publication and fewer Central files

Status: in progress (2026-12-02). Owner decisions: memory `central-file-limit-plan`.

## Goal

Stay under the Maven Central monthly file-count limit without changing the SDK architecture.

- Every release is published from **one build** to Central and to `ZenWave360/maven-releases`
  (GitHub Pages, `https://www.zenwave360.io/maven-releases/`). Same build means identical bytes and signatures in both.
- Central gets only what Maven users need: Maven projects as today, Gradle/KMP projects only their `-jvm`
  publications. Root/metadata and `-js` publications go only to maven-releases.
- Only required files: `.asc` + md5 + sha1. No sha256/sha512, no checksums of `.asc`, no e2e module.
- maven-releases holds the latest release of each current artifact (copied from Central) and every future release.
  No older versions.

## Measured baseline (Central, latest releases)

| Project | Files per release today |
|---|---|
| zenwave-sdk | ~560 (24 per jar module: 4 base files x (file + asc + 4 checksums)) |
| dsl-kotlin (6 artifacts) | 480 (10 per base file: asc + 4 checksums + 4 checksums of the asc) |
| zenwave-architecture (12 artifacts) | 640 |
| asyncapi-parser-kmp | 160 |
| json-schema-ref-parser-kmp | 64 (already 4 per base file) |

Target: 4 files per base file, and for KMP only the `-jvm` artifact (5 base files = 20 files) per module.

## Tasks

### A. git-maven-publisher (`ivangsa/git-maven-publisher`)

- **A1 Release immutability.** With `allowReleases`, refuse to publish when any file of a non-SNAPSHOT version
  directory already exists on the branch (fail before the commit, nothing pushed). Retention (`keepSnapshots`,
  `keepVersions`, release-aware cleanup) must never touch a non-SNAPSHOT directory: add a test that proves it.
- **A2 Release history (follow-up, not now).** Release repositories could keep a normal commit history
  (fast-forward, no force push), so `main` of maven-releases could block force pushes. Today every publication is
  one parentless commit pushed with lease; A1 stops the plugin from overwriting a release, not a token holder.
- **A3 Docs.** README: releases go to maven-releases for now, Central later (owner option 3).
- **A4 Release 0.1.0** to maven-releases, bootstrapped with its own 0.1.0-SNAPSHOT. Owner triggers it.

### B. release-workflows (shared pipelines)

- **B1 (done) release-maven.yml.** Inputs `publish-git-releases` (default false), `git-releases-repository`
  (`https://github.com/zenwave360/maven-releases.git`), `git-releases-branch` (`main`), `git-releases-url`
  (`https://www.zenwave360.io/maven-releases/`), `git-publisher-version`; optional secret `GIT_PUBLISHER_TOKEN`.
  The git publication runs in the **same Maven invocation** as the Central deploy (`allowReleases=true`,
  `checksumAlgorithms=SHA-1,MD5`). No deviation. A `-SNAPSHOT` `git-publisher-version` (default `0.1.0-SNAPSHOT`)
  is resolved from `https://www.zenwave360.io/maven-snapshots/`; any other version from `git-releases-url`.
  Missing token fails the step before `mvn`.
- **B2 (done) release-gradle.yml.** Same inputs, same Gradle invocation as `publishToMavenCentral`. Plus input
  `central-publications` (full-match regex, Groovy `==~`, on publication names, e.g. `jvm`; empty = all): an init
  script sets `onlyIf false` on `PublishToMavenRepository` tasks whose repository name is `mavenCentral` and whose
  publication name does not match. vanniktech 0.37 writes those tasks into `build/publishing/mavenCentral` and zips
  that directory at the end of the build, so a skipped task is absent from the Portal bundle. The Git publication
  still receives every publication. No deviation.
  Checksums need no workflow change: vanniktech 0.37 already publishes only md5/sha1 and no checksums of `.asc`
  (json-schema-ref-parser-kmp 0.9.24 on Central, no extra config). Callers upgrade to 0.37 (C3).
- **B3 (done, passes)** Verified 2026-12-02: a Gradle JVM project with a repository holding only the `-jvm`
  artifacts (root modules removed, Central excluded for `io.zenwave360.*`) resolves `dsl-kotlin-jvm:1.11.0` and its
  runtime classpath; the `.module` link to the root is not followed. Original task: a Gradle consumer resolves `dsl-kotlin-jvm` from a repository that has no root module (Central after
  this change). If it fails, publish the root module to Central too, or drop the `-jvm` `.module` there.
- **B4 (done) Docs.** README + `git-publisher-token.md`: the token also needs Contents: write on `zenwave360/maven-releases`,
  and `main` of maven-releases must allow force pushes with lease the same way maven-snapshots does. No deviation.

### C. Callers

- **C1 zenwave-sdk.** `central-publishing-maven-plugin` `<checksums>REQUIRED</checksums>`; `e2e` not deployed;
  `release.yml` `publish-git-releases: true`; `jbang-catalog.json` adds the maven-releases repository.
- **C2 spring-modulith externalizer.** Same checksums change; `release.yml`.
- **C3 Gradle callers** (dsl-kotlin, json-schema-ref-parser-kmp, asyncapi-parser-kmp, zenwave-lsp,
  zenwave-architecture): vanniktech `com.vanniktech.maven.publish` 0.31/0.34 -> 0.37 (drop
  `SonatypeHost.CENTRAL_PORTAL`); `release.yml` with `publish-git-releases: true`, `central-publications: jvm`,
  token, new release-workflows pin.

### D. Infrastructure

- **D1 (done)** Create public repo `ZenWave360/maven-releases`, Pages from `main` `/`, `.nojekyll`,
  `.gitattributes` `* -text`.
- **D2 (done: 58 artifacts, 2211 files, 19 MB)** Copy the latest release of every current `io.zenwave360` artifact from Central (all files as they are on
  Central), plus artifact-level `maven-metadata.xml` and checksums. Skip `io/zenwave360/manifest` (renamed to
  architecture, files gone from Central).
- **D3** Owner: add `zenwave360/maven-releases` to the `GIT_PUBLISHER_TOKEN` fine-grained token.

## Not done here (owner supervises)

- The dsl-kotlin release with rules, the zenwave-sdk release.

## Known behaviour

- Git and Central are written in one build but are not atomic. Gradle: the Git push happens during the build, the
  Central upload when the build closes. Maven: Central deploy first, Git goal after. If one side fails, the version
  is burnt anyway (git tag exists, maven-releases refuses to overwrite it): release the next patch version.
- `e2e` (zenwave-sdk) is left out of the Central bundle but still goes to maven-releases (not counted by Central).
