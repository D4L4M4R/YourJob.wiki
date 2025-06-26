private logFormErrors(form: FormGroup | FormArray, parentKey: string = ''): void {
  Object.keys(form.controls).forEach(key => {
    const control = form.get(key);

    const fullKey = parentKey ? `${parentKey}.${key}` : key;

    if (control instanceof FormGroup || control instanceof FormArray) {
      this.logFormErrors(control, fullKey);
    } else if (control && control.invalid) {
      console.warn(`❌ Campo inválido: "${fullKey}"`);
      console.table(control.errors);
    }
  });
}
