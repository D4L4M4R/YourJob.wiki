Es cierto! No había visto el super.ngOnInit();

Ya llama al método y carga los datos, pero... tengo estos nuevos errores:

core.mjs:7404  ERROR TypeError: Cannot read properties of undefined (reading 'statusChanges')
    at NotesOrchestratorComponent.ngOnInit (campaign-modification-section-base.ts:41:37)
    at NotesOrchestratorComponent.ngOnInit (notes-orchestrator.component.ts:47:11)

ERROR TypeError: Cannot read properties of undefined (reading 'markAsPristine')
    at NotesOrchestratorComponent.markPristine (campaign-modification-section-base.ts:64:23)