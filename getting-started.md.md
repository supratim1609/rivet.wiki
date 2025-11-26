# Getting Started

## Your First API in 5 Minutes

### Step 1: Install Rivet

Add to `pubspec.yaml`:

```yaml
dependencies:
  rivet: ^1.0.1
```

Run:
```bash
dart pub get
```

### Step 2: Create Your Server

Create `server.dart`:

```dart
import 'package:rivet/rivet.dart';

void main() async {
  final app = RivetServer();
  
  // Simple route
  app.get('/hello', (req) {
    return RivetResponse.json({'message': 'Hello, Rivet!'});
  });
  
  // Dynamic route with parameters
  app.get('/user/:id', (req) {
    final userId = req.params['id'];
    return RivetResponse.json({
      'id': userId,
      'name': 'User $userId'
    });
  });
  
  // POST route
  app.post('/users', (req) async {
    final body = await req.json();
    return RivetResponse.json({
      'created': true,
      'user': body
    });
  });
  
  await app.listen(port: 3000);
  print('🚀 Server running on http://localhost:3000');
}
```

### Step 3: Run Your Server

```bash
dart run server.dart
```

### Step 4: Test Your API

```bash
# Test GET
curl http://localhost:3000/hello

# Test dynamic route
curl http://localhost:3000/user/123

# Test POST
curl -X POST http://localhost:3000/users \
  -H "Content-Type: application/json" \
  -d '{"name":"John","email":"john@example.com"}'
```

## Add Middleware

```dart
import 'package:rivet/rivet.dart';

void main() async {
  final app = RivetServer();
  
  // Enable CORS
  app.use(cors());
  
  // Add JWT authentication
  app.use(jwt(secret: 'your-secret-key'));
  
  // Protected route
  app.get('/protected', (req) {
    return RivetResponse.json({'message': 'You are authenticated!'});
  });
  
  await app.listen(port: 3000);
}
```

## Next Steps

- [Middleware Guide](middleware.md)
- [Database Integration](database.md)
- [Deploy to Production](deployment.md)

## Examples

Check out complete examples:
- [Basic REST API](https://github.com/supratim1609/rivet/blob/main/example/rivet_example.dart)
- [Full Client Generation](https://github.com/supratim1609/rivet/blob/main/example/full_client_example.dart)
