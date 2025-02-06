// Recuperar el marketplaceId almacenado previamente
const marketplaceIdVar = pm.environment.get("marketplaceId");

// Buscar el marketplace cuyo marketplaceId coincida
const marketplaceFound = response.campaignMarketplaces.find(mp => mp.marketplaceId === marketplaceIdVar);

if (marketplaceFound) {
    let imagesResponse = marketplaceFound.images;
    // Ahora puedes trabajar con imagesResponse
    console.log("Imágenes encontradas:", imagesResponse);
} else {
    console.error("No se encontró marketplace con marketplaceId:", marketplaceIdVar);
}
