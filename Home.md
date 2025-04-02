import { AbstractControl, ValidationErrors, FormArray } from '@angular/forms';

function uniqueRestrictionNamesValidator(control: AbstractControl): ValidationErrors | null {
  if (!(control instanceof FormArray)) return null;

  const names = control.controls.map(group => group.get('name')?.value);
  const duplicates = names.filter((item, index) => names.indexOf(item) !== index);

  if (duplicates.length > 0) {
    return { duplicateNames: true };
  }

  return null;
}
