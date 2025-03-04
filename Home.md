0 verbose cli C:\Program Files\nodejs\node.exe C:\Program Files\nodejs\node_modules\npm\bin\npm-cli.js
1 info using npm@10.7.0
2 info using node@v22.2.0
3 silly config:load:file:C:\Program Files\nodejs\node_modules\npm\npmrc
4 silly config:load:file:C:\Projects\BFF\POC-OmegaConsole\BffOmegaClient\.npmrc
5 silly config:load:file:C:\Users\EXMA1460\.npmrc
6 silly config:load:file:C:\Users\EXMA1460\AppData\Roaming\npm\etc\npmrc
7 verbose title npm install
8 verbose argv "install"
9 verbose logfile logs-max:10 dir:C:\Users\EXMA1460\AppData\Local\npm-cache\_logs\2025-03-04T12_34_48_256Z-
10 verbose logfile C:\Users\EXMA1460\AppData\Local\npm-cache\_logs\2025-03-04T12_34_48_256Z-debug-0.log
11 silly logfile start cleaning logs, removing 1 files
12 silly logfile done cleaning log files
13 silly idealTree buildDeps
14 silly fetch manifest @angular/compiler-cli@^19.0.0 || ^19.2.0-next.0
15 http fetch GET 200 https://registry.npmjs.org/@angular%2fcompiler-cli 3161ms (cache updated)
16 silly fetch manifest @angular/compiler@19.2.0
17 http fetch GET 200 https://registry.npmjs.org/@angular%2fcompiler 1851ms (cache updated)
18 silly fetch manifest @angular/core@19.2.0
19 http fetch GET 200 https://registry.npmjs.org/@angular%2fcore 1167ms (cache updated)
20 silly fetch manifest rxjs@7.8.1
21 http fetch GET 200 https://registry.npmjs.org/rxjs 361ms (cache updated)
22 silly fetch manifest zone.js@~0.15.0
23 http fetch GET 200 https://registry.npmjs.org/zone.js 179ms (cache updated)
24 silly fetch manifest typescript@>=5.5 <5.9
25 http fetch GET 200 https://registry.npmjs.org/typescript 1722ms (cache updated)
26 verbose stack Error: could not resolve
26 verbose stack     at PlaceDep.failPeerConflict (C:\Program Files\nodejs\node_modules\npm\node_modules\@npmcli\arborist\lib\place-dep.js:503:25)
26 verbose stack     at new PlaceDep (C:\Program Files\nodejs\node_modules\npm\node_modules\@npmcli\arborist\lib\place-dep.js:157:21)
26 verbose stack     at #buildDepStep (C:\Program Files\nodejs\node_modules\npm\node_modules\@npmcli\arborist\lib\arborist\build-ideal-tree.js:939:18)
26 verbose stack     at async Arborist.buildIdealTree (C:\Program Files\nodejs\node_modules\npm\node_modules\@npmcli\arborist\lib\arborist\build-ideal-tree.js:203:7)
26 verbose stack     at async Promise.all (index 1)
26 verbose stack     at async Arborist.reify (C:\Program Files\nodejs\node_modules\npm\node_modules\@npmcli\arborist\lib\arborist\reify.js:131:5)
26 verbose stack     at async Install.exec (C:\Program Files\nodejs\node_modules\npm\lib\commands\install.js:150:5)
26 verbose stack     at async module.exports (C:\Program Files\nodejs\node_modules\npm\lib\cli\entry.js:74:5)
27 verbose cwd C:\Projects\BFF\POC-OmegaConsole\BffOmegaClient
28 verbose Windows_NT 10.0.19045
29 verbose node v22.2.0
30 verbose npm  v10.7.0
31 error code ERESOLVE
32 error ERESOLVE could not resolve
33 error
34 error While resolving: @angular-devkit/build-angular@19.2.0
34 error Found: @angular/compiler-cli@18.2.13[2m[22m
34 error [2mnode_modules/@angular/compiler-cli[22m
34 error   [34mdev[39m @angular/compiler-cli@"^18.0.0" from the root project
34 error
34 error Could not resolve dependency:
34 error [95mpeer[39m @angular/compiler-cli@"^19.0.0 || ^19.2.0-next.0" from @angular-devkit/build-angular@19.2.0[2m[22m
34 error [2mnode_modules/@angular-devkit/build-angular[22m
34 error   [34mdev[39m @angular-devkit/build-angular@"^19.2.0" from the root project
34 error
34 error Conflicting peer dependency: @angular/compiler-cli@19.2.0[2m[22m
34 error [2mnode_modules/@angular/compiler-cli[22m
34 error   [95mpeer[39m @angular/compiler-cli@"^19.0.0 || ^19.2.0-next.0" from @angular-devkit/build-angular@19.2.0[2m[22m
34 error   [2mnode_modules/@angular-devkit/build-angular[22m
34 error     [34mdev[39m @angular-devkit/build-angular@"^19.2.0" from the root project
34 error
34 error Fix the upstream dependency conflict, or retry
34 error this command with --force or --legacy-peer-deps
34 error to accept an incorrect (and potentially broken) dependency resolution.
35 error
35 error
35 error For a full report see:
35 error C:\Users\EXMA1460\AppData\Local\npm-cache\_logs\2025-03-04T12_34_48_256Z-eresolve-report.txt
36 verbose exit 1
37 verbose code 1
38 silly unfinished npm timer reify 1741091688937
39 silly unfinished npm timer reify:loadTrees 1741091688946
40 silly unfinished npm timer idealTree:buildDeps 1741091689354
41 silly unfinished npm timer idealTree:node_modules/@angular-devkit/build-angular 1741091689355
42 error A complete log of this run can be found in: C:\Users\EXMA1460\AppData\Local\npm-cache\_logs\2025-03-04T12_34_48_256Z-debug-0.log
