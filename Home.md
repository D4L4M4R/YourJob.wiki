Parto de aquí:

PS C:\Projects\BFF\POC-OmegaConsole\BffOmegaClient> ng version

     _                      _                 ____ _     ___ 
    / \   _ __   __ _ _   _| | __ _ _ __     / ___| |   |_ _|
   / △ \ | '_ \ / _` | | | | |/ _` | '__|   | |   | |    | | 
  / ___ \| | | | (_| | |_| | | (_| | |      | |___| |___ | | 
 /_/   \_\_| |_|\__, |\__,_|_|\__,_|_|       \____|_____|___|
                |___/
    

Angular CLI: 19.2.0
Node: 22.2.0
Package Manager: npm 10.7.0
OS: win32 x64

Angular: 19.2.0
... animations, cli, common, compiler, compiler-cli, core, forms
... platform-browser, platform-browser-dynamic, router

Package                         Version
---------------------------------------------------------       
@angular-devkit/architect       0.1902.0
@angular-devkit/build-angular   19.2.0
@angular-devkit/core            19.2.0
@angular-devkit/schematics      19.2.0
@angular/cdk                    19.2.1
@angular/material               19.2.1
@schematics/angular             19.2.0
rxjs                            7.8.2
typescript                      5.8.2
zone.js                         0.15.0

Luego hago esto:

PS C:\Projects\BFF\POC-OmegaConsole\BffOmegaClient> npm install @angular/material @angular/cdk

up to date, audited 934 packages in 13s

155 packages are looking for funding
  run `npm fund` for details

4 moderate severity vulnerabilities

To address all issues (including breaking changes), run:
  npm audit fix --force

Run `npm audit` for details.


Después hago esto:

PS C:\Projects\BFF\POC-OmegaConsole\BffOmegaClient> npm audit fix --force
npm warn using --force Recommended protections disabled.
npm warn audit Updating @angular-devkit/build-angular to 17.3.12, which is a SemVer major change.
npm warn ERESOLVE overriding peer dependency
npm warn While resolving: @angular-devkit/build-angular@17.3.12
npm warn Found: @angular/compiler-cli@19.2.0
npm warn node_modules/@angular/compiler-cli
npm warn   dev @angular/compiler-cli@"^19.2.0" from the root project
npm warn
npm warn Could not resolve dependency:
npm warn peer @angular/compiler-cli@"^17.0.0" from @angular-devkit/build-angular@17.3.12
npm warn node_modules/@angular-devkit/build-angular
npm warn   dev @angular-devkit/build-angular@"17.3.12" from the root project
npm warn
npm warn Conflicting peer dependency: @angular/compiler-cli@17.3.12
npm warn node_modules/@angular/compiler-cli
npm warn   peer @angular/compiler-cli@"^17.0.0" from @angular-devkit/build-angular@17.3.12
npm warn   node_modules/@angular-devkit/build-angular
npm warn     dev @angular-devkit/build-angular@"17.3.12" from the root project
npm warn ERESOLVE overriding peer dependency
npm warn ERESOLVE overriding peer dependency
npm warn ERESOLVE overriding peer dependency
npm warn While resolving: @angular-devkit/build-angular@17.3.12
npm warn Found: typescript@5.8.2
npm warn node_modules/typescript
npm warn   peer typescript@">=5.2 <5.5" from @ngtools/webpack@17.3.12
npm warn   node_modules/@angular-devkit/build-angular/node_modules/@ngtools/webpack
npm warn     @ngtools/webpack@"17.3.12" from @angular-devkit/build-angular@17.3.12
npm warn     node_modules/@angular-devkit/build-angular
npm warn
npm warn Could not resolve dependency:
npm warn peer typescript@">=5.2 <5.5" from @angular-devkit/build-angular@17.3.12
npm warn node_modules/@angular-devkit/build-angular
npm warn   dev @angular-devkit/build-angular@"17.3.12" from the root project
npm warn
npm warn Conflicting peer dependency: typescript@5.4.5
npm warn node_modules/typescript
npm warn   peer typescript@">=5.2 <5.5" from @angular-devkit/build-angular@17.3.12
npm warn   node_modules/@angular-devkit/build-angular
npm warn     dev @angular-devkit/build-angular@"17.3.12" from the root project

added 124 packages, removed 45 packages, changed 57 packages, and audited 1012 packages in 47s

151 packages are looking for funding
  run `npm fund` for details

# npm audit report

esbuild  <=0.24.2
Severity: moderate
esbuild enables any website to send any requests to the development server and read the response - https://github.com/advisories/GHSA-67mh-4wv8-2f99
fix available via `npm audit fix --force`
Will install @angular-devkit/build-angular@19.2.0, which is a breaking change
node_modules/esbuild
node_modules/vite/node_modules/esbuild
  @angular-devkit/build-angular  12.2.0-next.0 - 19.2.0-rc.0
  Depends on vulnerable versions of @vitejs/plugin-basic-ssl
  Depends on vulnerable versions of esbuild
  Depends on vulnerable versions of undici
  Depends on vulnerable versions of vite
  node_modules/@angular-devkit/build-angular
  vite  0.11.0 - 6.1.1
  Depends on vulnerable versions of esbuild
  node_modules/vite
    @vitejs/plugin-basic-ssl  <=1.1.0
    Depends on vulnerable versions of vite
    node_modules/@vitejs/plugin-basic-ssl

undici  6.0.0 - 6.21.0
Severity: moderate
Use of Insufficiently Random Values in undici - https://github.com/advisories/GHSA-c76h-2ccp-4975
fix available via `npm audit fix --force`
Will install @angular-devkit/build-angular@19.2.0, which is a breaking change
node_modules/undici

5 moderate severity vulnerabilities

To address all issues (including breaking changes), run:
  npm audit fix --force


Y cuando vuelvo a consultar la versión de Angular me pasa esto:

PS C:\Projects\BFF\POC-OmegaConsole\BffOmegaClient> ng version

     _                      _                 ____ _     ___
    / \   _ __   __ _ _   _| | __ _ _ __     / ___| |   |_ _|
   / △ \ | '_ \ / _` | | | | |/ _` | '__|   | |   | |    | |
  / ___ \| | | | (_| | |_| | | (_| | |      | |___| |___ | |
 /_/   \_\_| |_|\__, |\__,_|_|\__,_|_|       \____|_____|___|
                |___/
    

Angular CLI: 19.2.0
Node: 22.2.0
Package Manager: npm 10.7.0
OS: win32 x64

Angular: 19.2.0
... animations, cli, common, compiler, compiler-cli, core, forms
... platform-browser, platform-browser-dynamic, router

Package                         Version
---------------------------------------------------------
@angular-devkit/architect       0.1902.0
@angular-devkit/build-angular   17.3.12
@angular-devkit/core            19.2.0
@angular-devkit/schematics      19.2.0
@angular/cdk                    19.2.1
@angular/material               19.2.1
@schematics/angular             19.2.0
rxjs                            7.8.2
typescript                      5.8.2
zone.js                         0.15.0