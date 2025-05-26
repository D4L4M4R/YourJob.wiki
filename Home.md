Sanitize the content using Microsoft.Security.Application HtmlEncode


PS C:\Projects\Omega-Console-Ang> npm install ngx-quill
npm error code ERESOLVE
npm error ERESOLVE unable to resolve dependency tree
npm error
npm error While resolving: apm@0.0.0
npm error Found: @angular/core@18.2.13
npm error node_modules/@angular/core
npm error   @angular/core@"^18.2.13" from the root project
npm error
npm error Could not resolve dependency:
npm error node_modules/ngx-quill
npm error   ngx-quill@"*" from the root project
npm error
npm error Fix the upstream dependency conflict, or retry
npm error this command with --force or --legacy-peer-deps
npm error to accept an incorrect (and potentially broken) dependency resolution.
npm error
npm error
npm error For a full report see:
npm error C:\Users\EXMA1460\AppData\Local\npm-cache\_logs\2025-05-26T10_51_22_521Z-eresolve-report.txt

npm error A complete log of this run can be found in: C:\Users\EXMA1460\AppData\Local\npm-cache\_logs\2025-05-26T10_51_22_521Z-debug-0.log
PS C:\Projects\Omega-Console-Ang> npm install ngx-quill@22.3.0 quill --save
npm error code ETARGET
npm error notarget No matching version found for ngx-quill@22.3.0.
npm error notarget In most cases you or one of your dependencies are requesting
npm error notarget a package version that doesn't exist.

npm error A complete log of this run can be found in: C:\Users\EXMA1460\AppData\Local\npm-cache\_logs\2025-05-26T10_55_40_326Z-debug-0.log

Y el log tiene esto:

0 verbose cli C:\Program Files\nodejs\node.exe C:\Program Files\nodejs\node_modules\npm\bin\npm-cli.js
1 info using npm@10.7.0
2 info using node@v22.2.0
3 silly config:load:file:C:\Program Files\nodejs\node_modules\npm\npmrc
4 silly config:load:file:C:\Projects\Omega-Console-Ang\.npmrc
5 silly config:load:file:C:\Users\EXMA1460\.npmrc
6 silly config:load:file:C:\Users\EXMA1460\AppData\Roaming\npm\etc\npmrc
7 verbose title npm install ngx-quill@22.3.0 quill
8 verbose argv "install" "ngx-quill@22.3.0" "quill" "--save"
9 verbose logfile logs-max:10 dir:C:\Users\EXMA1460\AppData\Local\npm-cache\_logs\2025-05-26T10_55_40_326Z-
10 verbose logfile C:\Users\EXMA1460\AppData\Local\npm-cache\_logs\2025-05-26T10_55_40_326Z-debug-0.log
11 silly logfile start cleaning logs, removing 1 files
12 silly logfile done cleaning log files
13 silly idealTree buildDeps
14 silly fetch manifest ngx-quill@22.3.0
15 http fetch GET 200 https://registry.npmjs.org/ngx-quill 272ms (cache hit)
16 silly fetch manifest quill@*
17 http fetch GET 200 https://registry.npmjs.org/quill 1177ms (cache miss)
18 silly placeDep ROOT ngx-quill@ OK for: apm@0.0.0 want: 22.3.0
19 silly placeDep ROOT quill@2.0.3 OK for: apm@0.0.0 want: *
20 silly fetch manifest parchment@^3.0.0
21 silly fetch manifest quill-delta@^5.1.0
22 silly fetch manifest eventemitter3@^5.0.1
23 http fetch GET 200 https://registry.npmjs.org/parchment 461ms (cache miss)
24 http fetch GET 200 https://registry.npmjs.org/eventemitter3 955ms (cache miss)
25 http fetch GET 200 https://registry.npmjs.org/quill-delta 1178ms (cache miss)
26 silly placeDep node_modules/quill eventemitter3@5.0.1 OK for: quill@2.0.3 want: ^5.0.1
27 silly placeDep ROOT parchment@3.0.0 OK for: quill@2.0.3 want: ^3.0.0
28 silly placeDep ROOT quill-delta@5.1.0 OK for: quill@2.0.3 want: ^5.1.0
29 silly fetch manifest fast-diff@^1.3.0
30 silly fetch manifest lodash.clonedeep@^4.5.0
31 silly fetch manifest lodash.isequal@^4.5.0
32 http fetch GET 200 https://registry.npmjs.org/lodash.clonedeep 236ms (cache miss)
33 http fetch GET 200 https://registry.npmjs.org/lodash.isequal 237ms (cache miss)
34 http fetch GET 200 https://registry.npmjs.org/fast-diff 275ms (cache miss)
35 silly placeDep ROOT fast-diff@1.3.0 OK for: quill-delta@5.1.0 want: ^1.3.0
36 silly placeDep ROOT lodash.clonedeep@4.5.0 OK for: quill-delta@5.1.0 want: ^4.5.0
37 silly placeDep ROOT lodash.isequal@4.5.0 OK for: quill-delta@5.1.0 want: ^4.5.0
38 verbose type version
39 verbose stack ngx-quill: No matching version found for ngx-quill@22.3.0.
39 verbose stack     at module.exports (C:\Program Files\nodejs\node_modules\npm\node_modules\npm-pick-manifest\lib\index.js:209:23)
39 verbose stack     at RegistryFetcher.manifest (C:\Program Files\nodejs\node_modules\npm\node_modules\pacote\lib\registry.js:131:54)
39 verbose stack     at async #nodeFromEdge (C:\Program Files\nodejs\node_modules\npm\node_modules\@npmcli\arborist\lib\arborist\build-ideal-tree.js:1055:19)
39 verbose stack     at async #buildDepStep (C:\Program Files\nodejs\node_modules\npm\node_modules\@npmcli\arborist\lib\arborist\build-ideal-tree.js:923:11)
39 verbose stack     at async Arborist.buildIdealTree (C:\Program Files\nodejs\node_modules\npm\node_modules\@npmcli\arborist\lib\arborist\build-ideal-tree.js:203:7)
39 verbose stack     at async Promise.all (index 1)
39 verbose stack     at async Arborist.reify (C:\Program Files\nodejs\node_modules\npm\node_modules\@npmcli\arborist\lib\arborist\reify.js:131:5)
39 verbose stack     at async Install.exec (C:\Program Files\nodejs\node_modules\npm\lib\commands\install.js:150:5)
39 verbose stack     at async module.exports (C:\Program Files\nodejs\node_modules\npm\lib\cli\entry.js:74:5)
40 verbose cwd C:\Projects\Omega-Console-Ang
41 verbose Windows_NT 10.0.19045
42 verbose node v22.2.0
43 verbose npm  v10.7.0
44 error code ETARGET
45 error notarget No matching version found for ngx-quill@22.3.0.
46 error notarget In most cases you or one of your dependencies are requesting
46 error notarget a package version that doesn't exist.
47 verbose exit 1
48 verbose code 1
49 silly unfinished npm timer reify 1748256941207
50 silly unfinished npm timer reify:loadTrees 1748256941220
51 error A complete log of this run can be found in: C:\Users\EXMA1460\AppData\Local\npm-cache\_logs\2025-05-26T10_55_40_326Z-debug-0.log
