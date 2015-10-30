Every student should have received a rostlab student account. If not, please create an issue for it.

With those credentials you can ssh-login on the student cluster (example `ssh <yourUsername>@i12k-biolab01.informatik.tu-muenchen.de`)

What you really need this access for is to check out the svn repositories. An example for `MD` (`MetaDisorder`):

```sh
svn co svn+ssh://<yourUsername>@i12k-biolab01.informatik.tu-muenchen.de/mnt/project/subversion/MD/trunk .
```

Just change `<yourUsername>` and the repository name for your corresponding one.

These are the so far accessible repository names:

* `snap2`
* `loctree3`
* `MD`
* `metastudent` -- **Note**: we're still trying to find the data repositories (should be `metastudent-data` and `metastudent-data-2`
* `SomeNA`
* **TMSEG** -- **Note**: sorry, we still couldn't find the repository. Searching...
* `reprof` -- **Note**: so far work with this until we find or in case we don't find at all `PROFsec`. Also compare the svn repository with the git one (https://github.com/martin-steinegger/reprof). If the code bases are the same or even if the git one is more recent, you're in luck and you just can copy that one.