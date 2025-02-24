Tengo en un componente esto:

mainForm!: FormGroup;
customAttributes!: FormArray;

En el constructor tengo esto:

this.customAttributes = this.fb.array([]);

    this.mainForm = this.fb.group({
      customAttributes: this.fb.array([])
    });

Y luego tengo este método:

  private fillCustomAttributes(): void {
    if (this.initialData && this.initialData.length > 0) {
      this.customAttributes.clear();
      Object.entries(this.initialData).forEach(([pos, attribute]) => {
        this.addElementToEditList(attribute.key as string, attribute.value);
      });

      //AQUI

      this.sameMetadataAsGlobals = false;
      
      console.log("this.customAttributes:")
      console.log(this.customAttributes);

      console.log("mainForm:");
      console.log(this.mainForm);
    }
  }
  
  
  cómo puedo establecer en el método, en la línea del comentario donde pone AQUI, el valor de this.customAttributes a customAttributes de this.mainForm?