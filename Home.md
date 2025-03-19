validateUniqueNames(): void {
  const parentFormArray = this.formGroup.parent as FormArray;

  if (parentFormArray) {
    // Obtener los nombres de los campos a validar (según el validador único)
    const fields = ['name', 'uniqueId', 'parentUniqueId']; // <- Asegúrate de que estos sean los campos usados en uniqueNameValidator

    fields.forEach(field => {
      // Obtener todos los valores actuales en el formulario
      const fieldValues = parentFormArray.controls.map(group => group.get(field)?.value);
      const duplicates = fieldValues.filter((value, index) => value && fieldValues.indexOf(value) !== index);

      // Recorrer cada control y asignar/quitar errores
      parentFormArray.controls.forEach(group => {
        const control = group.get(field);

        if (control) {
          if (duplicates.includes(control.value)) {
            control.setErrors({ duplicate: true }); // Marcar error si es duplicado
          } else {
            if (control.hasError('duplicate')) {
              control.setErrors(null); // Limpiar error si ya no es duplicado
            }
          }
        }
      });
    });
  }
}
