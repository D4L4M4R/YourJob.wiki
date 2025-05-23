    this.form = this.fb.group({
      id: [null, [Validators.required]],
      date: [null],
      isPersonal: [null, [Validators.required]],
      content: [null, [Validators.required]]
    });


const noteData: NoteDetail = this.form.value;