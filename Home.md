Tengo esto que me lo ha creado por defecto al crear el componente:

import { ComponentFixture, TestBed } from '@angular/core/testing';
import { MarketplaceMetadataComponent } from './marketplace-metadata.component';

fdescribe('MarketplaceMetadataComponentComponent', () => {
  let component: MarketplaceMetadataComponent;
  let fixture: ComponentFixture<MarketplaceMetadataComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [MarketplaceMetadataComponent]
    })
    .compileComponents();

    fixture = TestBed.createComponent(MarketplaceMetadataComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });
});


Pero al lanzar los test me devuelve esto:

[MarketplaceMetadataComponentComponent](http://localhost:9876/context.html?spec=MarketplaceMetadataComponentComponent) > [should create](http://localhost:9876/context.html?spec=MarketplaceMetadataComponentComponent%20should%20create)
Error: Unexpected directive 'MarketplaceMetadataComponent' imported by the module 'DynamicTestModule'. Please add an @NgModule annotation.

 at verifySemanticsOfNgModuleImport (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:30215:19)
    at forEach (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:30109:9)
    at Array.forEach (<anonymous>)
    at verifySemanticsOfNgModuleDef (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:30108:10)
    at DynamicTestModule.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:30056:30)
    at TestBedCompiler.applyProviderOverridesInScope (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:1213:33)
    at TestBedCompiler.compileTestModule (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:1536:14)
    at TestBedCompiler.finalize (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:1038:14)
    at TestBedImpl.testModuleRef (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:2071:49)
    at TestBedImpl.inject (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:1973:29)