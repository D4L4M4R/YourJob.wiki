function logInvalidFields(form: FormGroup, parentKey: string = '') {
  Object.entries(form.controls).forEach(([key, control]) => {
    const controlName = parentKey ? `${parentKey}.${key}` : key;

    if (control instanceof FormGroup) {
      logInvalidFields(control, controlName);
    } else if (control.invalid) {
      console.error(`❌ Campo inválido: "${controlName}"`, control.errors);
    }
  });
}
