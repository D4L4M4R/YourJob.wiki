Tengo en un componente esto:

initialData: CustomAttributeDetail[] | undefined;

customAttributes!: FormArray;

El tipo CustomAttributeDetail es así:

export class CustomAttributeDetail {
  key: string | undefined
  value: string | undefined
}

Y tengo estos dos métodos. El fillCustomAttributes se llama en el onInit

private fillCustomAttributes(): void {
    if (this.initialData && this.initialData.length > 0) {
      this.customAttributes.clear();
      Object.entries(this.initialData).forEach(([pos, attribute]) => {
        this.addElementToEditList(attribute.key as string, attribute.value, this.customAttributes);
      });

      this.mainForm.setControl('customAttributes', this.customAttributes);

      this.sameMetadataAsGlobals = false;
    }
  }

  private addElementToEditList(key: string, value: string | undefined, formArray: FormArray): void {
    const metadata = MainDataMetadata.getMetadata(key as EnumMetadata);
    if (!metadata) return;

    const validators = [];
    if (metadata.validators.required) validators.push(Validators.required);
    if (metadata.validators.min !== undefined) validators.push(Validators.min(metadata.validators.min));
    if (metadata.validators.max !== undefined) validators.push(Validators.max(metadata.validators.max));
    if (metadata.validators.minLength !== undefined) validators.push(Validators.minLength(metadata.validators.minLength));
    if (metadata.validators.maxLength !== undefined) validators.push(Validators.maxLength(metadata.validators.maxLength));
    if (metadata.validators.pattern) validators.push(Validators.pattern(metadata.validators.pattern));

    formArray.push(this.fb.group({
      attribute: [metadata.name],
      value: [value, validators]
    }));

    // this.customAttributes.push(this.fb.group({
    //   attribute: [metadata.name],
    //   value: [value, validators]
    // }));
  }
  
Cómo puedo hacer un método que convierta un clon de customAttributes a CustomAttributeDetail[]?