Debes agregar https://localhost:7234/signin-oidc en Microsoft Entra ID (antes Azure AD).

Pasos en Azure Portal:

1. Ve a https://portal.azure.com/.
2. Accede a "Microsoft Entra ID" (antes "Azure AD").
3. Haz clic en "Registros de Aplicaciones".
4. Selecciona tu aplicación (Client ID: 3c9f8958-eb63-43ed-a4eb-a22476ac74b0).
5. Ve a la pestaña "Autenticación" en el menú lateral izquierdo.
6. En la sección "URIs de redirección", agrega:
https://localhost:7234/signin-oidc
7. Guarda los cambios.