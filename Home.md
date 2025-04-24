get isCustomAttributes(): boolean {
  return this.formGroup.get('name')?.value === 'CustomAttributes';
}

get customAttributesList(): string[] {
  const value = this.formGroup.get('customAttributes')?.value;
  return value
    ? value.split(',').map((attr: string) => attr.trim()).filter(Boolean)
    : [];
}
