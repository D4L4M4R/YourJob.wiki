<div class="col-auto">
                                    <label>Pricing Id *</label>
                                    <input type="text"
                                           class="form-control"
                                           formControlName="pricingId"
                                           [ngClass]="{
                                            'is-invalid':
                                            (form.get('pricingId')?.touched ||
                                                form.get('pricingId')?.dirty) &&
                                            !form.get('pricingId')?.valid
                                        }" />
                                    <span class="invalid-feedback">
                                        <span>* Required</span>
                                    </span>
                                    <span class="text-danger"
                                          *ngIf="(form.get('pricingId')?.touched ||
                                    form.get('pricingId')?.dirty) && checkDuplicateId()">
                                        * Pricing Id must be unique
                                    </span>
                                </div>