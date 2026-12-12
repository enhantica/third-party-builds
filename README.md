# Third-party builds

Builds and copies of third-party tools that EasyDiffraction's CI downloads, kept here so a
release does not depend on an upstream server keeping a file in place.

Each workflow pins its sources by SHA-256 and publishes its output as a release in this
repository, with the checksum in the release notes. A published release is never replaced; a new
build gets a new tag.

| Build | Why it is here | Workflow |
| --- | --- | --- |
| Static Qt 6.9.3, macOS arm64 | Shared by the tool builds below; slow to build and rarely changes | `qt-static-macos.yml` |
| Qt Installer Framework 4.11.1, macOS arm64 | Qt's 4.11.1 macOS archive holds x86_64 binaries only | `qt-ifw-macos.yml` |

A tool workflow uses a static Qt only through the checksum committed in `pins/`, so committing
that file is what starts the tool build.

Sources and patches come from download.qt.io and are listed in each workflow. Qt Installer
Framework is licensed under the GPL 3.0 with the Qt Company GPL exception; its source is at
https://download.qt.io/official_releases/qt-installer-framework/.
