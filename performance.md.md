# Performance

## Benchmark Results

Rivet is designed for high performance.

### Stress Test Results

**Test Date:** November 26, 2025  
**Hardware:** Apple Silicon Mac

| Metric | Rivet | Express | Improvement |
|--------|-------|---------|-------------|
| **Requests/sec** | 36,867 | ~13,000 | **2.8x faster** |
| **Memory** | 27 MB | 58 MB | **53% less** |
| **Latency** | 2.7ms | ~7ms | **2.6x faster** |
| **Failed Requests** | 0 | 0 | **100% reliable** |

### Why Rivet is Fast

#### 1. Trie-Based Router
- O(path_length) lookup time
- No regex overhead
- Optimized for dynamic routes

```dart
// Fast route matching
app.get('/user/:id/posts/:postId', (req) {
  // Instant parameter extraction
  final userId = req.params['id'];
  final postId = req.params['postId'];
});
```

#### 2. Multi-Core by Default
- Uses all CPU cores via Dart isolates
- Automatic load balancing
- No manual clustering needed

```dart
// Automatically uses all cores
await app.listen(port: 3000);
```

#### 3. Native Compilation
- AOT compiled to machine code
- No JIT warmup time
- Minimal runtime overhead

```bash
# Compile to native binary
dart compile exe server.dart -o server
```

#### 4. Zero Dependencies
- No external package overhead
- Smaller binary size (5.6MB)
- Faster startup

## Performance Tips

### 1. Use Connection Pooling

```dart
final db = PostgresAdapter(
  'postgresql://localhost/db',
  poolSize: 10,  // Reuse connections
);
```

### 2. Enable Caching

```dart
final cache = Cache();

app.get('/expensive', (req) async {
  final cached = cache.get('result');
  if (cached != null) return RivetResponse.json(cached);
  
  final result = await expensiveOperation();
  cache.set('result', result, duration: Duration(minutes: 5));
  
  return RivetResponse.json(result);
});
```

### 3. Optimize Database Queries

```dart
// Bad: N+1 queries
for (var user in users) {
  final posts = await db.query('SELECT * FROM posts WHERE user_id = ?', [user.id]);
}

// Good: Single query with JOIN
final result = await db.query('''
  SELECT users.*, posts.*
  FROM users
  LEFT JOIN posts ON users.id = posts.user_id
''');
```

### 4. Use Streaming for Large Responses

```dart
app.get('/large-file', (req) {
  return RivetResponse.stream(
    File('large.json').openRead(),
    contentType: 'application/json',
  );
});
```

## Reproduce Benchmarks

```bash
git clone https://github.com/supratim1609/rivet
cd rivet
./benchmark/stress_test.sh
```

## Production Performance

Real-world performance depends on:
- Hardware specifications
- Network conditions
- Database queries
- Business logic complexity

For production optimization, see [Deployment Guide](deployment.md).

## Monitoring

Track performance in production:

```dart
app.use((req, next) async {
  final start = DateTime.now();
  final response = await next(req);
  final duration = DateTime.now().difference(start);
  
  print('${req.method} ${req.path} - ${duration.inMilliseconds}ms');
  
  return response;
});
```

## Comparison with Other Frameworks

| Framework | Language | RPS | Memory | Binary Size |
|-----------|----------|-----|--------|-------------|
| **Rivet** | Dart | 36,867 | 27 MB | 5.6 MB |
| Express | JavaScript | 13,000 | 58 MB | ~80 MB |
| Shelf | Dart | ~15,000 | ~30 MB | ~5 MB |
| Serverpod | Dart | ~18,000 | ~40 MB | ~15 MB |

*Benchmarks are approximate and vary by hardware/configuration*
