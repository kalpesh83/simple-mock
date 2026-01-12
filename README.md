# Simple Mock Server

A lightweight, customizable mock server built with Kotlin and Ktor that allows you to mock API responses for development and testing. Perfect for use with proxy tools like Charles Proxy or Proxyman.

## Overview

Simple Mock Server is a real HTTP server that behaves like an actual backend, not just a proxy interceptor. This gives you the flexibility to add custom business logic, simulate real-world scenarios, and create dynamic responses based on request parameters.

## Why Use a Mock Server Instead of Just a Proxy?

While proxy tools like Charles or Proxyman are great for intercepting and modifying requests, a dedicated mock server offers several advantages:

### 🚀 **Real Server Behavior**
- Acts as a genuine HTTP server with proper request/response handling
- Supports all HTTP methods (GET, POST, PUT, DELETE, PATCH)
- Handles CORS, headers, and content negotiation correctly
- Can simulate network delays and timeouts

### 🧠 **Custom Business Logic**
- Add conditional logic based on request parameters
- Implement pagination, filtering, and sorting
- Simulate different response scenarios (success, error, edge cases)
- Create dynamic responses that change based on input

### 🔧 **Easy Customization**
- Write custom Kotlin code for complex scenarios
- Parse and validate request payloads
- Generate dynamic data or transform existing responses
- Implement authentication and authorization logic

### 🎯 **Better Testing**
- Test error handling and edge cases
- Simulate slow or unreliable network conditions
- Create reproducible test scenarios
- Test without depending on external services

## Features

- ✅ **Simple Setup**: Easy to configure and run
- ✅ **JSON Response Support**: Serve static JSON files or generate dynamic responses
- ✅ **CORS Enabled**: Works seamlessly with web applications
- ✅ **Custom Routing**: Define routes for any API endpoint
- ✅ **Request Logging**: See all incoming requests in the console
- ✅ **Flexible Configuration**: Modify responses based on query parameters, headers, or body

## Getting Started

### Prerequisites

- Java 11 or higher
- Gradle (wrapper included)

### Running the Server

1. Clone or download this repository
2. Run the server:
   ```bash
   ./gradlew run
   ```

The server will start on `http://0.0.0.0:8080` by default.

### Configuration

Server configuration can be modified in `src/main/resources/application.yaml`:

```yaml
ktor:
    deployment:
        port: 8080  # Change port if needed
```

## Usage with Proxy Tools

### Setting Up with Charles Proxy

1. Start the mock server
2. In Charles Proxy, go to **Tools → Map Remote**
3. Map your target API domain to `0.0.0.0:8080`
4. All requests to the target API will now be routed to your mock server

### Setting Up with Proxyman

1. Start the mock server
2. In Proxyman, go to **Tools → Map Local**
3. Map your target API domain to `0.0.0.0:8080`
4. Enable the mapping and start intercepting requests

## Adding Custom API Endpoints

### Simple Static Response

Add a new route in your routing configuration file:

```kotlin
get("api/users") {
    call.respondFile(File("sample/users.json"))
}
```

### Dynamic Response with Logic

Add custom logic based on request parameters:

```kotlin
get("api/users") {
    val page = call.request.queryParameters["page"]?.toInt() ?: 1
    val limit = call.request.queryParameters["limit"]?.toInt() ?: 10
    
    // Custom logic here
    val response = if (page > 10) {
        UserResponse(users = emptyList(), hasMore = false)
    } else {
        UserResponse(users = getUsers(page, limit), hasMore = true)
    }
    
    call.respond(response)
}
```

### Simulating Network Delays

Add delays to simulate real-world network conditions:

```kotlin
get("api/data") {
    delay(500) // Simulate 500ms network delay
    call.respondFile(File("sample/data.json"))
}
```

### Handling POST Requests

Process request bodies and return dynamic responses:

```kotlin
post("api/submit") {
    val requestBody = call.receive<SubmitRequest>()
    
    // Custom validation and processing
    val response = if (requestBody.isValid()) {
        SubmitResponse(success = true, id = generateId())
    } else {
        SubmitResponse(success = false, error = "Invalid request")
    }
    
    call.respond(response)
}
```

## Project Structure

```
simple-mock/
├── src/main/kotlin/
│   ├── Application.kt          # Main application entry point
│   ├── HTTP.kt                 # HTTP configuration (CORS, JSON, etc.)
│   └── Routing.kt              # Define your API routes here
├── src/main/resources/
│   └── application.yaml        # Server configuration
└── build.gradle.kts           # Project dependencies
```

