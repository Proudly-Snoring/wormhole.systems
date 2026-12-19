This project originates from [WormholeSystems/WormholeSystems](https://github.com/WormholeSystems/WormholeSystems) and is now maintained independently (see [Acknowledgement](readme.md#acknowledgement)).


## Branches

- `main` contains the latest code and is deployable in Proudly Snoring infrastructure.
- `feat/xxx` are features branches (where "xxx" is the name of the feature).
- `fix/xxx` contain fixes (where "xxx" is the name of the fix).

You must **never** push features/fixes to `main` directly: always go through a Pull Request.


## Development workflow

- Clone the repository (first time only):
  ```shell
  git clone git@github.com:Proudly-Snoring/wormhole.systems.git
  ```
- Create a new branch from `main`:
  ```shell
  git checkout main
  git pull
  git checkout -b feat/xxx # or fix/xxx
  ```
- Make your changes and commit them.
  Do not forget to test your change and run the automated tests.
- Push your branch:
  ```shell
  git push -u origin feat/xxx # or fix/xxx
  ```
- Open a [Pull Request](https://github.com/Proudly-Snoring/wormhole.systems/compare) from `feat/xxx` to `main`.

## Tests

Backend tests:
```shell
# Run all tests
php artisan test
# Run all tests in a file
php artisan test tests/Feature/ExampleTest.php
# Run a single test by name
php artisan test --filter=testName
```

Frontend tests:
```shell
npm run test
```

Linters:
```shell
vendor/bin/pint   # PHP
npm run lint      # npm (ESLint)
```

The CI runs the full test+linter suite on every push.
A failing test or lint error will block the PR.


## Release process

- Make sure all related features are merged on `main`.
- Thoroughly test from the `main` branch (do not forget to test the containers too).
- Create [a new release](https://github.com/Proudly-Snoring/wormhole.systems/releases/new) from `main`, giving it a tag following the [semantic versioning](https://semver.org/) convention (no leading `v`).

Publishing the release triggers [`.github/workflows/publish.yml`](.github/workflows/publish.yml), which builds the image from [`deploy/Dockerfile`](deploy/Dockerfile) and pushes it to `ghcr.io/proudly-snoring/wormhole.systems`, tagged with the release version. Once the workflow run is green, the new image is live on GHCR.

Marking the release as a **prerelease** on GitHub is what keeps it out of the way of production: the workflow then publishes the version tag only, and leaves `latest` pointing at the previous stable release. A normal release moves `latest` too.

See [`deploy/readme.md`](deploy/readme.md) for deployment details (incl. local testing of the image).

Notes:
- The workflow only ever *publishes* - it never runs migrations or touches a live deployment — that happens on the target server when the new image starts (`deploy/files/entrypoint.sh` runs `php artisan migrate --force`).
- The compose file in `deploy/` is part of the release too, even though only the image is pushed. The image's `CMD`, the entrypoint's role sentinel and the compose file assume each other, so a deployment should take both from the same release rather than bumping the image tag against an older checkout.
- GHCR packages pushed by a workflow's default token can start out private.
  The first time this workflow runs, check the package's visibility under the repo's **Packages** tab and set it to **Public** if needed — otherwise anonymous `docker pull` will fail.
  This is a one-time setting per package - it doesn't need repeating on later releases.
- The image is **not** domain-agnostic. `VITE_APP_NAME` and the browser-facing `VITE_REVERB_*` values are passed as build args (declared in the workflow's `env` block) and inlined into the JavaScript bundle by Vite, so the published image is specific to `mapper.prsn.online`. Changing any of them means editing that block and publishing a new release — cf. [Values baked into the image](deploy/architecture.md#values-baked-into-the-image).
