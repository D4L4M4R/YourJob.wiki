// Convertir la URL de la petición a string
const url = pm.request.url.toString();

// Usamos una expresión regular para capturar el valor que se encuentra entre "/Marketplaces/" y "/Images"
const regex = /\/Marketplaces\/([^/]+)\/Images/;
const match = url.match(regex);

if (match && match.length > 1) {
    const marketplaceIdValue = match[1];
    // Guardamos el valor en una variable de entorno
    pm.environment.set("marketplaceId", marketplaceIdValue);
    console.log("MarketplaceId extraído y guardado:", marketplaceIdValue);
} else {
    console.error("No se pudo extraer marketplaceId de la URL.");
}
