function createEventEmitterSubject<T>(): EventEmitter<T> & Subject<T> {
  const subj = new Subject<T>() as EventEmitter<T> & Subject<T>;
  subj.emit = subj.next.bind(subj); // redirige emit a next
  return subj;
}
