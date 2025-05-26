Sanitize the content using Microsoft.Security.Application HtmlEncode


PS C:\Projects\Omega-Console-Ang> npm install ngx-quill@16.1.3 quill@1.3.7 --save
npm error code ETARGET
npm error notarget No matching version found for ngx-quill@16.1.3.
npm error notarget In most cases you or one of your dependencies are requesting
npm error notarget a package version that doesn't exist.

npm error A complete log of this run can be found in: C:\Users\EXMA1460\AppData\Local\npm-cache\_logs\2025-05-26T10_57_51_521Z-debug-0.log


0 verbose cli C:\Program Files\nodejs\node.exe C:\Program Files\nodejs\node_modules\npm\bin\npm-cli.js
1 info using npm@10.7.0
2 info using node@v22.2.0
3 silly config:load:file:C:\Program Files\nodejs\node_modules\npm\npmrc
4 silly config:load:file:C:\Projects\Omega-Console-Ang\.npmrc
5 silly config:load:file:C:\Users\EXMA1460\.npmrc
6 silly config:load:file:C:\Users\EXMA1460\AppData\Roaming\npm\etc\npmrc
7 verbose title npm install ngx-quill@16.1.3 quill@1.3.7
8 verbose argv "install" "ngx-quill@16.1.3" "quill@1.3.7" "--save"
9 verbose logfile logs-max:10 dir:C:\Users\EXMA1460\AppData\Local\npm-cache\_logs\2025-05-26T10_57_51_521Z-
10 verbose logfile C:\Users\EXMA1460\AppData\Local\npm-cache\_logs\2025-05-26T10_57_51_521Z-debug-0.log
11 silly logfile start cleaning logs, removing 1 files
12 silly logfile done cleaning log files
13 silly idealTree buildDeps
14 silly fetch manifest ngx-quill@16.1.3
15 http fetch GET 200 https://registry.npmjs.org/ngx-quill 1243ms (cache revalidated)
16 silly fetch manifest quill@1.3.7
17 http fetch GET 200 https://registry.npmjs.org/quill 44ms (cache hit)
18 silly placeDep ROOT ngx-quill@ OK for: apm@0.0.0 want: 16.1.3
19 silly placeDep ROOT quill@1.3.7 OK for: apm@0.0.0 want: 1.3.7
20 silly fetch manifest clone@^2.1.1
21 silly fetch manifest parchment@^1.1.4
22 silly fetch manifest deep-equal@^1.0.1
23 silly fetch manifest quill-delta@^3.6.2
24 silly fetch manifest eventemitter3@^2.0.3
25 http fetch GET 200 https://registry.npmjs.org/quill-delta 27ms (cache hit)
26 http fetch GET 200 https://registry.npmjs.org/parchment 30ms (cache hit)
27 http fetch GET 200 https://registry.npmjs.org/eventemitter3 35ms (cache hit)
28 http fetch GET 200 https://registry.npmjs.org/clone 319ms (cache miss)
29 http fetch GET 200 https://registry.npmjs.org/deep-equal 1037ms (cache miss)
30 silly placeDep node_modules/quill clone@2.1.2 OK for: quill@1.3.7 want: ^2.1.1
31 silly placeDep ROOT deep-equal@1.1.2 OK for: quill@1.3.7 want: ^1.0.1
32 silly placeDep node_modules/quill eventemitter3@2.0.3 OK for: quill@1.3.7 want: ^2.0.3
33 silly placeDep ROOT parchment@1.1.4 OK for: quill@1.3.7 want: ^1.1.4
34 silly placeDep ROOT quill-delta@3.6.3 OK for: quill@1.3.7 want: ^3.6.2
35 silly fetch manifest is-arguments@^1.1.1
36 silly fetch manifest is-date-object@^1.0.5
37 silly fetch manifest is-regex@^1.1.4
38 silly fetch manifest object-is@^1.1.5
39 silly fetch manifest object-keys@^1.1.1
40 silly fetch manifest regexp.prototype.flags@^1.5.1
41 silly fetch manifest fast-diff@1.1.2
42 http fetch GET 200 https://registry.npmjs.org/fast-diff 36ms (cache hit)
43 http fetch GET 200 https://registry.npmjs.org/is-arguments 208ms (cache miss)
44 http fetch GET 200 https://registry.npmjs.org/is-date-object 352ms (cache miss)
45 http fetch GET 200 https://registry.npmjs.org/is-regex 856ms (cache miss)
46 http fetch GET 200 https://registry.npmjs.org/object-is 925ms (cache miss)
47 http fetch GET 200 https://registry.npmjs.org/object-keys 1041ms (cache miss)
48 http fetch GET 200 https://registry.npmjs.org/regexp.prototype.flags 1229ms (cache miss)
49 silly placeDep ROOT is-arguments@1.2.0 OK for: deep-equal@1.1.2 want: ^1.1.1
50 silly placeDep ROOT is-date-object@1.1.0 OK for: deep-equal@1.1.2 want: ^1.0.5
51 silly placeDep ROOT is-regex@1.2.1 OK for: deep-equal@1.1.2 want: ^1.1.4
52 silly placeDep ROOT object-is@1.1.6 OK for: deep-equal@1.1.2 want: ^1.1.5
53 silly placeDep ROOT object-keys@1.1.1 OK for: deep-equal@1.1.2 want: ^1.1.1
54 silly placeDep ROOT regexp.prototype.flags@1.5.4 OK for: deep-equal@1.1.2 want: ^1.5.1
55 silly fetch manifest call-bound@^1.0.2
56 silly fetch manifest has-tostringtag@^1.0.2
57 silly fetch manifest gopd@^1.2.0
58 silly fetch manifest define-properties@^1.2.1
59 silly fetch manifest call-bind@^1.0.8
60 silly fetch manifest get-proto@^1.0.1
61 http fetch GET 200 https://registry.npmjs.org/call-bound 203ms (cache miss)
62 silly fetch manifest set-function-name@^2.0.2
63 http fetch GET 200 https://registry.npmjs.org/has-tostringtag 243ms (cache miss)
64 http fetch GET 200 https://registry.npmjs.org/gopd 254ms (cache miss)
65 http fetch GET 200 https://registry.npmjs.org/define-properties 256ms (cache miss)
66 http fetch GET 200 https://registry.npmjs.org/call-bind 258ms (cache miss)
67 http fetch GET 200 https://registry.npmjs.org/get-proto 291ms (cache miss)
68 http fetch GET 200 https://registry.npmjs.org/set-function-name 226ms (cache miss)
69 silly placeDep ROOT call-bound@1.0.4 OK for: is-arguments@1.2.0 want: ^1.0.2
70 silly placeDep ROOT has-tostringtag@1.0.2 OK for: is-arguments@1.2.0 want: ^1.0.2
71 silly fetch manifest call-bind-apply-helpers@^1.0.2
72 silly fetch manifest get-intrinsic@^1.3.0
73 http fetch GET 200 https://registry.npmjs.org/call-bind-apply-helpers 179ms (cache miss)
74 http fetch GET 200 https://registry.npmjs.org/get-intrinsic 636ms (cache miss)
75 silly placeDep ROOT call-bind-apply-helpers@1.0.2 OK for: call-bound@1.0.4 want: ^1.0.2
76 silly placeDep ROOT get-intrinsic@1.3.0 REPLACE for: call-bound@1.0.4 want: ^1.3.0
77 silly fetch manifest es-define-property@^1.0.1
78 silly fetch manifest es-object-atoms@^1.1.1
79 silly fetch manifest has-symbols@^1.1.0
80 silly fetch manifest math-intrinsics@^1.1.0
81 http fetch GET 200 https://registry.npmjs.org/es-object-atoms 197ms (cache miss)
82 http fetch GET 200 https://registry.npmjs.org/has-symbols 227ms (cache miss)
83 http fetch GET 200 https://registry.npmjs.org/es-define-property 299ms (cache miss)
84 http fetch GET 200 https://registry.npmjs.org/math-intrinsics 308ms (cache miss)
85 silly placeDep ROOT es-define-property@1.0.1 REPLACE for: get-intrinsic@1.3.0 want: ^1.0.1
86 silly placeDep ROOT es-object-atoms@1.1.1 OK for: get-intrinsic@1.3.0 want: ^1.1.1
87 silly placeDep ROOT get-proto@1.0.1 OK for: get-intrinsic@1.3.0 want: ^1.0.1
88 silly placeDep ROOT gopd@1.2.0 REPLACE for: get-intrinsic@1.3.0 want: ^1.2.0
89 silly placeDep ROOT has-symbols@1.1.0 REPLACE for: get-intrinsic@1.3.0 want: ^1.1.0
90 silly placeDep ROOT math-intrinsics@1.1.0 OK for: get-intrinsic@1.3.0 want: ^1.1.0
91 silly fetch manifest dunder-proto@^1.0.1
92 http fetch GET 200 https://registry.npmjs.org/dunder-proto 234ms (cache miss)
93 silly placeDep ROOT dunder-proto@1.0.1 OK for: get-proto@1.0.1 want: ^1.0.1
94 silly placeDep ROOT define-properties@1.2.1 OK for: object-is@1.1.6 want: ^1.2.1
95 silly placeDep ROOT fast-diff@1.1.2 OK for: quill-delta@3.6.3 want: 1.1.2
96 silly placeDep ROOT call-bind@1.0.8 REPLACE for: regexp.prototype.flags@1.5.4 want: ^1.0.8
97 silly placeDep ROOT set-function-name@2.0.2 OK for: regexp.prototype.flags@1.5.4 want: ^2.0.2
98 silly fetch manifest functions-have-names@^1.2.3
99 http fetch GET 200 https://registry.npmjs.org/functions-have-names 305ms (cache miss)
100 silly placeDep ROOT functions-have-names@1.2.3 OK for: set-function-name@2.0.2 want: ^1.2.3
101 verbose type version
102 verbose stack ngx-quill: No matching version found for ngx-quill@16.1.3.
102 verbose stack     at module.exports (C:\Program Files\nodejs\node_modules\npm\node_modules\npm-pick-manifest\lib\index.js:209:23)
102 verbose stack     at RegistryFetcher.manifest (C:\Program Files\nodejs\node_modules\npm\node_modules\pacote\lib\registry.js:131:54)
102 verbose stack     at async #nodeFromEdge (C:\Program Files\nodejs\node_modules\npm\node_modules\@npmcli\arborist\lib\arborist\build-ideal-tree.js:1055:19)
102 verbose stack     at async #buildDepStep (C:\Program Files\nodejs\node_modules\npm\node_modules\@npmcli\arborist\lib\arborist\build-ideal-tree.js:923:11)
102 verbose stack     at async Arborist.buildIdealTree (C:\Program Files\nodejs\node_modules\npm\node_modules\@npmcli\arborist\lib\arborist\build-ideal-tree.js:203:7)
102 verbose stack     at async Promise.all (index 1)
102 verbose stack     at async Arborist.reify (C:\Program Files\nodejs\node_modules\npm\node_modules\@npmcli\arborist\lib\arborist\reify.js:131:5)
102 verbose stack     at async Install.exec (C:\Program Files\nodejs\node_modules\npm\lib\commands\install.js:150:5)
102 verbose stack     at async module.exports (C:\Program Files\nodejs\node_modules\npm\lib\cli\entry.js:74:5)
103 verbose cwd C:\Projects\Omega-Console-Ang
104 verbose Windows_NT 10.0.19045
105 verbose node v22.2.0
106 verbose npm  v10.7.0
107 error code ETARGET
108 error notarget No matching version found for ngx-quill@16.1.3.
109 error notarget In most cases you or one of your dependencies are requesting
109 error notarget a package version that doesn't exist.
110 verbose exit 1
111 verbose code 1
112 silly unfinished npm timer reify 1748257072674
113 silly unfinished npm timer reify:loadTrees 1748257072688
114 error A complete log of this run can be found in: C:\Users\EXMA1460\AppData\Local\npm-cache\_logs\2025-05-26T10_57_51_521Z-debug-0.log
