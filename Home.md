He borrado la carpeta node_modules, he hecho un npm install --force y luego
npm install @angular/material @angular/cdk

y me sigue diciendo esto:

0 verbose cli C:\Program Files\nodejs\node.exe C:\Program Files\nodejs\node_modules\npm\bin\npm-cli.js
1 info using npm@10.7.0
2 info using node@v22.2.0
3 silly config:load:file:C:\Program Files\nodejs\node_modules\npm\npmrc
4 silly config:load:file:C:\Projects\BFF\POC-OmegaConsole\BffOmegaClient\.npmrc
5 silly config:load:file:C:\Users\EXMA1460\.npmrc
6 silly config:load:file:C:\Users\EXMA1460\AppData\Roaming\npm\etc\npmrc
7 verbose title npm install @angular/material @angular/cdk
8 verbose argv "install" "@angular/material" "@angular/cdk"
9 verbose logfile logs-max:10 dir:C:\Users\EXMA1460\AppData\Local\npm-cache\_logs\2025-03-04T14_06_59_424Z-
10 verbose logfile C:\Users\EXMA1460\AppData\Local\npm-cache\_logs\2025-03-04T14_06_59_424Z-debug-0.log
11 silly logfile start cleaning logs, removing 1 files
12 silly logfile done cleaning log files
13 silly idealTree buildDeps
14 silly fetch manifest @angular/cdk@^19.2.1
15 http fetch GET 200 https://registry.npmjs.org/@angular%2fcdk 641ms (cache hit)
16 silly fetch manifest @angular/common@^19.2.0
17 http fetch GET 200 https://registry.npmjs.org/@angular%2fcommon 37ms (cache hit)
18 silly fetch manifest @angular/core@^19.2.0
19 http fetch GET 200 https://registry.npmjs.org/@angular%2fcore 2080ms (cache updated)
20 silly fetch manifest rxjs@~7.8.0
21 http fetch GET 200 https://registry.npmjs.org/rxjs 374ms (cache updated)
22 silly fetch manifest zone.js@~0.15.0
23 http fetch GET 200 https://registry.npmjs.org/zone.js 175ms (cache updated)
24 silly fetch manifest @angular/material@^19.2.1
25 http fetch GET 200 https://registry.npmjs.org/@angular%2fmaterial 59ms (cache hit)
26 silly fetch manifest @angular/forms@^19.2.0
27 http fetch GET 200 https://registry.npmjs.org/@angular%2fforms 40ms (cache hit)
28 silly fetch manifest @angular/platform-browser@^19.2.0
29 http fetch GET 200 https://registry.npmjs.org/@angular%2fplatform-browser 29ms (cache hit)
30 silly fetch manifest @angular/animations@^19.2.0
31 http fetch GET 200 https://registry.npmjs.org/@angular%2fanimations 27ms (cache hit)
32 silly placeDep ROOT @angular/cdk@19.2.1 REPLACE for: bff-omega-client@0.0.0 want: ^19.2.1
33 silly placeDep ROOT @angular/material@19.2.1 REPLACE for: bff-omega-client@0.0.0 want: ^19.2.1
34 silly fetch manifest @angular/compiler-cli@^17.0.0
35 http fetch GET 200 https://registry.npmjs.org/@angular%2fcompiler-cli 1092ms (cache updated)
36 silly fetch manifest @angular/compiler@17.3.12
37 http fetch GET 200 https://registry.npmjs.org/@angular%2fcompiler 959ms (cache updated)
38 silly fetch manifest @angular/core@17.3.12
39 silly fetch manifest rxjs@7.8.1
40 silly fetch manifest zone.js@~0.14.0
41 silly fetch manifest typescript@>=5.2 <5.5
42 http fetch GET 200 https://registry.npmjs.org/typescript 1676ms (cache updated)
43 verbose stack Error: could not resolve
43 verbose stack     at PlaceDep.failPeerConflict (C:\Program Files\nodejs\node_modules\npm\node_modules\@npmcli\arborist\lib\place-dep.js:503:25)
43 verbose stack     at new PlaceDep (C:\Program Files\nodejs\node_modules\npm\node_modules\@npmcli\arborist\lib\place-dep.js:157:21)
43 verbose stack     at #buildDepStep (C:\Program Files\nodejs\node_modules\npm\node_modules\@npmcli\arborist\lib\arborist\build-ideal-tree.js:939:18)
43 verbose stack     at async Arborist.buildIdealTree (C:\Program Files\nodejs\node_modules\npm\node_modules\@npmcli\arborist\lib\arborist\build-ideal-tree.js:203:7)
43 verbose stack     at async Promise.all (index 1)
43 verbose stack     at async Arborist.reify (C:\Program Files\nodejs\node_modules\npm\node_modules\@npmcli\arborist\lib\arborist\reify.js:131:5)
43 verbose stack     at async Install.exec (C:\Program Files\nodejs\node_modules\npm\lib\commands\install.js:150:5)
43 verbose stack     at async module.exports (C:\Program Files\nodejs\node_modules\npm\lib\cli\entry.js:74:5)
44 verbose cwd C:\Projects\BFF\POC-OmegaConsole\BffOmegaClient
45 verbose Windows_NT 10.0.19045
46 verbose node v22.2.0
47 verbose npm  v10.7.0
48 error code ERESOLVE
49 error ERESOLVE could not resolve
50 error
51 error While resolving: @angular-devkit/build-angular@17.3.12
51 error Found: @angular/compiler-cli@19.2.0[2m[22m
51 error [2mnode_modules/@angular/compiler-cli[22m
51 error   [34mdev[39m @angular/compiler-cli@"^19.2.0" from the root project
51 error
51 error Could not resolve dependency:
51 error [95mpeer[39m @angular/compiler-cli@"^17.0.0" from @angular-devkit/build-angular@17.3.12[2m[22m
51 error [2mnode_modules/@angular-devkit/build-angular[22m
51 error   [34mdev[39m @angular-devkit/build-angular@"^17.3.12" from the root project
51 error
51 error Conflicting peer dependency: @angular/compiler-cli@17.3.12[2m[22m
51 error [2mnode_modules/@angular/compiler-cli[22m
51 error   [95mpeer[39m @angular/compiler-cli@"^17.0.0" from @angular-devkit/build-angular@17.3.12[2m[22m
51 error   [2mnode_modules/@angular-devkit/build-angular[22m
51 error     [34mdev[39m @angular-devkit/build-angular@"^17.3.12" from the root project
51 error
51 error Fix the upstream dependency conflict, or retry
51 error this command with --force or --legacy-peer-deps
51 error to accept an incorrect (and potentially broken) dependency resolution.
52 error
52 error
52 error For a full report see:
52 error C:\Users\EXMA1460\AppData\Local\npm-cache\_logs\2025-03-04T14_06_59_424Z-eresolve-report.txt
53 verbose exit 1
54 verbose code 1
55 silly unfinished npm timer reify 1741097221049
56 silly unfinished npm timer reify:loadTrees 1741097221068
57 silly unfinished npm timer idealTree:buildDeps 1741097221991
58 silly unfinished npm timer idealTree:node_modules/@angular-devkit/build-angular 1741097225773
59 error A complete log of this run can be found in: C:\Users\EXMA1460\AppData\Local\npm-cache\_logs\2025-03-04T14_06_59_424Z-debug-0.log
