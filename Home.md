if (!component.form.valid) {
  console.error(
    'Campos inválidos:',
    Object.entries(component.form.controls).reduce((acc, [key, control]) => {
      if (control.invalid) {
        acc[key] = control.errors;
      }
      return acc;
    }, {} as Record<string, any>)
  );
}
