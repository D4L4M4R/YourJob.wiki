tengo esta clase:

export class CustomAttributeDetail {
  key: string | undefined
  value: string | undefined
}

y estos dos objetos:

initialData: CustomAttributeDetail[] | undefined;

y este:

let dataToSend: CustomAttributeDetail[] = this.getCustomAttributeDetailArrayFromControls();

cómo compruebo si ambos objetos tienen los mismos key con los mismos value? (aunque estén en orden diferente)