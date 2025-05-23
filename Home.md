if (this.form && !this.form.valid) {
  console.log('Errores del formulario:');
  Object.entries(this.form.controls).forEach(([key, control]) => {
    if (control.invalid) {
      console.log(`- ${key}:`, control.errors);
    }
  });
}
