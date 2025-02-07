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

<div align="center">
```
+----------------------------------------------------------------------------------+ | 📌 [User] <--> 🖥️ [Angular (Client)] <--> 🔄 [BFF (ASP.NET Core + YARP)] <--> 🔐 [Protected API] | +----------------------------------------------------------------------------------+
```

bash
Copiar
Editar

</div>

1. The user interacts with the Angular application.
2. Angular sends requests to the BFF.
3. The BFF handles authentication through secure cookies and acts as a proxy, forwarding requests to the protected API with the appropriate token.
4. The protected API responds to the BFF, which in turn sends the response back to Angular.

This flow ensures that sensitive tokens are not exposed on the client, improving application security.

# Implementing a Simple BFF Pattern with Angular and .NET Core

This guide provides a step-by-step approach to implementing a **Backend for Frontend (BFF)** pattern using **Angular, .NET Core, and YARP**. The BFF will act as an intermediary between the Angular frontend and a protected API.

## 1. Setting Up the .NET Core API

First, let's create a simple **.NET Core Web API** that will serve as our backend.

### 1.1 Create the API Project

Run the following command to create a new API project:

```bash
dotnet new webapi -n SimpleApi
cd SimpleApi
```

### 1.2 Modify `Program.cs`

Open `Program.cs` and ensure it includes basic API configurations:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();

app.UseSwagger();
app.UseSwaggerUI();

app.UseAuthorization();

app.MapControllers();

app.Run();
```

### 1.3 Create a Simple Controller

Create a new file `Controllers/HelloController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;

[Route("api/hello")]
[ApiController]
public class HelloController : ControllerBase
{
    [HttpGet]
    public IActionResult GetMessage()
    {
        return Ok(new { message = "Hello from the protected API!" });
    }
}
```

Run the API:

```bash
dotnet run
```

---

## 2. Creating the BFF with YARP

Now, we will set up a **BFF using .NET Core and YARP** to act as a reverse proxy.

### 2.1 Create a BFF Project

Run the following command:

```bash
dotnet new web -n BffServer
cd BffServer
```

### 2.2 Install YARP

Add YARP to the project:

```bash
dotnet add package Yarp.ReverseProxy
```

### 2.3 Configure YARP in `Program.cs`

Modify `Program.cs` to configure **YARP**:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddReverseProxy()
    .LoadFromMemory(new[]
    {
        new Yarp.ReverseProxy.Configuration.RouteConfig
        {
            RouteId = "api-route",
            ClusterId = "backend",
            Match = new Yarp.ReverseProxy.Configuration.RouteMatch { Path = "/api/{**catch-all}" }
        }
    },
    new[]
    {
        new Yarp.ReverseProxy.Configuration.ClusterConfig
        {
            ClusterId = "backend",
            Destinations = new Dictionary<string, Yarp.ReverseProxy.Configuration.DestinationConfig>
            {
                { "backend", new Yarp.ReverseProxy.Configuration.DestinationConfig { Address = "http://localhost:5000" } }
            }
        }
    });

var app = builder.Build();

app.UseRouting();
app.UseEndpoints(endpoints =>
{
    endpoints.MapReverseProxy();
});

app.Run();
```

Run the BFF:

```bash
dotnet run
```

Now, requests made to `http://localhost:5001/api/hello` will be proxied to `http://localhost:5000/api/hello`.

---

## 3. Calling the API from Angular

Now, let's create a simple **Angular** service to call our **BFF** instead of directly calling the backend.

### 3.1 Generate an Angular Service

Run the following command inside your Angular project:

```bash
ng generate service api
```

### 3.2 Modify `api.service.ts`

Edit `src/app/api.service.ts`:

```typescript
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';

@Injectable({
  providedIn: 'root'
})
export class ApiService {
  private apiUrl = 'http://localhost:5001/api/hello'; // Call the BFF, not the backend directly

  constructor(private http: HttpClient) {}

  getMessage(): Observable<any> {
    return this.http.get<any>(this.apiUrl);
  }
}
```

### 3.3 Call the Service in a Component

Edit `src/app/app.component.ts`:

```typescript
import { Component, OnInit } from '@angular/core';
import { ApiService } from './api.service';

@Component({
  selector: 'app-root',
  template: '<h1>{{ message }}</h1>',
  styleUrls: ['./app.component.css']
})
export class AppComponent implements OnInit {
  message = '';

  constructor(private apiService: ApiService) {}

  ngOnInit(): void {
    this.apiService.getMessage().subscribe(data => {
      this.message = data.message;
    });
  }
}
```

---

## 4. Running the Full Setup

Now, let's make sure everything runs properly.

1. Start the **API**:
   ```bash
   cd SimpleApi
   dotnet run
   ```

2. Start the **BFF**:
   ```bash
   cd BffServer
   dotnet run
   ```

3. Start **Angular**:
   ```bash
   ng serve
   ```

When you open `http://localhost:4200`, your Angular app should display:

```
Hello from the protected API!
```

---

## 5. How This Works

- **Angular** sends requests to the **BFF (`http://localhost:5001`)** instead of calling the backend directly.
- **The BFF (ASP.NET Core + YARP)** proxies the request to the **API (`http://localhost:5000`)**.
- **The API** processes the request and sends a response.
- **The BFF** forwards the response back to **Angular**.

This approach **hides sensitive API endpoints** from the frontend, improves security, and allows authentication to be managed at the **BFF layer**.
