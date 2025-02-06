// Obtener el body de la petición (se asume que se envía en formato JSON)
let payload = JSON.parse(request.data);

// Combinar las imágenes de ambos arrays
let imagesSent = payload.images.concat(payload.otherImages);

// Guardar la lista en una variable de entorno (o global)
pm.environment.set("imagesSent", JSON.stringify(imagesSent));

// Opcional: test para confirmar que se ha guardado correctamente
pm.test("Se han guardado las imágenes enviadas", function() {
    pm.expect(imagesSent.length).to.be.above(0);
});
