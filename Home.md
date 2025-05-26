  private isNoteDetail(obj: any): obj is NoteDetail {
    console.log(obj);
    console.log(typeof obj.id === 'number');
    console.log(typeof obj.date === 'string' || obj.date instanceof Date);
    console.log(typeof obj.isPersonal === 'boolean');
    console.log(typeof obj.content === 'string');

    return obj &&
      typeof obj.id === 'number' &&
      typeof obj.date === 'string' || obj.date instanceof Date &&
      typeof obj.isPersonal === 'boolean' &&
      typeof obj.content === 'string';
  }