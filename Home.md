Sanitize the content using Microsoft.Security.Application HtmlEncode


PS C:\Projects\Omega-Console-Ang> npm install ngx-quill@26.0.0

added 8 packages, and audited 1027 packages in 15s

156 packages are looking for funding
  run `npm fund` for details

8 moderate severity vulnerabilities

To address all issues, run:
  npm audit fix

Run `npm audit` for details.
PS C:\Projects\Omega-Console-Ang> npm audit fix

added 18 packages, removed 20 packages, changed 124 packages, and audited 1025 packages in 1m

157 packages are looking for funding
  run `npm fund` for details

# npm audit report

esbuild  <=0.24.2
Severity: moderate
esbuild enables any website to send any requests to the development server and read the response - https://github.com/advisories/GHSA-67mh-4wv8-2f99
fix available via `npm audit fix --force`
Will install @angular-devkit/build-angular@19.2.13, which is a breaking change
node_modules/esbuild
node_modules/vite/node_modules/esbuild
  @angular-devkit/build-angular  12.2.0-next.0 - 19.2.0-rc.0
  Depends on vulnerable versions of @angular/build
  Depends on vulnerable versions of esbuild
  node_modules/@angular-devkit/build-angular
  @angular/build  <=19.2.0
  Depends on vulnerable versions of @vitejs/plugin-basic-ssl
  Depends on vulnerable versions of esbuild
  node_modules/@angular/build
  vite  0.11.0 - 6.1.6
  Depends on vulnerable versions of esbuild
  node_modules/vite
    @vitejs/plugin-basic-ssl  <=1.1.0
    Depends on vulnerable versions of vite
    node_modules/@vitejs/plugin-basic-ssl

5 moderate severity vulnerabilities

To address all issues (including breaking changes), run:
  npm audit fix --force
PS C:\Projects\Omega-Console-Ang> npm audit fix --force
npm warn using --force Recommended protections disabled.
npm warn audit Updating @angular-devkit/build-angular to 19.2.13, which is a SemVer major change.
npm warn ERESOLVE overriding peer dependency
npm warn ERESOLVE overriding peer dependency
npm warn ERESOLVE overriding peer dependency
npm warn ERESOLVE overriding peer dependency
npm warn While resolving: @angular-devkit/build-angular@19.2.13
npm warn Found: @angular/compiler-cli@18.2.13
npm warn node_modules/@angular/compiler-cli
npm warn   peer @angular/compiler-cli@"^19.0.0 || ^19.2.0-next.0" from @angular/build@19.2.13
npm warn   node_modules/@angular-devkit/build-angular/node_modules/@angular/build
npm warn     @angular/build@"19.2.13" from @angular-devkit/build-angular@19.2.13
npm warn     node_modules/@angular-devkit/build-angular
npm warn
npm warn Could not resolve dependency:
npm warn peer @angular/compiler-cli@"^19.0.0 || ^19.2.0-next.0" from @angular-devkit/build-angular@19.2.13
npm warn node_modules/@angular-devkit/build-angular
npm warn   dev @angular-devkit/build-angular@"19.2.13" from the root project
npm warn
npm warn Conflicting peer dependency: @angular/compiler-cli@19.2.13
npm warn node_modules/@angular/compiler-cli
npm warn   peer @angular/compiler-cli@"^19.0.0 || ^19.2.0-next.0" from @angular-devkit/build-angular@19.2.13
npm warn   node_modules/@angular-devkit/build-angular
npm warn     dev @angular-devkit/build-angular@"19.2.13" from the root project
npm warn ERESOLVE overriding peer dependency
npm warn ERESOLVE overriding peer dependency
npm warn ERESOLVE overriding peer dependency
npm warn While resolving: @angular-devkit/build-angular@19.2.13
npm warn Found: typescript@5.4.5
npm warn node_modules/typescript
npm warn   peer typescript@">=5.5 <5.9" from @angular/build@19.2.13
npm warn   node_modules/@angular-devkit/build-angular/node_modules/@angular/build
npm warn     @angular/build@"19.2.13" from @angular-devkit/build-angular@19.2.13
npm warn     node_modules/@angular-devkit/build-angular
npm warn
npm warn Could not resolve dependency:
npm warn peer typescript@">=5.5 <5.9" from @angular-devkit/build-angular@19.2.13
npm warn node_modules/@angular-devkit/build-angular
npm warn   dev @angular-devkit/build-angular@"19.2.13" from the root project
npm warn Conflicting peer dependency: typescript@5.8.3
npm warn node_modules/typescript
npm warn   peer typescript@">=5.5 <5.9" from @angular-devkit/build-angular@19.2.13
npm warn   node_modules/@angular-devkit/build-angular
npm warn     dev @angular-devkit/build-angular@"19.2.13" from the root project

added 50 packages, removed 52 packages, changed 54 packages, and audited 1023 packages in 37s

158 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities
PS C:\Projects\Omega-Console-Ang> npm install
npm error code ERESOLVE
npm error ERESOLVE could not resolve
npm error
npm error While resolving: @angular-devkit/build-angular@19.2.13
npm error Found: @angular/compiler-cli@18.2.13
npm error node_modules/@angular/compiler-cli
npm error   dev @angular/compiler-cli@"^18.2.13" from the root project
npm error
npm error Could not resolve dependency:
npm error peer @angular/compiler-cli@"^19.0.0 || ^19.2.0-next.0" from @angular-devkit/build-angular@19.2.13
npm error node_modules/@angular-devkit/build-angular
npm error   dev @angular-devkit/build-angular@"^19.2.13" from the root project
npm error
npm error Conflicting peer dependency: @angular/compiler-cli@19.2.13
npm error node_modules/@angular/compiler-cli
npm error   node_modules/@angular-devkit/build-angular
npm error     dev @angular-devkit/build-angular@"^19.2.13" from the root project
npm error
npm error Fix the upstream dependency conflict, or retry
npm error this command with --force or --legacy-peer-deps
npm error to accept an incorrect (and potentially broken) dependency resolution.
npm error
npm error
npm error For a full report see:
npm error C:\Users\EXMA1460\AppData\Local\npm-cache\_logs\2025-05-26T11_20_59_131Z-eresolve-report.txt

npm error A complete log of this run can be found in: C:\Users\EXMA1460\AppData\Local\npm-cache\_logs\2025-05-26T11_20_59_131Z-debug-0.log
PS C:\Projects\Omega-Console-Ang> npm start

> apm@0.0.0 start
> ng serve -o --configuration=development

Error: The current version of "@angular/build" supports Angular versions ^19.0.0 || ^19.2.0-next.0,
but detected Angular version 18.2.13 instead.
Please visit the link below to find instructions on how to update Angular.
https://update.angular.dev/