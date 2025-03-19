.duplicate {
    background-color: #fff3cd; /* Color amarillo claro para resaltar */
    border: 1px solid #ffa726; /* Borde naranja */
}



import { AbstractControl, ValidationErrors, ValidatorFn } from '@angular/forms';

export function uniqueNameValidator(fields: string[]): ValidatorFn {
  return (formArray: AbstractControl): ValidationErrors | null => {
    if (!formArray.value || !Array.isArray(formArray.value)) {
      return null;
    }

    const nameMap = new Map<string, number[]>();

    formArray.value.forEach((option: any, index: number) => {
      const key = option.name?.trim().toLowerCase() || '';
      if (!key) return;

      if (!nameMap.has(key)) {
        nameMap.set(key, []);
      }
      nameMap.get(key)?.push(index);
    });

    let hasDuplicates = false;
    const errors: any = {};

    nameMap.forEach((indices, key) => {
      if (indices.length > 1) {
        hasDuplicates = true;
        indices.forEach((index) => {
          const control = formArray.get([index, 'name']);
          if (control) {
            control.setErrors({ duplicate: true });
          }
        });
      }
    });

    return hasDuplicates ? { uniqueNameValidator: { message: '* Value of name must be unique' } } : null;
  };
}
