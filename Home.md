get customAttributesList(): string[] {
  return this.formGroup.get('customAttributes')?.value || [];
}
