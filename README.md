<div align="center">

<h1>ING for Scoop</h1>

**Install ING on Windows with Scoop.**

[Website](https://uniqueoss.com) · [Issues](https://github.com/uniqueopensource/scoop-ing/issues)

[![GitHub stars](https://img.shields.io/github/stars/uniqueopensource/scoop-ing?logo=github&label=stars&color=F5B301)](https://github.com/uniqueopensource/scoop-ing/stargazers)
[![License](https://img.shields.io/badge/license-Apache%202.0-2EA44F)](LICENSE)

</div>

The official UniqueOSS Scoop bucket for ING 0.1.2 (beta), a local requirement graph and change-impact planning tool.

## Install on Windows

With Scoop already installed as a standard user:

```powershell
scoop bucket add uniqueoss-ing https://github.com/uniqueopensource/scoop-ing.git
scoop install uniqueoss-ing/ing
ing --version
ing --help
```

Scoop installs the declared `main/python` dependency and checks the portable archive SHA-256. An ING Start Menu shortcut is included; graphical behavior is not qualified by this test. Remove ING with `scoop uninstall ing`.

Qualified on Windows x64 in a disposable standard-user account using the official Scoop installer, unchanged RemoteSigned policy, Python 3.15.3, exact portable payload, local Unicode-path CLI checks and uninstall. [Qualification run](https://github.com/uniqueopensource/ING/actions/runs/51353830550) tested this manifest in a local bucket; public-URL qualification is tracked separately.

This is a first-party independent bucket, not an entry in the Scoop Main or Extras repositories. Source: [uniqueopensource/ING](https://github.com/uniqueopensource/ING). License: Apache-2.0.

<!-- CONTRIBUTORS:START -->
<h2>Contributors <a href="https://github.com/uniqueopensource/scoop-ing/graphs/contributors"><img src="https://raw.githubusercontent.com/uniqueopensource/scoop-ing/main/.github/contributors/count.svg" alt="2" height="20" align="top"/></a></h2>
<p>
  <a href="https://github.com/KPhanindraReddy" title="KPhanindraReddy"><img src="https://raw.githubusercontent.com/uniqueopensource/scoop-ing/main/.github/contributors/kphanindrareddy.svg" width="40" height="40" alt="KPhanindraReddy"/></a>
  <a href="https://github.com/claude" title="claude"><img src="https://raw.githubusercontent.com/uniqueopensource/scoop-ing/main/.github/contributors/claude.svg" width="40" height="40" alt="claude"/></a>
</p>
<!-- CONTRIBUTORS:END -->
