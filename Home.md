ngOnInit() {
    this.menu = this.initializeMenu();

    this.authBffService.isUserAuthenticated().subscribe(isAuthenticated => {
        if (isAuthenticated) {
            // Si el usuario está autenticado, carga los claims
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
            // Si no está autenticado, lo redirigimos al login
            this.login();
        }
    });

    this.isIframe = window !== window.parent && !window.opener;
}
