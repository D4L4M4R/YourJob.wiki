Cuando añado una nota, la api devuelve la nota creada y lo que quiero es añadirla a la lista de notas. Así:

      this.subAdd = this.noteModificationService.addNote(this.campaignDetailResolved?.campaignDetail?.id!, noteData)
        .subscribe({
          next: (createdNote) => {
            console.log('this.isNoteDetailArray(createdNote):');
            console.log(this.isNoteDetailArray(createdNote));
            console.log(createdNote);

            //Get the note inserted in the API
            if (this.isNoteDetail(createdNote)) {
              this.notes.push(createdNote);
            }
          },
          error: (err) => {
            console.error('Error retrieving created note');
            return;
          }
        });

Pero esto es lo que me escribe en consola, por lo que la nota se añade en BD pero no a a lista de notas en Angular:

this.isNoteDetailArray(createdNote):
false
{"id":15,"date":"2025-05-26T13:16:57.4025597Z","isPersonal":true,"content":"<p>fgh fgh dfgh fgh f hf hgf </p>"}
{"id":15,"date":"2025-05-26T13:16:57.4025597Z","isPersonal":true,"content":"<p>fgh fgh dfgh fgh f hf hgf </p>"}
false
false
false
false