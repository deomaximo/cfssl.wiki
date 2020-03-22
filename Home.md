Error running it

2020-03-22T15:22:40.3683416Z ##[group]Run go build -v .
2020-03-22T15:22:40.3683642Z [36;1mgo build -v .[0m
2020-03-22T15:22:40.3720641Z shell: /bin/bash -e {0}
2020-03-22T15:22:40.3720779Z env:
2020-03-22T15:22:40.3720910Z   GOROOT: /opt/hostedtoolcache/go/1.13.9/x64
2020-03-22T15:22:40.3721038Z ##[endgroup]
2020-03-22T15:22:40.3888897Z build .: cannot find module for path .
2020-03-22T15:22:40.3904739Z ##[error]Process completed with exit code 1.
2020-03-22T15:22:40.4053156Z Post job cleanup.
2020-03-22T15:22:40.5075682Z [command]/usr/bin/git version
2020-03-22T15:22:40.5125040Z git version 2.25.1
2020-03-22T15:22:40.5159100Z [command]/usr/bin/git config --local --name-only --get-regexp core\.sshCommand
2020-03-22T15:22:40.5201475Z [command]/usr/bin/git submodule foreach --recursive git config --local --name-only --get-regexp 'core\.sshCommand' && git config --local --unset-all 'core.sshCommand' || :
2020-03-22T15:22:40.5482580Z [command]/usr/bin/git config --local --name-only --get-regexp http\.https\:\/\/github\.com\/\.extraheader
2020-03-22T15:22:40.5527408Z http.https://github.com/.extraheader
2020-03-22T15:22:40.5528159Z [command]/usr/bin/git config --local --unset-all http.https://github.com/.extraheader
2020-03-22T15:22:40.5561947Z [command]/usr/bin/git submodule foreach --recursive git config --local --name-only --get-regexp 'http\.https\:\/\/github\.com\/\.extraheader' && git config --local --unset-all 'http.https://github.com/.extraheader' || :
2020-03-22T15:22:40.5960831Z Cleaning up orphan processes
