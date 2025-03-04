0 verbose cli C:\Program Files\nodejs\node.exe C:\Program Files\nodejs\node_modules\npm\bin\npm-cli.js
1 info using npm@10.7.0
2 info using node@v22.2.0
3 silly config:load:file:C:\Program Files\nodejs\node_modules\npm\npmrc
4 silly config:load:file:C:\Projects\BFF\POC-OmegaConsole\BffOmegaClient\.npmrc
5 silly config:load:file:C:\Users\EXMA1460\.npmrc
6 silly config:load:file:C:\Users\EXMA1460\AppData\Roaming\npm\etc\npmrc
7 verbose title npm install @angular/material @angular/cdk
8 verbose argv "install" "@angular/material" "@angular/cdk"
9 verbose logfile logs-max:10 dir:C:\Users\EXMA1460\AppData\Local\npm-cache\_logs\2025-03-04T12_27_30_951Z-
10 verbose logfile C:\Users\EXMA1460\AppData\Local\npm-cache\_logs\2025-03-04T12_27_30_951Z-debug-0.log
11 silly logfile start cleaning logs, removing 1 files
12 silly logfile done cleaning log files
13 silly idealTree buildDeps
14 silly fetch manifest @angular/material@*
15 http fetch GET 200 https://registry.npmjs.org/@angular%2fmaterial 3328ms (cache miss)
16 silly fetch manifest @angular/cdk@*
17 http fetch GET 200 https://registry.npmjs.org/@angular%2fcdk 983ms (cache miss)
18 silly fetch manifest @angular/common@^18.0.0
19 http fetch GET 200 https://registry.npmjs.org/@angular%2fcommon 885ms (cache updated)
20 silly fetch manifest @angular/common@^19.0.0 || ^20.0.0
21 silly fetch manifest @angular/core@^18.0.0
22 http fetch GET 200 https://registry.npmjs.org/@angular%2fcore 790ms (cache updated)
23 silly fetch manifest rxjs@~7.8.0
24 http fetch GET 200 https://registry.npmjs.org/rxjs 274ms (cache updated)
25 silly fetch manifest zone.js@~0.14.3
26 http fetch GET 200 https://registry.npmjs.org/zone.js 375ms (cache updated)
27 verbose stack Error: unable to resolve dependency tree
27 verbose stack     at #failPeerConflict (C:\Program Files\nodejs\node_modules\npm\node_modules\@npmcli\arborist\lib\arborist\build-ideal-tree.js:1386:25)
27 verbose stack     at #loadPeerSet (C:\Program Files\nodejs\node_modules\npm\node_modules\@npmcli\arborist\lib\arborist\build-ideal-tree.js:1352:33)
27 verbose stack     at async #loadPeerSet (C:\Program Files\nodejs\node_modules\npm\node_modules\@npmcli\arborist\lib\arborist\build-ideal-tree.js:1331:23)
27 verbose stack     at async #buildDepStep (C:\Program Files\nodejs\node_modules\npm\node_modules\@npmcli\arborist\lib\arborist\build-ideal-tree.js:923:11)
27 verbose stack     at async Arborist.buildIdealTree (C:\Program Files\nodejs\node_modules\npm\node_modules\@npmcli\arborist\lib\arborist\build-ideal-tree.js:203:7)
27 verbose stack     at async Promise.all (index 1)
27 verbose stack     at async Arborist.reify (C:\Program Files\nodejs\node_modules\npm\node_modules\@npmcli\arborist\lib\arborist\reify.js:131:5)
27 verbose stack     at async Install.exec (C:\Program Files\nodejs\node_modules\npm\lib\commands\install.js:150:5)
27 verbose stack     at async module.exports (C:\Program Files\nodejs\node_modules\npm\lib\cli\entry.js:74:5)
28 verbose cwd C:\Projects\BFF\POC-OmegaConsole\BffOmegaClient
29 verbose Windows_NT 10.0.19045
30 verbose node v22.2.0
31 verbose npm  v10.7.0
32 error code ERESOLVE
33 error ERESOLVE unable to resolve dependency tree
34 error
35 error While resolving: bff-omega-client@0.0.0
35 error Found: @angular/common@18.2.13[2m[22m
35 error [2mnode_modules/@angular/common[22m
35 error   @angular/common@"^18.0.0" from the root project
35 error
35 error Could not resolve dependency:
35 error [95mpeer[39m @angular/common@"^19.0.0 || ^20.0.0" from @angular/cdk@19.2.1[2m[22m
35 error [2mnode_modules/@angular/cdk[22m
35 error   @angular/cdk@"*" from the root project
35 error   [95mpeer[39m @angular/cdk@"19.2.1" from @angular/material@19.2.1[2m[22m
35 error   [2mnode_modules/@angular/material[22m
35 error     @angular/material@"*" from the root project
35 error
35 error Fix the upstream dependency conflict, or retry
35 error this command with --force or --legacy-peer-deps
35 error to accept an incorrect (and potentially broken) dependency resolution.
36 error
36 error
36 error For a full report see:
36 error C:\Users\EXMA1460\AppData\Local\npm-cache\_logs\2025-03-04T12_27_30_951Z-eresolve-report.txt
37 verbose exit 1
38 verbose code 1
39 silly unfinished npm timer reify 1741091251852
40 silly unfinished npm timer reify:loadTrees 1741091251861
41 silly unfinished npm timer idealTree:buildDeps 1741091252267
42 silly unfinished npm timer idealTree:#root 1741091252268
43 error A complete log of this run can be found in: C:\Users\EXMA1460\AppData\Local\npm-cache\_logs\2025-03-04T12_27_30_951Z-debug-0.log
