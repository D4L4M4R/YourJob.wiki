this.authBffService.loadClaims().subscribe({
    next: () => {
      if (!this.authBffService.isAuthenticated()) {
        this.login();
      }
    },
    error: () => {
      this.login();
    }
  });
