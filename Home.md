const selectedKey = this.formGroup.get('name')?.value;
  if (selectedKey) {
    this.formGroup.get('name')?.setValue(null);
    setTimeout(() => {
      this.formGroup.get('name')?.setValue(selectedKey);
    });
  }