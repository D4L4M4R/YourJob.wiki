npm install @angular/forms me devuelve esto:

0 verbose cli C:\Program Files\nodejs\node.exe C:\Program Files\nodejs\node_modules\npm\bin\npm-cli.js
1 info using npm@10.7.0
2 info using node@v22.2.0
3 silly config:load:file:C:\Program Files\nodejs\node_modules\npm\npmrc
4 silly config:load:file:C:\Projects\BFF\POC-OmegaConsole\BffOmegaClient\.npmrc
5 silly config:load:file:C:\Users\EXMA1460\.npmrc
6 silly config:load:file:C:\Users\EXMA1460\AppData\Roaming\npm\etc\npmrc
7 verbose title npm install @angular/forms
8 verbose argv "install" "@angular/forms"
9 verbose logfile logs-max:10 dir:C:\Users\EXMA1460\AppData\Local\npm-cache\_logs\2025-03-04T13_56_42_757Z-
10 verbose logfile C:\Users\EXMA1460\AppData\Local\npm-cache\_logs\2025-03-04T13_56_42_757Z-debug-0.log
11 silly logfile start cleaning logs, removing 1 files
12 silly logfile done cleaning log files
13 silly idealTree buildDeps
14 silly fetch manifest @angular/forms@^19.2.0
15 http fetch GET 200 https://registry.npmjs.org/@angular%2fforms 2993ms (cache updated)
16 silly fetch manifest @angular/common@^19.2.0
17 http fetch GET 200 https://registry.npmjs.org/@angular%2fcommon 1455ms (cache updated)
18 silly fetch manifest @angular/core@^19.2.0
19 http fetch GET 200 https://registry.npmjs.org/@angular%2fcore 889ms (cache updated)
20 silly fetch manifest rxjs@~7.8.0
21 http fetch GET 200 https://registry.npmjs.org/rxjs 351ms (cache updated)
22 silly fetch manifest zone.js@~0.15.0
23 http fetch GET 200 https://registry.npmjs.org/zone.js 233ms (cache updated)
24 silly fetch manifest @angular/platform-browser@^19.2.0
25 http fetch GET 200 https://registry.npmjs.org/@angular%2fplatform-browser 690ms (cache updated)
26 silly fetch manifest @angular/animations@^19.2.0
27 http fetch GET 200 https://registry.npmjs.org/@angular%2fanimations 558ms (cache updated)
28 silly placeDep ROOT @angular/forms@19.2.0 REPLACE for: bff-omega-client@0.0.0 want: ^19.2.0
29 silly fetch manifest @angular/compiler-cli@^17.0.0
30 http fetch GET 200 https://registry.npmjs.org/@angular%2fcompiler-cli 473ms (cache updated)
31 silly fetch manifest @angular/compiler@17.3.12
32 http fetch GET 200 https://registry.npmjs.org/@angular%2fcompiler 430ms (cache updated)
33 silly fetch manifest @angular/core@17.3.12
34 silly fetch manifest rxjs@7.8.1
35 silly fetch manifest zone.js@~0.14.0
36 silly fetch manifest typescript@>=5.2 <5.5
37 http fetch GET 200 https://registry.npmjs.org/typescript 959ms (cache updated)
38 verbose stack Error: could not resolve
38 verbose stack     at PlaceDep.failPeerConflict (C:\Program Files\nodejs\node_modules\npm\node_modules\@npmcli\arborist\lib\place-dep.js:503:25)
38 verbose stack     at new PlaceDep (C:\Program Files\nodejs\node_modules\npm\node_modules\@npmcli\arborist\lib\place-dep.js:157:21)
38 verbose stack     at #buildDepStep (C:\Program Files\nodejs\node_modules\npm\node_modules\@npmcli\arborist\lib\arborist\build-ideal-tree.js:939:18)
38 verbose stack     at async Arborist.buildIdealTree (C:\Program Files\nodejs\node_modules\npm\node_modules\@npmcli\arborist\lib\arborist\build-ideal-tree.js:203:7)
38 verbose stack     at async Promise.all (index 1)
38 verbose stack     at async Arborist.reify (C:\Program Files\nodejs\node_modules\npm\node_modules\@npmcli\arborist\lib\arborist\reify.js:131:5)
38 verbose stack     at async Install.exec (C:\Program Files\nodejs\node_modules\npm\lib\commands\install.js:150:5)
38 verbose stack     at async module.exports (C:\Program Files\nodejs\node_modules\npm\lib\cli\entry.js:74:5)
39 verbose cwd C:\Projects\BFF\POC-OmegaConsole\BffOmegaClient
40 verbose Windows_NT 10.0.19045
41 verbose node v22.2.0
42 verbose npm  v10.7.0
43 error code ERESOLVE
44 error ERESOLVE could not resolve
45 error
46 error While resolving: @angular-devkit/build-angular@17.3.12
46 error Found: @angular/compiler-cli@19.2.0[2m[22m
46 error [2mnode_modules/@angular/compiler-cli[22m
46 error   [34mdev[39m @angular/compiler-cli@"^19.2.0" from the root project
46 error
46 error Could not resolve dependency:
46 error [95mpeer[39m @angular/compiler-cli@"^17.0.0" from @angular-devkit/build-angular@17.3.12[2m[22m
46 error [2mnode_modules/@angular-devkit/build-angular[22m
46 error   [34mdev[39m @angular-devkit/build-angular@"^17.3.12" from the root project
46 error
46 error Conflicting peer dependency: @angular/compiler-cli@17.3.12[2m[22m
46 error [2mnode_modules/@angular/compiler-cli[22m
46 error   [95mpeer[39m @angular/compiler-cli@"^17.0.0" from @angular-devkit/build-angular@17.3.12[2m[22m
46 error   [2mnode_modules/@angular-devkit/build-angular[22m
46 error     [34mdev[39m @angular-devkit/build-angular@"^17.3.12" from the root project
46 error
46 error Fix the upstream dependency conflict, or retry
46 error this command with --force or --legacy-peer-deps
46 error to accept an incorrect (and potentially broken) dependency resolution.
47 error
47 error
47 error For a full report see:
47 error C:\Users\EXMA1460\AppData\Local\npm-cache\_logs\2025-03-04T13_56_42_757Z-eresolve-report.txt
48 verbose exit 1
49 verbose code 1
50 silly unfinished npm timer reify 1741096603330
51 silly unfinished npm timer reify:loadTrees 1741096603336
52 silly unfinished npm timer idealTree:buildDeps 1741096603628
53 silly unfinished npm timer idealTree:node_modules/@angular-devkit/build-angular 1741096610879
54 error A complete log of this run can be found in: C:\Users\EXMA1460\AppData\Local\npm-cache\_logs\2025-03-04T13_56_42_757Z-debug-0.log
