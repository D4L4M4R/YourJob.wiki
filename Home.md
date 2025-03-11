En:

    this.authBffService.loadClaims().subscribe(() => {
      if (!this.authBffService.isAuthenticated()) {
        this.login();
      }
    }, () => {
      this.login();
    });

Me da este aviso:

@deprecated — Instead of passing separate callback arguments, use an observer argument. Signatures taking separate callback arguments will be removed in v8. Details: [https://rxjs.dev/deprecations/subscribe-arguments](vscode-file://vscode-app/c:/Users/EXMA1460/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html)