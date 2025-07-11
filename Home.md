import { Pipe, PipeTransform } from '@angular/core';
import { EnumServiceBusEntityType } from '../enums/enumEntityType';

@Pipe({
  name: 'entityTypeName'
})
export class EntityTypeNamePipe implements PipeTransform {

  transform(val: any | undefined) {
    try{
      if(val && !isNaN(val)){
        return EnumServiceBusEntityType[val];
      }
      return val;
    }catch{
      return val;
    }
  }

}