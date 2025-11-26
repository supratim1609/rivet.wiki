# API Reference

## RivetServer

### Creating a Server

```dart
final app = RivetServer();
```

### Routes

#### GET
```dart
app.get('/path', (req) {
  return RivetResponse.json({'data': 'value'});
});
```

#### POST
```dart
app.post('/path', (req) async {
  final body = await req.json();
  return RivetResponse.json(body);
});
```

#### PUT
```dart
app.put('/path/:id', (req) {
  final id = req.params['id'];
  return RivetResponse.json({'updated': id});
});
```

#### DELETE
```dart
app.delete('/path/:id', (req) {
  return RivetResponse.json({'deleted': req.params['id']});
});
```

### Request Object

```dart
app.get('/example', (req) {
  // Path parameters
  final id = req.params['id'];
  
  // Query parameters
  final page = req.query['page'];
  
  // Headers
  final auth = req.headers['authorization'];
  
  // Body (for POST/PUT)
  final body = await req.json();
  
  return RivetResponse.json({});
});
```

### Response Types

```dart
// JSON
RivetResponse.json({'key': 'value'})

// Text
RivetResponse.text('Hello')

// HTML
RivetResponse.html('<h1>Hello</h1>')

// Custom status
RivetResponse.json({'error': 'Not found'}, statusCode: 404)
```

### Middleware

```dart
// CORS
app.use(cors());

// JWT
app.use(jwt(secret: 'secret'));

// Rate Limiting
app.use(rateLimit(max: 100));

// Static Files
app.use(createStaticHandler('public'));
```

## Middleware Reference

### CORS

```dart
app.use(cors(
  allowedOrigins: ['https://example.com'],
  allowedMethods: ['GET', 'POST'],
  allowCredentials: true,
));
```

### JWT Authentication

```dart
app.use(jwt(
  secret: 'your-secret-key',
  algorithms: ['HS256'],
));
```

### Rate Limiting

```dart
app.use(rateLimit(
  max: 100,           // Max requests
  windowMs: 60000,    // Per minute
));
```

## Database Adapters

### PostgreSQL

```dart
final db = PostgresAdapter('postgresql://user:pass@localhost:5432/db');
await db.connect();

final users = await db.query('SELECT * FROM users');
```

### MongoDB

```dart
final db = MongoAdapter('mongodb://localhost:27017/mydb');
await db.connect();

final users = await db.collection('users').find().toList();
```

### MySQL

```dart
final db = MySQLAdapter('mysql://user:pass@localhost:3306/db');
await db.connect();

final users = await db.query('SELECT * FROM users');
```
