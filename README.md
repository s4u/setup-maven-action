# Setup Maven Action
[![Test](https://github.com/s4u/setup-maven-action/actions/workflows/test.yml/badge.svg)](https://github.com/s4u/setup-maven-action/actions/workflows/test.yml)

This is composite action which help to prepare GitHub Actions environment for Maven build by calling:

- [actions/checkout](https://github.com/marketplace/actions/checkout)
- [actions/setup-java](https://github.com/marketplace/actions/setup-java-jdk)
- [actions/cache](https://github.com/marketplace/actions/cache)
- [stCarolas/setup-maven](https://github.com/marketplace/actions/setup-maven)
- [s4u/maven-settings-action](https://github.com/marketplace/actions/maven-settings-action)

:exclamation: You **should not** include above actions in your configuration - in other case  those will be **called twice**. :exclamation:

For default values you only need:

```yml
    steps:

      - name: Setup Maven Action
        uses: s4u/setup-maven-action@< version >

      - run: mvn -V ...
```

# Params mapping for sub actions

## checkout

| params                       | destination         | default                  |
|------------------------------|---------------------|--------------------------|
| checkout-enabled             | enabled             |  true                    |
| checkout-fetch-depth         | fetch-depth         |                          |
| checkout-submodules          | submodules          |                          |
| checkout-path                | path                |                          |
| checkout-ref                 | ref                 |                          |
| checkout-repository          | repository          | ${{ github.repository }} |
| checkout-token               | token               | ${{ github.token }}      |
| checkout-ssh-key             | ssh-key             |                          |
| checkout-persist-credentials | persist-credentials | false                    |
| checkout-lfs                 | lfs                 | false                    |

## setup-java

| params            | destination  | default |
|-------------------|--------------|---------|
| java-version      | java-version | 25      |
| java-distribution | distribution | zulu    |
| java-jdkFile      | jdk-file     |         |

## cache

A cache action is configured as:

```yaml
    - uses: actions/cache
      with:
        path: |
          ${{ inputs.cache-path }}
          ${{ inputs.cache-path-add }}
        key: ${{ inputs.cache-prefix }}${{ runner.os }}-jdk${{ inputs.java-version }}-${{ inputs.java-distribution }}-maven${{ inputs.maven-version }}-${{ hashFiles('**/pom.xml') }}
        restore-keys: ${{ inputs.cache-prefix }}${{ runner.os }}-jdk${{ inputs.java-version }}-${{ inputs.java-distribution }}-maven${{ inputs.maven-version }}-
```

So we can use for action:

| params         | description                                              |
|----------------|----------------------------------------------------------|
| cache-enabled  | enable cache. Default true                               |
| cache-save     | save cache after job. Default true; when false the cache is only restored with `actions/cache/restore`, e.g. for pull requests |
| cache-path     | default cache path for Maven with value ~/.m2/repository |
| cache-path-add | additional value for cache path                          |
| cache-prefix   | prefix value for `key` and `restore-keys` cache params   |
| cache-shared-key | `key` that can be shared by different jobs, to which the hash of all `pom.xml` files is appended; replaces the default key, including `cache-prefix` |
| cache-restore-keys | custom `restore-keys`; by default derived from the default key, or empty if `cache-shared-key` is set |

By default cache entries are specific to the operating system, JDK and Maven version. Use `cache-shared-key` and `cache-restore-keys` to
e.g. have several jobs reuse the cache entry saved by a single job:

```yaml
      - uses: s4u/setup-maven-action@< version >
        with:
          cache-shared-key: maven-repository-
          cache-restore-keys: maven-repository-
          cache-save: false # Omit in the job that saves the cache
```

| outputs   | description                                              |
|-----------|----------------------------------------------------------|
| cache-hit | `true` if a cache entry with exactly the requested `key` was restored; `false` if an entry was restored using `restore-keys`, nothing was restored, or the cache is disabled |

If `cache-hit` is `true`, then the cache is not saved after the job. Steps that only prepare its content can then be skipped:

```yaml
      - uses: s4u/setup-maven-action@< version >
        id: setup-maven

      - run: mvn dependency:go-offline
        if: steps.setup-maven.outputs.cache-hit != 'true'
```


## setup-maven

| params        | destination   | default |
|---------------|---------------|---------|
| maven-version | maven-version | 3.10.3  |

If the requested Maven version is not preinstalled on the runner, then it is downloaded once and cached with key
`${{ inputs.cache-prefix }}maven-${{ runner.os }}-${{ runner.arch }}-${{ inputs.maven-version }}`.
Of the cache params above, only `cache-enabled`, `cache-save` and `cache-prefix` apply to this cache entry. The `cache-hit` output does not cover it.

## maven-settings-action

| params                      | destination        |
|-----------------------------|--------------------|
| settings-servers            | servers            |
| settings-mirrors            | mirrors            |
| settings-properties         | properties         |
| settings-sonatypeSnapshots  | sonatypeSnapshots  |
| settings-proxies            | proxies            |
| settings-repositories       | repositories       |
| settings-pluginRepositories | pluginRepositories |
| settings-githubServer       | githubServer       |
| settings-path               | path               |

# Testing against different Maven versions

```yaml

jobs:
  build:
    runs-on: ubuntu-latest

    strategy:
      matrix:
        maven: [ '3.8.8', '3.9.8' ]

    name: Maven ${{ matrix.maven }} sample

    steps:

      - name: Setup Maven Action
        uses: s4u/setup-maven-action@< version >
        with:
          java-version: 8
          maven-version: ${{ matrix.maven }}

      - run: mvn -V ...
```

# Contributions

- Contributions are welcome!
- Give :star: - if you want to encourage me to work on a project
- Don't hesitate to create issues for new features you dream of or if you suspect some bug

# Project versioning

This project uses [Semantic Versioning](https://semver.org/).
We recommended using the latest and specific release version.

In order to keep your project dependencies up to date you can watch this repository *(Releases only)*
or use automatic tools like [Dependabot](https://docs.github.com/en/code-security/supply-chain-security/keeping-your-dependencies-updated-automatically/about-dependabot-version-updates).

# License

The scripts and documentation in this project are released under the [MIT License](LICENSE)
