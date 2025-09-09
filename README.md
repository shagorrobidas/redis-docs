# Install Redis (Ubuntu/Debian)
```
sudo apt update
```
```
sudo apt install redis-server
```
# Start Redis
```
sudo systemctl start redis
```

# Check if Redis is running
```
redis-cli ping
```
# Should respond with: PONG
