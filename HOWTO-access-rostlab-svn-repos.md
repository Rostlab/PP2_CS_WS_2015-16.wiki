Every student should have received (or had already) a rostlab student account. If not, please create an issue for it and assign to @jmcejuela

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
* `TMSEG` -- Already on github! [See this repo](https://rostlab.org/owiki/index.php/Tmseg) and [rostlab's open wiki page](https://rostlab.org/owiki/index.php/Tmseg)
* `reprof` -- **Note**: so far work with this until we find or in case we don't find at all `PROFsec`. Also compare the svn repository with the git one (https://github.com/martin-steinegger/reprof). If the code bases are the same or even if the git one is more recent, you're in luck and you just can copy that one.
* `ConSurf` -- This tool in particular is not ours. We will move it anyway because it's useful for Rostlab and the original authors may be thankful. I don't know where the code is. You must research that. Start here [ConSurver Server](http://consurf.tau.ac.il/). If you don't find the original source code repository, please let me know: @jmcejuela

_--> Beware of googling your packages and searching more info on the rostlab open wiki or PredictProtein.org_

## Troubleshooting

Possible issues you may encounter and how to resolve them:

* **cannot set LC_CTYPE locale**:

```
svnserve: warning: cannot set LC_CTYPE locale
svnserve: warning: environment variable LC_CTYPE is UTF-8
svnserve: warning: please check that your locale name is correct
```

For me this work (Unix): `export LC_ALL=C` (you can put it in your `.bashrc` file). More info on this [stackoverflow question](http://stackoverflow.com/questions/11300633/svn-cannot-set-lc-ctype-locale)

* **ssh prompts you the password twice**: for me even with the correct password, the first time I type it in I get rejected. The second time it works... Whatever.

* **Killed by signal 15.**: despite the access actually working, you may still get that weird apparent error. [See this for how to fix it](http://serverfault.com/questions/120886/i-get-killed-by-signal-15-when-im-using-svn)

_In case you encounter other problems, please share your solutions_ 