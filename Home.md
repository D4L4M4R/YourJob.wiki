export function isCallAPIResult(obj: any): obj is CallAPIResult {
    return obj 
        && typeof obj === 'object'
        && ('status' in obj) 
        && (obj.status === undefined || Object.values(EnumStatusApiCall).includes(obj.status))
        && ('message' in obj) 
        && (obj.message === undefined || typeof obj.message === 'string');
}