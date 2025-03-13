ngOnInit() {
    this.menu = this.initializeMenu();

    if (this.authBffService.hasSessionCookie()) {
        // Si hay sesión, obtener los claims
        this.authBffService.loadClaims().subscribe({
            next: () => {
                if (!this.authBffService.isAuthenticated()) {
                    this.login();
                }
                this.setLoginDisplay();
            },
            error: () => {
                this.login();
            }
        });
    } else {
        // Si no hay sesión, ir directamente a login
        this.login();
    }

    this.isIframe = window !== window.parent && !window.opener;
}
