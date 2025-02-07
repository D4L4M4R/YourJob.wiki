# What is the BFF Pattern?

The BFF (Backend for Frontend) pattern introduces an intermediary layer between the frontend and the main backend, specifically adapting to the client's needs. This layer provides a more specialized and optimized API interface for the frontend, reducing complexity and improving communication performance.

## Implementation with Angular and ASP.NET Core

In the described implementation, **Angular** acts as the client application, while **ASP.NET Core**, along with **YARP (Yet Another Reverse Proxy)**, functions as the BFF. Authentication and authorization are handled as follows:

### Authentication in the BFF

The user authenticates in Angular, and the BFF sets a secure cookie containing an **encrypted JSON Web Token (JWT)**. This cookie is sent with every request to the BFF.

### Communication with the Protected API

When receiving an authenticated request, the BFF extracts the JWT from the cookie and includes it as a **Bearer token** in the request to the protected backend API.

## Importance of this Approach

By using the BFF pattern, sensitive tokens are not stored directly on the client, mitigating risks associated with attacks such as **Cross-Site Scripting (XSS)** and **phishing**. Instead of relying on the browser's local storage, **secure cookies** are used for authentication, increasing the application's security.

## Illustrative Diagram

Below is a simplified diagram showing the interaction between components:

[User] <---> [Angular (Client)] <---> [BFF (ASP.NET Core + YARP)] <---> [Protected API]


1. The user interacts with the Angular application.
2. Angular sends requests to the BFF.
3. The BFF handles authentication through secure cookies and acts as a proxy, forwarding requests to the protected API with the appropriate token.
4. The protected API responds to the BFF, which in turn sends the response back to Angular.

This flow ensures that sensitive tokens are not exposed on the client, improving application security.
