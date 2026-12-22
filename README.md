Setup sbt
=========

This action enables `sbt` runner from GitHub Actions.

Usage
-----

Here's an example usage of setup-sbt action.

```yaml
env:
  JAVA_OPTS: -Xms2048M -Xmx2048M -Xss6M -XX:ReservedCodeCacheSize=256M -Dfile.encoding=UTF-8
steps:
- uses: actions/checkout@v6
- name: Setup JDK
  uses: actions/setup-java@v5
  with:
    distribution: temurin
    java-version: 17
    cache: sbt
- uses: sbt/setup-sbt@v1
- name: Build and test
  shell: bash
  run: sbt -v +test
```

`uses: sbt/setup-sbt@v1` makes `sbt` available on Linux, macOS, and Windows.

### Setting the runner version

The `sbt` runner is typically compatible with all modern sbt releases.
In the future, the launcher distributed by sbt 2.x may require JDK 17.

You can pin the `sbt` runner back to sbt 1.x to run JDK 8:

```yaml
env:
  JAVA_OPTS: -Xms2048M -Xmx2048M -Xss6M -XX:ReservedCodeCacheSize=256M -Dfile.encoding=UTF-8
steps:
- uses: actions/checkout@v6
- name: Setup JDK
  uses: actions/setup-java@v5
  with:
    distribution: zulu
    java-version: 8
    cache: sbt
- uses: sbt/setup-sbt@v1
  with:
    sbt-runner-version: 1.12.11
- name: Build and test
  shell: bash
  run: sbt -v +test
```

### Opting out of disk cache

By default setup-sbt enables the disk cache on sbt 2.x. This can be opted out as follows (`false` works as well):

```yaml
- uses: sbt/setup-sbt@v1
  with:
    disk-cache: off
- name: Build and test
  shell: bash
  run: sbt -v +test
```

### Keeping the disk cache up to date

By default (`disk-cache: weekly`), the disk cache key consists of the OS, the architecture, the JDK version, the Monday of the current week and a hash of the build definition. The first job that finishes saves the cache under that key, and as `actions/cache` doesn't save a cache whose key already exists, it then stays as it is until the next week or the next change to the build definition. That cache is also shared by all jobs, whatever they build.

With `disk-cache: default-branch`, every push to the default branch saves a new disk cache, and all other runs, such as pull requests, restore the most recent one:

```yaml
jobs:
  test:
    strategy:
      matrix:
        project: [core, server]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-java@v5
        with:
          distribution: temurin
          java-version: 17
      - uses: sbt/setup-sbt@v1
        with:
          disk-cache: default-branch
          disk-cache-key: ${{ github.job }}-${{ matrix.project }}
      - name: Build and test
        shell: bash
        run: sbt -v ${{ matrix.project }}/testFull
```

- Pushes to the default branch build without restoring a cache, so that each cache holds exactly what one build needs: sbt doesn't remove outdated entries from its disk cache, so restoring the previous cache before saving a new one would make it grow with every push. GitHub evicts the caches that aren't used anymore.
- Other runs restore the cache but don't save one: a cache saved by a pull request is only visible to that pull request, but counts towards the repository's cache quota.
- `disk-cache-key` adds a part to the key, both in this mode and in the weekly one. Set it to the job and matrix values when jobs build different parts of the project, so that each of them gets a cache with what it builds. When you use it, set it in every job of the repository that uses the disk cache, as the key without it is a prefix of the keys with it.

The disk cache also holds test results, so on sbt 2.x `test` skips the tests whose inputs didn't change since they last passed, in CI as well. If your tests depend on things sbt doesn't track as their inputs, such as databases or other external services, files outside the classpath or environment variables, use `testFull` to run all of them while still reusing the compilation results.

Why is this GitHub Action needed?
---------------------------------

The runner images on GitHub Action had long included `sbt` runner script. The [initial commit on actions/runner-images](https://github.com/actions/runner-images/pull/96) contains `images/linux/scripts/installers/sbt.sh`

### May 2024

However, the situation has changed in May 2024 when GitHub released the runner image for `macos-13` and `macos-14`, users noticed that they were missing the `sbt` runner script.

[actions/runner-images#9369](https://github.com/actions/runner-images/issues/9369) and [actions/runner-images#9837](https://github.com/actions/runner-images/issues/9837) confirmed that this was intentional:

> Thank you for such detail request. But currently we have no plans to add `sbt` on `macOS-13`/`macOS-14`.

Since GitHub Actions are extensible, we thought this providing a setup action would be convenient way to enable `sbt` again on all runner images.

### December 2024

The situation changed again in December 2024 when GitHub dropped sbt from `ubuntu-latest`. So now this same action is needed for Ubuntu-based builds, too.

License
-------

The scripts and documentation in this project are released under the [MIT License](LICENSE).
