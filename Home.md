error NG8002: Can't bind to 'value' since it isn't a known property of 'quill-editor'.
1. If 'quill-editor' is an Angular component and it has 'value' input, then verify that it is part of this module.
2. If 'quill-editor' is a Web Component then add 'CUSTOM_ELEMENTS_SCHEMA' to the '@NgModule.schemas' of this component to suppress this message.
3. To allow any property add 'NO_ERRORS_SCHEMA' to the '@NgModule.schemas' of this component.

92             <quill-editor [value]="editingNote.content"