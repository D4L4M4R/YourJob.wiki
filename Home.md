onAddCA(event: MatChipInputEvent): void {
  const value = (event.value || '').trim();
  const currentList = this.customAttributesList;

  if (value && !currentList.includes(value)) {
    const updated = [...currentList, value];
    this.formGroup.patchValue({ customAttributes: updated });
  }

  event.chipInput!.clear();
}

onRemoveCA(index: number): void {
  const currentList = this.customAttributesList;
  if (index >= 0 && index < currentList.length) {
    const updated = [...currentList];
    updated.splice(index, 1);
    this.formGroup.patchValue({ customAttributes: updated });
  }
}
