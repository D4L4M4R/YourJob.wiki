Type 'Subject<any>' is not assignable to type 'EventEmitter<any> & Subject<any>'.
  Property 'emit' is missing in type 'Subject<any>' but required in type 'EventEmitter<any>'.ts(2322)
index.d.ts(4147, 5): 'emit' is declared here.
component-popup-base.component.ts(20, 13): The expected type comes from property 'onCloneItem' which is declared here on type 'Partial<PopupGlobalInfoPricingsComponent> & { onCloneItem: Subject<any>; }'
(property) onCloneItem: EventEmitter<any> & Subject<any>