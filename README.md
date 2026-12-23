# ING Scoop bucket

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
