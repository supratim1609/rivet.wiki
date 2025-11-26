# Middleware

## Built-in Middleware

Rivet comes with several built-in middleware for common tasks.

### CORS

Enable Cross-Origin Resource Sharing:

```dart
import 'package:rivet/rivet.dart';

void main() async {
  final app = RivetServer();
  
  // Allow all origins
  app.use(cors());
  
  // Or configure specific origins
  app.use(cors(
    allowedOrigins: ['https://example.com', 'https://app.example.com'],
    allowedMethods: ['GET', 'POST', 'PUT', 'DELETE'],
    allowedHeaders: ['Content-Type', 'Authorization'],
    allowCredentials: true,
  ));
  
  await app.listen(port: 3000);
}
```

### JWT Authentication

Protect routes with JWT:

```dart
app.use(jwt(secret: 'your-secret-key'));

app.get('/protected', (req) {
  // This route requires valid JWT token
  final userId = req.user['id'];
  return RivetResponse.json({'userId': userId});
});
```

Generate tokens:

```dart
import 'package:dart_jsonwebtoken/dart_jsonwebtoken.dart';

final jwt = JWT({'id': '123', 'email': 'user@example.com'});
final token = jwt.sign(SecretKey('your-secret-key'));
```

### Rate Limiting

Prevent abuse with rate limiting:

```dart
app.use(rateLimit(
  max: 100,        // Max 100 requests
  windowMs: 60000, // Per minute
));
```

### Static File Serving

Serve static files:

```dart
app.use(createStaticHandler('public'));
```

Now files in `public/` are accessible:
- `public/index.html` → `http://localhost:3000/index.html`
- `public/style.css` → `http://localhost:3000/style.css`

### Request Logger

Log all requests:

```dart
app.use(requestLogger());
```

Output:
```
[2025-11-26 17:00:00] GET /user/123 200 2ms
```

## Custom Middleware

Create your own middleware:

```dart
Middleware customMiddleware() {
  return (req, next) async {
    // Before request
    print('Request: ${req.method} ${req.path}');
    
    // Call next middleware
    final response = await next(req);
    
    // After request
    print('Response: ${response.statusCode}');
    
    return response;
  };
}

// Use it
app.use(customMiddleware());
```

## Middleware Order

Middleware runs in the order you add it:

```dart
app.use(requestLogger());    // 1. Log request
app.use(cors());              // 2. Handle CORS
app.use(jwt(secret: 'key'));  // 3. Authenticate
app.use(rateLimit(max: 100)); // 4. Rate limit

app.get('/route', (req) {     // 5. Your route handler
  return RivetResponse.json({});
});
```

## Route-Specific Middleware

Apply middleware to specific routes:

```dart
// Global middleware
app.use(cors());

// Route-specific middleware
app.get('/admin', 
  middleware: [jwt(secret: 'key'), adminOnly()],
  (req) {
    return RivetResponse.json({'admin': true});
  }
);
```
