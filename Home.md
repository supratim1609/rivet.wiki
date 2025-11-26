# Rivet Documentation

Welcome to Rivet - the high-performance backend framework for Dart.

## 🚀 Quick Start

```dart
import 'package:rivet/rivet.dart';

void main() async {
  final app = RivetServer();
  
  app.get('/hello', (req) {
    return RivetResponse.json({'message': 'Hello, Rivet!'});
  });
  
  await app.listen(port: 3000);
}
```

## 📖 Documentation

- [Installation](installation.md)
- [Getting Started](getting-started.md)
- [API Reference](api-reference.md)
- [Middleware](middleware.md)
- [Database](database.md)
- [Deployment](deployment.md)
- [Performance](performance.md)

## 🔗 Links

- [GitHub](https://github.com/supratim1609/rivet)
- [pub.dev](https://pub.dev/packages/rivet)
- [Examples](https://github.com/supratim1609/rivet/tree/main/example)

## 💬 Community

- [Discord](#)
- [Twitter](#)
- [Issues](https://github.com/supratim1609/rivet/issues)
