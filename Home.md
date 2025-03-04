0 verbose cli C:\Program Files\nodejs\node.exe C:\Program Files\nodejs\node_modules\npm\bin\npm-cli.js
1 info using npm@10.7.0
2 info using node@v22.2.0
3 silly config:load:file:C:\Program Files\nodejs\node_modules\npm\npmrc
4 silly config:load:file:C:\Projects\BFF\POC-OmegaConsole\.npmrc
5 silly config:load:file:C:\Users\EXMA1460\.npmrc
6 silly config:load:file:C:\Users\EXMA1460\AppData\Roaming\npm\etc\npmrc
7 verbose title npm install
8 verbose argv "install"
9 verbose logfile logs-max:10 dir:C:\Users\EXMA1460\AppData\Local\npm-cache\_logs\2025-03-04T11_53_38_568Z-
10 verbose logfile C:\Users\EXMA1460\AppData\Local\npm-cache\_logs\2025-03-04T11_53_38_568Z-debug-0.log
11 silly logfile start cleaning logs, removing 1 files
12 silly logfile done cleaning log files
13 silly idealTree buildDeps
14 silly reify moves {}
15 verbose stack Error: Could not read package.json: Error: ENOENT: no such file or directory, open 'C:\Projects\BFF\POC-OmegaConsole\package.json'
15 verbose stack     at async open (node:internal/fs/promises:641:25)
15 verbose stack     at async readFile (node:internal/fs/promises:1254:14)
15 verbose stack     at async PackageJson.load (C:\Program Files\nodejs\node_modules\npm\node_modules\@npmcli\package-json\lib\index.js:129:31)
15 verbose stack     at async PackageJson.normalize (C:\Program Files\nodejs\node_modules\npm\node_modules\@npmcli\package-json\lib\index.js:115:5)
15 verbose stack     at async runScript (C:\Program Files\nodejs\node_modules\npm\node_modules\@npmcli\run-script\lib\run-script.js:11:28)
15 verbose stack     at async Install.exec (C:\Program Files\nodejs\node_modules\npm\lib\commands\install.js:163:9)
15 verbose stack     at async module.exports (C:\Program Files\nodejs\node_modules\npm\lib\cli\entry.js:74:5)
16 verbose cwd C:\Projects\BFF\POC-OmegaConsole
17 verbose Windows_NT 10.0.19045
18 verbose node v22.2.0
19 verbose npm  v10.7.0
20 error code ENOENT
21 error syscall open
22 error path C:\Projects\BFF\POC-OmegaConsole\package.json
23 error errno -4058
24 error enoent Could not read package.json: Error: ENOENT: no such file or directory, open 'C:\Projects\BFF\POC-OmegaConsole\package.json'
25 error enoent This is related to npm not being able to find a file.
25 error enoent
26 verbose exit -4058
27 verbose code -4058
28 error A complete log of this run can be found in: C:\Users\EXMA1460\AppData\Local\npm-cache\_logs\2025-03-04T11_53_38_568Z-debug-0.log