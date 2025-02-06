// Parsear la respuesta JSON
let response = pm.response.json();

// Se asume que el marketplace que nos interesa es el primero
let imagesResponse = response.campaignMarketplaces[0].images;

// Recuperar la lista de imágenes que se envió en la petición PUT Images
let imagesSent = JSON.parse(pm.environment.get("imagesSent"));

// Test: Comprobar que el número de imágenes es el mismo
pm.test("El número de imágenes coincide", function() {
    pm.expect(imagesResponse.length).to.eql(imagesSent.length);
});

// Test: Comprobar que cada imagen enviada está en la respuesta (comparando 'countryImageId')
imagesSent.forEach(imageSent => {
    pm.test("La imagen con countryImageId " + imageSent.countryImageId + " está en la respuesta", function() {
        let found = imagesResponse.some(imageResp => imageResp.countryImageId === imageSent.countryImageId);
        pm.expect(found).to.be.true;
    });
});
