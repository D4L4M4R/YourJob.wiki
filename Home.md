validateUniqueNames(): void {
  const parentFormArray = this.formGroup.parent as FormArray;

  if (parentFormArray) {
    const nameValues = parentFormArray.controls.map(group => group.get('name')?.value);
    const duplicates = nameValues.filter((name, index) => name && nameValues.indexOf(name) !== index);

    parentFormArray.controls.forEach(group => {
      const nameControl = group.get('name');

      if (nameControl) {
        // Si el valor está en la lista de duplicados, marcarlo con error
        if (duplicates.includes(nameControl.value)) {
          nameControl.setErrors({ duplicate: true });
        } else {
          // Si ya no está duplicado, eliminar el error de 'duplicate'
          if (nameControl.hasError('duplicate')) {
            nameControl.setErrors(null);
          }
        }
      }
    });
  }
}
