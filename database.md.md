# Database Integration

## Supported Databases

Rivet includes adapters for:
- PostgreSQL
- MySQL
- MongoDB

## PostgreSQL

### Setup

```dart
import 'package:rivet/rivet.dart';

final db = PostgresAdapter(
  'postgresql://user:password@localhost:5432/database'
);

await db.connect();
```

### Query

```dart
// Select
final users = await db.query('SELECT * FROM users WHERE active = @active', {
  'active': true
});

// Insert
await db.execute(
  'INSERT INTO users (name, email) VALUES (@name, @email)',
  {'name': 'John', 'email': 'john@example.com'}
);

// Update
await db.execute(
  'UPDATE users SET name = @name WHERE id = @id',
  {'name': 'Jane', 'id': 123}
);

// Delete
await db.execute('DELETE FROM users WHERE id = @id', {'id': 123});
```

### With Routes

```dart
app.get('/users', (req) async {
  final users = await db.query('SELECT * FROM users');
  return RivetResponse.json(users);
});

app.post('/users', (req) async {
  final body = await req.json();
  await db.execute(
    'INSERT INTO users (name, email) VALUES (@name, @email)',
    body
  );
  return RivetResponse.json({'created': true});
});
```

## MongoDB

### Setup

```dart
final db = MongoAdapter('mongodb://localhost:27017/mydb');
await db.connect();
```

### Operations

```dart
// Get collection
final users = db.collection('users');

// Find all
final allUsers = await users.find().toList();

// Find one
final user = await users.findOne({'email': 'john@example.com'});

// Insert
await users.insertOne({'name': 'John', 'email': 'john@example.com'});

// Update
await users.updateOne(
  {'email': 'john@example.com'},
  {'\$set': {'name': 'Jane'}}
);

// Delete
await users.deleteOne({'email': 'john@example.com'});
```

## MySQL

### Setup

```dart
final db = MySQLAdapter(
  'mysql://user:password@localhost:3306/database'
);
await db.connect();
```

### Query

```dart
final users = await db.query('SELECT * FROM users');
await db.execute('INSERT INTO users (name) VALUES (?)', ['John']);
```

## Connection Pooling

PostgreSQL adapter includes connection pooling:

```dart
final db = PostgresAdapter(
  'postgresql://localhost/db',
  poolSize: 10,  // Max 10 connections
);
```

## Error Handling

```dart
app.get('/users', (req) async {
  try {
    final users = await db.query('SELECT * FROM users');
    return RivetResponse.json(users);
  } catch (e) {
    return RivetResponse.json(
      {'error': 'Database error'},
      statusCode: 500
    );
  }
});
```

## Best Practices

1. **Use connection pooling** for PostgreSQL
2. **Close connections** when done
3. **Use parameterized queries** to prevent SQL injection
4. **Handle errors** gracefully
5. **Use transactions** for multiple operations

```dart
// Transaction example (PostgreSQL)
await db.transaction((conn) async {
  await conn.execute('INSERT INTO users ...');
  await conn.execute('INSERT INTO profiles ...');
});
```
