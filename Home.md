function isNoteDetail(obj: any): obj is NoteDetail {
  return obj &&
    typeof obj.id === 'number' &&
    obj.date instanceof Date &&
    typeof obj.isPersonal === 'boolean' &&
    typeof obj.content === 'string';
}
