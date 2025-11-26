# Deployment

## Production Deployment

### Compile to Native Binary

```bash
dart compile exe bin/server.dart -o server
```

This creates a single executable with no dependencies.

### Run in Production

```bash
./server
```

## Docker Deployment

### Dockerfile

```dockerfile
FROM dart:stable AS build

WORKDIR /app
COPY pubspec.* ./
RUN dart pub get

COPY . .
RUN dart compile exe bin/server.dart -o server

FROM scratch
COPY --from=build /app/server /server
EXPOSE 3000
CMD ["/server"]
```

### Build and Run

```bash
docker build -t rivet-app .
docker run -p 3000:3000 rivet-app
```

## Cloud Platforms

### DigitalOcean

1. Create a Droplet (Ubuntu)
2. Upload your binary
3. Run with systemd:

```ini
[Unit]
Description=Rivet Server
After=network.target

[Service]
Type=simple
User=www-data
WorkingDirectory=/opt/rivet
ExecStart=/opt/rivet/server
Restart=always

[Install]
WantedBy=multi-user.target
```

### AWS EC2

1. Launch EC2 instance
2. Upload binary
3. Configure security groups (port 3000)
4. Run with PM2 or systemd

### Google Cloud Run

```bash
# Build container
docker build -t gcr.io/PROJECT-ID/rivet-app .

# Push to registry
docker push gcr.io/PROJECT-ID/rivet-app

# Deploy
gcloud run deploy rivet-app \
  --image gcr.io/PROJECT-ID/rivet-app \
  --platform managed \
  --region us-central1 \
  --allow-unauthenticated
```

## Environment Variables

```dart
import 'dart:io';

void main() async {
  final port = int.parse(Platform.environment['PORT'] ?? '3000');
  final dbUrl = Platform.environment['DATABASE_URL'] ?? 'postgresql://localhost/db';
  
  final app = RivetServer();
  await app.listen(port: port);
}
```

## Reverse Proxy (Nginx)

```nginx
server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

## SSL/HTTPS

Use Let's Encrypt with Nginx:

```bash
sudo certbot --nginx -d example.com
```

## Process Management

### systemd

```bash
sudo systemctl enable rivet
sudo systemctl start rivet
sudo systemctl status rivet
```

### PM2 (if using Node.js wrapper)

```bash
pm2 start server --name rivet
pm2 save
pm2 startup
```

## Monitoring

### Health Check Endpoint

```dart
app.get('/health', (req) {
  return RivetResponse.json({'status': 'ok'});
});
```

### Logging

```dart
app.use(requestLogger());
```

## Performance Tips

1. **Enable multi-core clustering** (already default in Rivet)
2. **Use connection pooling** for databases
3. **Enable gzip compression** (via Nginx)
4. **Use CDN** for static files
5. **Monitor memory usage**

## Scaling

### Horizontal Scaling

Run multiple instances behind a load balancer:

```
Load Balancer
    ├── Rivet Instance 1
    ├── Rivet Instance 2
    └── Rivet Instance 3
```

### Vertical Scaling

Rivet automatically uses all CPU cores, so adding more cores improves performance.

## Security Checklist

- [ ] Use HTTPS
- [ ] Set secure headers
- [ ] Enable rate limiting
- [ ] Use environment variables for secrets
- [ ] Keep dependencies updated
- [ ] Use JWT for authentication
- [ ] Validate all inputs
- [ ] Enable CORS properly
