---
layout: single
title: "Get a JWT with HttpClient and IHttpClientFactory in .NET: Basic Auth + Request Body (Copy-Paste Template)"
excerpt: "A clean, reusable template for requesting a JWT from a token endpoint with Basic auth and a request body, caching it, and attaching it to API calls using IHttpClientFactory."
date: 2026-12-08
show_date: true
toc: true
toc_label: "JWT with HttpClient"
classes: wide
tags:
  - C#
  - .NET
  - .NET 10
  - HttpClient
  - IHttpClientFactory
  - JWT
  - Authentication
  - Template
---

This is my reference template for a job I do often and forget the details of every time: **call a token endpoint with Basic auth and a request body, get a JWT back, and use it to call an API.**

The post has two halves:

- **Sections 1 to 3** explain what's happening, with the smallest possible code.
- **Sections 4 to 6** are the template: clean, reusable code built on `IHttpClientFactory`. If you're back here to copy it, jump to [Section 5](#5-the-template).

All code was run on .NET 10 (packages at version 10.0.15) against a local test server, and every output block is from a real run. The test server is in [Section 9](#9-a-test-server-to-try-it-against) if you want to run it yourself.
{: .notice--info}

---

## 1. The Big Picture

There are two HTTP requests, to two different places:

```text
  Your app                          Token endpoint
  --------                          --------------
     |  1. POST /oauth/token
     |     Authorization: Basic <id:secret>
     |     Body: grant_type=client_credentials
     | ---------------------------------> |
     |                                    |
     |     { "access_token": "eyJ...",    |
     |       "expires_in": 3600 }         |
     | <--------------------------------- |
     |
     |                              The API you actually want
     |                              -------------------------
     |  2. GET /api/orders
     |     Authorization: Bearer eyJ...
     | ---------------------------------> |
     |     [ ...orders... ]               |
     | <--------------------------------- |
```

Request 1 proves who you are and gets a token. Request 2 uses the token. The token lasts a while (often an hour), so you do request 1 **once** and reuse the token for many request 2s.

Three terms, so the rest makes sense:

| Term | What it is |
|---|---|
| **Basic auth** | A header: `Authorization: Basic ` followed by `id:secret` encoded as Base64. Base64 is **not encryption**; anyone who sees it can decode it. Only send it over HTTPS. |
| **Request body** | Extra fields the endpoint needs, such as `grant_type` and `scope`. Usually sent as a form (`key=value&key=value`), sometimes as JSON. |
| **JWT** | The token you get back. A long string starting with `eyJ`. Your app doesn't need to read it; it just passes it along as `Authorization: Bearer <token>`. |

---

## 2. What the Request Looks Like

Before writing C#, look at the actual HTTP. This is everything the code in this post produces:

```http
POST /oauth/token HTTP/1.1
Host: localhost:5080
Authorization: Basic bXktY2xpZW50LWlkOm15LWNsaWVudC1zZWNyZXQ=
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials&scope=orders.read
```

`bXktY2xpZW50LWlkOm15LWNsaWVudC1zZWNyZXQ=` is just `my-client-id:my-client-secret` in Base64.

And the response:

```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJhdWQiOiJvcmRlcnMtYXBp...",
  "token_type": "Bearer",
  "expires_in": 3600
}
```

The same request with `curl`, which is the fastest way to check an endpoint before writing any code:

```bash
curl -u my-client-id:my-client-secret \
     -d grant_type=client_credentials \
     -d scope=orders.read \
     http://localhost:5080/oauth/token
```

`-u` builds the Basic header for you, and `-d` builds a form body.

This shape (Basic auth + `grant_type=client_credentials` in a form body) is the standard **OAuth 2.0 client credentials** request. Your API's field names may differ. Check its docs, then adjust the body in one place ([Section 7](#7-variation-a-json-body-instead-of-a-form)).

---

## 3. The Simplest Version: Plain HttpClient

Here is the whole thing in one file, with nothing hidden. Create a console app (`dotnet new console -n Simple`) and put this in `Program.cs`:

```csharp
using System.Net.Http.Headers;
using System.Net.Http.Json;
using System.Text;
using System.Text.Json.Serialization;

const string tokenUrl = "http://localhost:5080/oauth/token";
const string clientId = "my-client-id";
const string clientSecret = "my-client-secret";

using var http = new HttpClient();

// 1. Basic auth = "Basic " + Base64("clientId:clientSecret")
string credentials = Convert.ToBase64String(
    Encoding.UTF8.GetBytes($"{clientId}:{clientSecret}"));

// 2. Build the request: header + body
using var request = new HttpRequestMessage(HttpMethod.Post, tokenUrl);
request.Headers.Authorization = new AuthenticationHeaderValue("Basic", credentials);
request.Content = new FormUrlEncodedContent(new Dictionary<string, string>
{
    ["grant_type"] = "client_credentials",
    ["scope"] = "orders.read"
});

// 3. Send it
using HttpResponseMessage response = await http.SendAsync(request);
response.EnsureSuccessStatusCode();

// 4. Read the JSON response
TokenResponse? token = await response.Content.ReadFromJsonAsync<TokenResponse>();

Console.WriteLine($"Token type : {token!.TokenType}");
Console.WriteLine($"Expires in : {token.ExpiresIn} seconds");
Console.WriteLine($"Token      : {token.AccessToken[..20]}...");

public sealed record TokenResponse(
    [property: JsonPropertyName("access_token")] string AccessToken,
    [property: JsonPropertyName("token_type")] string TokenType,
    [property: JsonPropertyName("expires_in")] int ExpiresIn);
```

Output:

```text
Token type : Bearer
Expires in : 3600 seconds
Token      : eyJhbGciOiJIUzI1NiIs...
```

The four numbered parts are the whole technique. Everything later in this post is these same four steps, organized better.

**1. The Basic header.** Join id and secret with a colon, turn the text into bytes, Base64 the bytes.

**2. The request.** `HttpRequestMessage` lets you set the header on *this one request*. `AuthenticationHeaderValue("Basic", credentials)` produces `Authorization: Basic <credentials>`; you don't write the word "Authorization" yourself. `FormUrlEncodedContent` turns the dictionary into `grant_type=client_credentials&scope=orders.read` and sets the `Content-Type` header for you.

**3. Send.** `EnsureSuccessStatusCode()` throws if the status is not 2xx.

**4. Read.** `ReadFromJsonAsync<TokenResponse>()` turns the JSON into an object. The `[JsonPropertyName]` attributes map `access_token` to `AccessToken`, because the JSON uses snake_case and C# doesn't.

Don't set the credentials on `http.DefaultRequestHeaders.Authorization`. That attaches your secret to **every** request that client ever sends, including ones to other hosts. Setting it on the `HttpRequestMessage` keeps it on the one request that needs it.
{: .notice--warning}

### Why not stop here?

This works, but it's not something to build an app on:

- **`new HttpClient()` per call is a trap.** Each one opens new connections. Under load you run out of sockets. One shared static client avoids that but can keep using a stale DNS address forever.
- **It asks for a new token every time.** That's slow, and many token endpoints rate-limit you.
- **The URL and secret are in the code.**
- **Every API call would have to remember to attach the token.**

The template fixes all four.

---

## 4. Why IHttpClientFactory

`IHttpClientFactory` is the built-in answer to the first problem, and it brings a few other things with it:

| You get | What it means |
|---|---|
| **Managed connections** | It pools and recycles the underlying connection handlers, so no socket exhaustion and no stale DNS. You create `HttpClient` objects freely; the expensive part is shared. |
| **Named clients** | Configure a client once under a name, then ask for it: `factory.CreateClient("TokenEndpoint")`. |
| **Typed clients** | A class that receives a ready-configured `HttpClient` in its constructor, e.g. `OrdersClient`. |
| **Handlers** | A pipeline every request passes through. This is how we attach the token automatically. |
| **Logging** | Every request is logged with its URL, status, and duration, for free. |

The template uses a **named client** to get the token and a **typed client** to call the API, so you see both.

---

## 5. The Template

### 5.1 The design

Five small pieces, each with one job:

```text
JwtClientDemo/
├── Auth/
│   ├── AuthOptions.cs         # settings: URL, id, secret, scope
│   ├── TokenResponse.cs       # shape of the JSON that comes back
│   ├── ITokenProvider.cs      # "give me a valid token"
│   ├── TokenProvider.cs       # gets the token, caches it        <- the core
│   └── BearerTokenHandler.cs  # adds the token to outgoing requests
├── Orders/
│   └── OrdersClient.cs        # typed client for the API you call
├── appsettings.json
└── Program.cs                 # wiring
```

How they connect at runtime:

```text
OrdersClient.GetOrdersAsync()
  HttpClient.GetAsync("api/orders")
    BearerTokenHandler.SendAsync()            # runs for every request
      TokenProvider.GetTokenAsync()
        cached and still valid?  -> return it
        otherwise                -> POST to token endpoint, cache, return
      add "Authorization: Bearer <token>"
    ...request goes out to the API
```

`OrdersClient` never mentions tokens. That's the goal: code that calls the API stays simple, and authentication lives in one place.

### 5.2 Create the project

```bash
dotnet new console -n JwtClientDemo
cd JwtClientDemo
dotnet add package Microsoft.Extensions.Hosting --version 10.0.15
dotnet add package Microsoft.Extensions.Http --version 10.0.15
```

Match the package version to your .NET version (10.x packages for .NET 10). In an **ASP.NET Core** project you can skip both packages; they're already included.

Add this to the `.csproj` so the console app can find its settings file:

```xml
<ItemGroup>
  <None Update="appsettings.json" CopyToOutputDirectory="PreserveNewest" />
</ItemGroup>
```

### 5.3 Settings: `appsettings.json`

```json
{
  "Auth": {
    "TokenUrl": "http://localhost:5080/oauth/token",
    "ClientId": "my-client-id",
    "ClientSecret": "",
    "Scope": "orders.read"
  },
  "OrdersApi": {
    "BaseUrl": "http://localhost:5080/"
  }
}
```

`ClientSecret` is empty **on purpose**. Secrets don't belong in a file that gets committed. Supply it from an environment variable instead. The double underscore means "nested under":

```bash
# macOS / Linux
export Auth__ClientSecret="my-client-secret"

# Windows PowerShell
$env:Auth__ClientSecret = "my-client-secret"
```

.NET configuration reads environment variables automatically and they override `appsettings.json`. In ASP.NET Core during development you can use `dotnet user-secrets set "Auth:ClientSecret" "..."` instead; in production, use your platform's secret store (for example Azure Key Vault).

### 5.4 `Auth/AuthOptions.cs`

```csharp
namespace JwtClientDemo.Auth;

/// <summary>Settings for the token endpoint. Bound from the "Auth" config section.</summary>
public sealed class AuthOptions
{
    public const string SectionName = "Auth";

    public string TokenUrl { get; set; } = "";
    public string ClientId { get; set; } = "";
    public string ClientSecret { get; set; } = "";
    public string Scope { get; set; } = "";

    public bool IsComplete() =>
        !string.IsNullOrWhiteSpace(TokenUrl) &&
        !string.IsNullOrWhiteSpace(ClientId) &&
        !string.IsNullOrWhiteSpace(ClientSecret);
}
```

A plain class whose property names match the JSON keys. `IsComplete()` lets the app fail with a clear message when a setting is missing, instead of a confusing 401 later.

### 5.5 `Auth/TokenResponse.cs`

```csharp
using System.Text.Json.Serialization;

namespace JwtClientDemo.Auth;

/// <summary>The JSON the token endpoint sends back.</summary>
public sealed record TokenResponse(
    [property: JsonPropertyName("access_token")] string AccessToken,
    [property: JsonPropertyName("token_type")] string TokenType,
    [property: JsonPropertyName("expires_in")] int ExpiresIn);
```

If your endpoint uses different field names (some return `token` or `accessToken`), this is the only file to change.

### 5.6 `Auth/ITokenProvider.cs`

```csharp
namespace JwtClientDemo.Auth;

public interface ITokenProvider
{
    /// <summary>Returns a valid access token, requesting a new one only when needed.</summary>
    Task<string> GetTokenAsync(CancellationToken cancellationToken = default);
}
```

One method. The rest of the app depends on this interface, which makes it easy to fake in unit tests.

### 5.7 `Auth/TokenProvider.cs` (the core)

```csharp
using System.Diagnostics.CodeAnalysis;
using System.Net.Http.Headers;
using System.Net.Http.Json;
using System.Text;
using Microsoft.Extensions.Options;

namespace JwtClientDemo.Auth;

/// <summary>
/// Gets a JWT from the token endpoint and caches it until shortly before it expires.
/// Registered as a singleton so the whole app shares one token.
/// </summary>
public sealed class TokenProvider : ITokenProvider
{
    public const string HttpClientName = "TokenEndpoint";

    // Refresh a little early so a token never expires halfway through a request.
    private static readonly TimeSpan ExpiryMargin = TimeSpan.FromSeconds(60);

    private readonly IHttpClientFactory _httpClientFactory;
    private readonly AuthOptions _options;
    private readonly TimeProvider _time;
    private readonly SemaphoreSlim _refreshLock = new(1, 1);

    private string? _cachedToken;
    private DateTimeOffset _refreshAfter = DateTimeOffset.MinValue;

    public TokenProvider(
        IHttpClientFactory httpClientFactory,
        IOptions<AuthOptions> options,
        TimeProvider time)
    {
        _httpClientFactory = httpClientFactory;
        _options = options.Value;
        _time = time;
    }

    public async Task<string> GetTokenAsync(CancellationToken cancellationToken = default)
    {
        if (TryGetCachedToken(out string? token))
            return token;

        // Only one caller refreshes; the others wait and then reuse the new token.
        await _refreshLock.WaitAsync(cancellationToken);
        try
        {
            if (TryGetCachedToken(out token))
                return token;

            TokenResponse response = await RequestTokenAsync(cancellationToken);

            _cachedToken = response.AccessToken;
            _refreshAfter = _time.GetUtcNow().AddSeconds(response.ExpiresIn) - ExpiryMargin;

            return _cachedToken;
        }
        finally
        {
            _refreshLock.Release();
        }
    }

    private bool TryGetCachedToken([NotNullWhen(true)] out string? token)
    {
        token = _cachedToken;
        return token is not null && _time.GetUtcNow() < _refreshAfter;
    }

    private async Task<TokenResponse> RequestTokenAsync(CancellationToken cancellationToken)
    {
        HttpClient http = _httpClientFactory.CreateClient(HttpClientName);

        using var request = new HttpRequestMessage(HttpMethod.Post, _options.TokenUrl);
        request.Headers.Authorization = CreateBasicAuthHeader(_options.ClientId, _options.ClientSecret);
        request.Content = CreateRequestBody();

        using HttpResponseMessage response = await http.SendAsync(request, cancellationToken);

        if (!response.IsSuccessStatusCode)
        {
            string error = await response.Content.ReadAsStringAsync(cancellationToken);
            throw new HttpRequestException(
                $"Token request failed: {(int)response.StatusCode} {response.ReasonPhrase}. Body: {error}",
                inner: null,
                response.StatusCode);
        }

        TokenResponse? token = await response.Content.ReadFromJsonAsync<TokenResponse>(cancellationToken);

        if (string.IsNullOrEmpty(token?.AccessToken))
            throw new InvalidOperationException("Token endpoint returned no access_token.");

        return token;
    }

    // Basic auth = "Basic " + Base64("id:secret")
    private static AuthenticationHeaderValue CreateBasicAuthHeader(string id, string secret)
    {
        string encoded = Convert.ToBase64String(Encoding.UTF8.GetBytes($"{id}:{secret}"));
        return new AuthenticationHeaderValue("Basic", encoded);
    }

    // The request body. Change this one method if your API wants different fields or JSON.
    private HttpContent CreateRequestBody()
    {
        var fields = new Dictionary<string, string> { ["grant_type"] = "client_credentials" };

        if (!string.IsNullOrEmpty(_options.Scope))
            fields["scope"] = _options.Scope;

        return new FormUrlEncodedContent(fields);
    }
}
```

This is the file to understand. Reading it top to bottom:

**`GetTokenAsync` is the only public method.** Its logic is:

```text
if the cached token is still good -> return it          (fast path, no lock)
take the lock
  check the cache again                                  (someone may have just refreshed)
  request a new token, store it, store when to refresh
release the lock
```

**Why a lock?** When the token expires, 20 requests might all notice at the same moment. Without a lock, all 20 would call the token endpoint. With it, one does and 19 wait briefly and reuse the result. I tested exactly that: 20 parallel callers produced **one** token request. The lock is a `SemaphoreSlim(1, 1)` because a normal `lock` can't contain `await`; I explain that in [SemaphoreSlim for Beginners]({% post_url 2026-12-08-semaphoreslim-for-beginners %}).

**Why check the cache twice?** The second check is for the 19 callers who were waiting. When they get the lock, the token is already fresh, so they return it instead of requesting again.

**Why `ExpiryMargin`?** If a token is valid for 3600 seconds and you use it at second 3599, it can expire before the API finishes reading your request. Refreshing 60 seconds early avoids that.

**`RequestTokenAsync` is Section 3 again**: build the request, set the Basic header, set the body, send, read. Two differences:

- The `HttpClient` comes from `_httpClientFactory.CreateClient(HttpClientName)`. Creating one per call is correct and cheap with the factory. Don't store it in a field.
- On failure it reads the response body and includes it in the exception. Token endpoints usually say *why* they refused (`invalid_client`, `invalid_scope`), and `EnsureSuccessStatusCode()` throws that information away.

**`CreateBasicAuthHeader` and `CreateRequestBody` are separate on purpose.** They're the two things that differ between APIs, so they're the two things you'll edit.

**`TimeProvider`** is .NET's built-in clock abstraction. Using it instead of `DateTimeOffset.UtcNow` means a unit test can fast-forward time to check that the token really refreshes.

`TokenProvider` is registered as a **singleton** (one token for the whole app). That's why it takes `IHttpClientFactory` and not an `HttpClient`: a singleton that holds on to one `HttpClient` forever would defeat the factory's connection recycling.
{: .notice--warning}

### 5.8 `Auth/BearerTokenHandler.cs`

```csharp
using System.Net.Http.Headers;

namespace JwtClientDemo.Auth;

/// <summary>Adds "Authorization: Bearer {token}" to every request that passes through it.</summary>
public sealed class BearerTokenHandler : DelegatingHandler
{
    private readonly ITokenProvider _tokenProvider;

    public BearerTokenHandler(ITokenProvider tokenProvider) => _tokenProvider = tokenProvider;

    protected override async Task<HttpResponseMessage> SendAsync(
        HttpRequestMessage request, CancellationToken cancellationToken)
    {
        string token = await _tokenProvider.GetTokenAsync(cancellationToken);
        request.Headers.Authorization = new AuthenticationHeaderValue("Bearer", token);

        return await base.SendAsync(request, cancellationToken);
    }
}
```

A `DelegatingHandler` sits between your code and the network. Every request from a client it's attached to passes through `SendAsync`. Ours does one thing, adds the header, then passes the request on with `base.SendAsync`.

### 5.9 `Orders/OrdersClient.cs`

```csharp
using System.Net.Http.Json;

namespace JwtClientDemo.Orders;

public sealed record Order(int Id, string Item, decimal Total);

/// <summary>Typed client for the protected API. It knows nothing about tokens.</summary>
public sealed class OrdersClient
{
    private readonly HttpClient _http;

    public OrdersClient(HttpClient http) => _http = http;

    public async Task<IReadOnlyList<Order>> GetOrdersAsync(CancellationToken cancellationToken = default)
    {
        List<Order>? orders = await _http.GetFromJsonAsync<List<Order>>("api/orders", cancellationToken);
        return orders ?? [];
    }
}
```

A typed client. The `HttpClient` it receives already has the base URL and the token handler attached, so the method is just "GET this path and parse it". Replace this class with one for your own API.

### 5.10 `Program.cs`

```csharp
using JwtClientDemo.Auth;
using JwtClientDemo.Orders;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

HostApplicationBuilder builder = Host.CreateApplicationBuilder(args);

// 1. Settings
builder.Services
    .AddOptions<AuthOptions>()
    .Bind(builder.Configuration.GetSection(AuthOptions.SectionName))
    .Validate(options => options.IsComplete(), "Auth settings are incomplete: TokenUrl, ClientId and ClientSecret are required.")
    .ValidateOnStart();

// 2. Getting the token
builder.Services.AddSingleton(TimeProvider.System);
builder.Services.AddHttpClient(TokenProvider.HttpClientName, client =>
{
    client.Timeout = TimeSpan.FromSeconds(15);
});
builder.Services.AddSingleton<ITokenProvider, TokenProvider>();

// 3. Using the token
builder.Services.AddTransient<BearerTokenHandler>();
builder.Services
    .AddHttpClient<OrdersClient>(client =>
    {
        client.BaseAddress = new Uri(builder.Configuration["OrdersApi:BaseUrl"]!);
    })
    .AddHttpMessageHandler<BearerTokenHandler>();

using IHost host = builder.Build();

// ---- Try it ----
var tokens = host.Services.GetRequiredService<ITokenProvider>();
string token = await tokens.GetTokenAsync();
Console.WriteLine($"Got a token: {token[..20]}...");

string again = await tokens.GetTokenAsync();
Console.WriteLine($"Second call reused the cached token: {ReferenceEquals(token, again)}");

var orders = host.Services.GetRequiredService<OrdersClient>();
foreach (Order order in await orders.GetOrdersAsync())
    Console.WriteLine($"Order {order.Id}: {order.Item} ({order.Total:C})");
```

The registration in three blocks:

| Block | Line | Why |
|---|---|---|
| **1. Settings** | `.Bind(...)` | Fill `AuthOptions` from the `"Auth"` config section |
| | `.Validate(...)` | Fail with a clear message if something is missing |
| | `.ValidateOnStart()` | In a hosted app (ASP.NET Core), run that check at startup, not on first use |
| **2. Getting** | `AddHttpClient(name, ...)` | The **named client** used for the token request |
| | `AddSingleton<ITokenProvider, ...>` | One provider, so one cached token, for the whole app |
| **3. Using** | `AddTransient<BearerTokenHandler>()` | Handlers must be registered before they can be attached |
| | `AddHttpClient<OrdersClient>(...)` | The **typed client**, with its base URL |
| | `.AddHttpMessageHandler<...>()` | Attach the token handler to that client only |

Notice the token client has **no** `BearerTokenHandler`. If it did, getting a token would require a token, which would require a token...

### 5.11 Run it

With the secret set (5.3) and the test server from Section 9 running:

```bash
dotnet run
```

```text
Got a token: eyJhbGciOiJIUzI1NiIs...
Second call reused the cached token: True
Order 1: Keyboard ($49.99)
Order 2: Monitor ($189.00)
```

You'll also see `info:` log lines from `HttpClient` showing each request and its status. I left them out above. They show exactly one `POST .../oauth/token`, even though the token was needed three times.

Two failure cases, so you recognize them. With the secret **not set**, the app stops before any HTTP request:

```text
Unhandled exception. Microsoft.Extensions.Options.OptionsValidationException: Auth settings are incomplete: TokenUrl, ClientId and ClientSecret are required.
```

With the **wrong** secret, the error carries the server's reason:

```text
Unhandled exception. System.Net.Http.HttpRequestException: Token request failed: 401 Unauthorized. Body: {"error":"invalid_client"}
```

---

## 6. Using the Template in ASP.NET Core

Nothing changes except where the registration lives. In an ASP.NET Core `Program.cs`, `builder.Services` is the same service collection, so blocks 1 to 3 from 5.10 paste in unchanged. Then inject the typed client wherever you need it:

```csharp
app.MapGet("/my-orders", async (OrdersClient orders, CancellationToken cancellationToken) =>
    await orders.GetOrdersAsync(cancellationToken));
```

The same works in a controller or any service: add `OrdersClient` as a constructor parameter.

---

## 7. Variation: A JSON Body Instead of a Form

Some APIs want the body as JSON, for example a login endpoint that takes a username and password alongside the Basic header:

```http
POST /api/auth/token HTTP/1.1
Authorization: Basic bXktY2xpZW50LWlkOm15LWNsaWVudC1zZWNyZXQ=
Content-Type: application/json; charset=utf-8

{"username":"thomas","password":"P@ssw0rd!"}
```

Only `CreateRequestBody` changes:

```csharp
// The request body, sent as JSON.
private HttpContent CreateRequestBody() =>
    JsonContent.Create(new
    {
        username = _options.Username,
        password = _options.Password
    });
```

Add `Username` and `Password` to `AuthOptions` (and supply the password the same way as the secret). `JsonContent.Create` serializes the object and sets `Content-Type: application/json` for you. I ran this against the test server's JSON endpoint and got a `200` with a token.

Which one does your API want? Its docs will say, and the error is a good hint: sending JSON to an endpoint that expects a form (or the reverse) usually returns **415 Unsupported Media Type** or **400 Bad Request**.

| Body type | Class | Content-Type it sets |
|---|---|---|
| Form | `new FormUrlEncodedContent(dictionary)` | `application/x-www-form-urlencoded` |
| JSON | `JsonContent.Create(object)` | `application/json; charset=utf-8` |

---

## 8. Checklist: Adapting This to a Real API

When you copy the template into a new project, these are the only things to touch:

1. **`appsettings.json`**: token URL, client id, scope, API base URL.
2. **The secret**: set `Auth__ClientSecret` (or your secret store). Never commit it.
3. **`CreateRequestBody`**: the fields your endpoint expects, form or JSON.
4. **`TokenResponse`**: the JSON field names your endpoint returns.
5. **`OrdersClient`**: replace with a typed client for your API.
6. **Namespaces**: rename `JwtClientDemo` to your project's name.

Things you should **not** need to touch: `GetTokenAsync`, `BearerTokenHandler`, and the registration structure.

---

## 9. A Test Server to Try It Against

You don't need this for real work, but it lets you run the template without a real API. It issues real signed JWTs and has one protected endpoint.

```bash
dotnet new web -n TokenServer
cd TokenServer
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer --version 10.0.15
```

Replace `Program.cs`:

```csharp
using System.Security.Claims;
using System.Text;
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.IdentityModel.JsonWebTokens;
using Microsoft.IdentityModel.Tokens;

// Test values only. A real server keeps these in a secret store.
const string ClientId = "my-client-id";
const string ClientSecret = "my-client-secret";
var signingKey = new SymmetricSecurityKey(
    Encoding.UTF8.GetBytes("local-test-signing-key-at-least-32-bytes-long!"));

var builder = WebApplication.CreateBuilder(args);

builder.Services
    .AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidIssuer = "token-server",
            ValidAudience = "orders-api",
            IssuerSigningKey = signingKey
        };
    });
builder.Services.AddAuthorization();

var app = builder.Build();
app.UseAuthentication();
app.UseAuthorization();

// Variation A: Basic auth header + form body (OAuth 2.0 client credentials).
app.MapPost("/oauth/token", async (HttpRequest request) =>
{
    if (!HasValidBasicAuth(request))
        return Results.Json(new { error = "invalid_client" }, statusCode: 401);

    if (!request.HasFormContentType)
        return Results.BadRequest(new { error = "invalid_request" });

    var form = await request.ReadFormAsync();
    if (form["grant_type"] != "client_credentials")
        return Results.BadRequest(new { error = "unsupported_grant_type" });

    return Results.Ok(CreateTokenResponse(ClientId, form["scope"].ToString()));
});

// Variation B: Basic auth header + JSON body.
app.MapPost("/api/auth/token", (HttpRequest request, LoginBody body) =>
{
    if (!HasValidBasicAuth(request))
        return Results.Json(new { error = "invalid_client" }, statusCode: 401);

    if (body.Username != "thomas" || body.Password != "P@ssw0rd!")
        return Results.Json(new { error = "invalid_grant" }, statusCode: 400);

    return Results.Ok(CreateTokenResponse(body.Username, "orders.read"));
});

// A protected endpoint to try the token on.
app.MapGet("/api/orders", (ClaimsPrincipal user) => new[]
{
    new { Id = 1, Item = "Keyboard", Total = 49.99m },
    new { Id = 2, Item = "Monitor", Total = 189.00m }
}).RequireAuthorization();

app.Run();

bool HasValidBasicAuth(HttpRequest request)
{
    string header = request.Headers.Authorization.ToString();
    if (!header.StartsWith("Basic ", StringComparison.OrdinalIgnoreCase))
        return false;

    try
    {
        string decoded = Encoding.UTF8.GetString(Convert.FromBase64String(header["Basic ".Length..]));
        return decoded == $"{ClientId}:{ClientSecret}";
    }
    catch (FormatException)
    {
        return false;
    }
}

object CreateTokenResponse(string subject, string scope)
{
    const int lifetimeSeconds = 3600;

    string jwt = new JsonWebTokenHandler().CreateToken(new SecurityTokenDescriptor
    {
        Issuer = "token-server",
        Audience = "orders-api",
        Subject = new ClaimsIdentity([new Claim("sub", subject), new Claim("scope", scope)]),
        Expires = DateTime.UtcNow.AddSeconds(lifetimeSeconds),
        SigningCredentials = new SigningCredentials(signingKey, SecurityAlgorithms.HmacSha256)
    });

    return new { access_token = jwt, token_type = "Bearer", expires_in = lifetimeSeconds };
}

record LoginBody(string Username, string Password);
```

Run it on the port the client expects:

```bash
dotnet run --urls http://localhost:5080
```

Quick checks with `curl` (these are the responses I got):

| Request | Result |
|---|---|
| `POST /oauth/token` with no credentials | `401 Unauthorized` |
| `POST /oauth/token` with `-u my-client-id:my-client-secret` and the form body | `200` with a token |
| `GET /api/orders` with no token | `401` |

This server uses plain HTTP so it runs without certificate setup. That's fine on `localhost` only. Against anything real, the token URL must be `https://`, because Basic credentials are readable by anyone who can see the traffic.
{: .notice--warning}

### What's inside the token?

A JWT is three Base64 parts separated by dots: header, payload, signature. Decoding the payload of a token from the test server gives:

```json
{
  "aud": "orders-api",
  "iss": "token-server",
  "exp": 1796759132,
  "sub": "my-client-id",
  "scope": "orders.read",
  "iat": 1796755532,
  "nbf": 1796755532
}
```

`exp` minus `iat` is 3600, the same as `expires_in`. This is useful for debugging ("does my token have the right scope?"), but the **client doesn't need to decode or validate it**. Validating the signature is the API's job. Also remember the payload is only encoded, not encrypted, so don't paste real production tokens into online decoders.

---

## 10. Troubleshooting

| Symptom | Likely cause |
|---|---|
| `401` with `invalid_client` | Wrong id or secret, or the secret isn't being loaded. Check for a trailing space or newline in the value. |
| `401` but `curl` works | The header is malformed. It must be `Base64("id:secret")` with a colon, and the scheme is `Basic`, with the encoded value passed separately. |
| `400` with `unsupported_grant_type` or `invalid_request` | The body's field names or values don't match what the endpoint expects. |
| `415 Unsupported Media Type` | Form vs JSON mismatch. See Section 7. |
| Token request succeeds but `AccessToken` is null | The JSON field name doesn't match `[JsonPropertyName]` in `TokenResponse`. Print the raw response body to see the real names. |
| API returns `401` even with a token | Wrong scope or audience, or the token is for a different environment. Decode the payload and compare with what the API expects. |
| `OptionsValidationException` at startup | A required setting is empty. Usually the secret's environment variable isn't set in the shell that runs the app. |
| An exception on the first API call saying `BearerTokenHandler` can't be resolved | The `AddTransient<BearerTokenHandler>()` line is missing. |
| Works locally, fails after a long time in production | A long-lived `HttpClient` with stale DNS. Make sure nothing stores the client from `CreateClient` in a singleton's field. |

And a few rules worth keeping:

- **Never log the token or the secret.** The built-in `HttpClient` logging at `Information` level records the method, URL, status, and duration, not the headers. Don't add your own logging that prints them.
- **Never put credentials in `DefaultRequestHeaders`.**
- **Always pass the `CancellationToken` through**, so a cancelled request doesn't keep waiting on the token endpoint.

---

## 11. Recap

- Getting a JWT is **one POST**: Basic header (`Base64("id:secret")`) plus a body, returning JSON with `access_token` and `expires_in`.
- With plain `HttpClient` that's four steps: encode credentials, build the request, send, read.
- The template wraps those steps in a **`TokenProvider`** that caches the token and refreshes it safely, and a **`BearerTokenHandler`** that attaches it to every API call.
- `IHttpClientFactory` supplies the clients: a **named client** for the token request, a **typed client** for the API.
- To reuse it, change the settings, the body, the response shape, and the typed client. Leave the rest.

Related posts:

- [SemaphoreSlim for Beginners]({% post_url 2026-12-08-semaphoreslim-for-beginners %}): the async lock used in `TokenProvider`.
- [Dependency Injection in .NET: From Lifecycles to Keyed Services]({% post_url 2026-06-08-dependency-injection-deep-dive-dotnet %}): singleton vs transient, which matters for the provider and the handler.
- [Securing .NET 10 Web APIs with OAuth 2.0 and OpenID Connect]({% post_url 2026-03-30-securing-dotnet-10-web-api-with-oauth-oidc %}): the server side of this exchange.

References:

- [IHttpClientFactory with .NET (Microsoft Learn)](https://learn.microsoft.com/en-us/dotnet/core/extensions/httpclient-factory)
- [Guidelines for using HttpClient (Microsoft Learn)](https://learn.microsoft.com/en-us/dotnet/fundamentals/networking/http/httpclient-guidelines)
- [Make HTTP requests with HttpClient (Microsoft Learn)](https://learn.microsoft.com/en-us/dotnet/fundamentals/networking/http/httpclient)
- [RFC 6749, section 4.4: Client Credentials Grant](https://datatracker.ietf.org/doc/html/rfc6749#section-4.4)
- [RFC 7617: The 'Basic' HTTP Authentication Scheme](https://datatracker.ietf.org/doc/html/rfc7617)
