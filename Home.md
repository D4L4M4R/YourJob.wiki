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




export function uniqueNameValidator(fields: string[]): ValidatorFn {
    return (control: AbstractControl): ValidationErrors | null => {
        const formArray = control as FormArray;
        const duplicatedFields: string[] = [];
        if (formArray) {
            fields.forEach(field => {
                const values = formArray.controls.map(group => group.get(field)?.value).filter(value => value != undefined && value!=='' && value!=='0');
                const isNotValid = values.some((value, index) => values.indexOf(value) !==index);
                if(isNotValid) {
                    duplicatedFields.push(field);
                }
            });            
            if (duplicatedFields.length>0) {
                return { uniqueNameValidator: { valid: false, message: `Value of ${duplicatedFields.join(', ')} must be unique` } };
            }
        }
        return null;
    };
}