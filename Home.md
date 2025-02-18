  getMetadata(attribute: string): MainDataMetadata | null {
    return MainDataMetadata.getMetadata(attribute as EnumMainData);
  }

  addValueToList(): void {
    if (this.selectedValue) {
      console.log(this.selectedValue);
      
      const metadata = this.getMetadata(this.selectedValue as EnumMainData);

      console.log(metadata);

      if (!metadata) return;

      const exists = this.customAttributes.controls.some(control => control.get('attribute')?.value === this.selectedValue);
      if (exists) {
        this.openDialog(`This attribute '${this.selectedValue}' is already in the list.`);
      } else {
        this.customAttributes.push(this.fb.group({ attribute: [this.selectedValue], value: [''] }));
        this.selectedValue = '';
      }
    }
  }
  
  
Estoy llamando a addValueToList y metadata siempre es null
He probado asignando a this.selectedValue los valores "BodyStyle" y "bodyStyle" pero me sigue devolviendo null

¿por qué?