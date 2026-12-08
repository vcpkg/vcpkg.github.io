# vcpkg website

## Requirements:
- Docker

## Build the website
To regenerate the website, run `scripts/rebuild.sh` from within the docker container defined by `.devcontainer/Dockerfile`:

```
docker build .devcontainer -t "vcpkg-io"
docker run --rm -it --mount "type=bind,source=.,target=/dst" "vcpkg-io" bash dst/scripts/rebuild.sh
```

The `rebuild.sh` script can be modified to build a specific commit in this repository. Alternatively, use `updateAndRebuild.sh` to use the current commit on https://github.com/microsoft/vcpkg 's master branch.

On Windows, the equivalent PowerShell scripts use the `-VcpkgRoot` parameter:

```powershell
.\scripts\rebuild.ps1 -VcpkgRoot D:\vcpkg
.\scripts\updateAndRebuild.ps1 -VcpkgRoot D:\vcpkg
```

## Start website
With Node.js installed, run `npm ci` and `npm start` from the repository root,
then open `http://localhost:8080`.

To run the preview in Docker instead:
```
docker run -it --mount type=bind,source=.,target=/dst "vcpkg-io" /bin/sh -c "cd /dst; npm ci"
docker run -p 127.0.0.1:8080:8080 -it --rm --mount type=bind,src=.,target=/dst vcpkg-io /bin/sh -c "cd /dst; npx --no-install serve --listen tcp://0.0.0.0:8080 --no-port-switching"
```

## Contributor Guidelines

We welcome contributions! To help maintain clarity and quality, please follow these guidelines:

- For visual or UI changes, you must include before and after screenshots in your pull request. This helps reviewers quickly understand the impact of your changes.
- If your PR claims to fix a bug, clearly describe:
  - What the bug was
  - How to reproduce it
  - Include screenshots or screen recordings that show the issue occurring, followed by the fix in action (where applicable).
- Keep commits focused and meaningful — avoid bundling unrelated changes in the same PR.
