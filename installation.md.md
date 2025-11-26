# Installation

## Prerequisites

- Dart SDK 3.9.2 or higher

## Install from pub.dev

Add Rivet to your `pubspec.yaml`:

```yaml
dependencies:
  rivet: ^1.0.1
```

Then run:

```bash
dart pub get
```

## Verify Installation

Create a simple server:

```dart
import 'package:rivet/rivet.dart';

void main() async {
  final app = RivetServer();
  
  app.get('/hello', (req) {
    return RivetResponse.text('Rivet is installed!');
  });
  
  await app.listen(port: 3000);
  print('Server running on http://localhost:3000');
}
```

Run it:

```bash
dart run server.dart
```

Visit http://localhost:3000/hello - you should see "Rivet is installed!"

## Next Steps

- [Quick Start Guide](quick-start.md)
- [Build Your First API](first-api.md)
- [Explore Examples](https://github.com/supratim1609/rivet/tree/main/example)
