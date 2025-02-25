Tengo esto en un componente:

mainForm!: FormGroup;

this.mainForm = this.fb.group({
      items: [[]]
    });

get items(): ImageDetailItem[] {
    return this.mainForm.get("items")?.value as ImageDetailItem[];
  }

cómo puedo vaciar los items de mainForm?