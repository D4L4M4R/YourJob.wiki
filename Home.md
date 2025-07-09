Me da este error:

Conversion of type '{ name: string; policies: string[]; }' to type 'OptionMenu' may be a mistake because neither type sufficiently overlaps with the other. If this was intentional, convert the expression to 'unknown' first.
  Property 'options' is missing in type '{ name: string; policies: string[]; }' but required in type 'OptionMenu'.ts(2352)

Además en la línea:
policy === 'allowed'
da este error:
This comparison appears to be unintentional because the types 'PolicyTypes' and 'string' have no overlap.ts(2367)


Y Estos son las clases que usa el componente:

import { PolicyTypes } from "src/app/core/common";

export class Option {
    name! : string;
    route! : string;
    policy : PolicyTypes | undefined = undefined;
    withSeparator: boolean = false;
    constructor(name:string, route:string, policy : PolicyTypes | undefined = undefined, withSeparator:boolean = false)
    {
        this.name = name;
        this.route = route;
        this.policy = policy;
        this.withSeparator = withSeparator;
    }
}

export class OptionMenu {
    options : Option[];
    name : string;
    policies : PolicyTypes[];
    constructor(options:Option[], name:string, policies:PolicyTypes[])
    {
        this.name = name;
        this.policies = policies;
        this.options = options;
    }
}
export class Menu{
    optionsMenu! : OptionMenu[]
    constructor(optionsMenu : OptionMenu[])
    {
        this.optionsMenu = optionsMenu;
    }
}