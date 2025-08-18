Según la documentación, esta es la respuesta a la llamada GET /sellers/{sellerId}/ads/{adId}/images 
{
  "images": [
    {
      "ref": "string",
      "hash": "string"
    }
  ]
}

y esta es la respuesta a la llamada POST /sellers/{sellerId}/ads/{adId}/images

{
  "ref": "string",
  "hash": "string"
}

Así que entiendo que tendré que crear una entidad Image con las propiedades "ref" y "hash" para poder mapearla con las respuestas