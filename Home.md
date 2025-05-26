export function isNoteDetailArray(value: any): value is NoteDetail[] {
  return Array.isArray(value) && value.every(isNoteDetail);
}