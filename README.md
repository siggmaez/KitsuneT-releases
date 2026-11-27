# KitsuneT releases

Releases of KitsuneT for KitsuStore. KitsuStore reads them through the GitHub API.

Each release: the tag is the version (`2.4.0` or `v2.4.0`), with any of these files:

| file | what |
| --- | --- |
| `KitsuneT.apk` | the whole mod, installed as it is |
| `KitsuneT.mpatch` | the patch, applied to the original kept on the phone |
| `KitsuneT.json` | for the patch: `{"base_name", "base_sha256", "base_size", "result_size"}` |

Hashes are taken from GitHub's own asset digest. Mark a release as pre-release to make it a beta.
