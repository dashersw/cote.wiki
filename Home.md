Welcome to the cote wiki!

## FAQ
### 1. Usage with PM2

Make sure you don't run any of your services in cluster mode. It messes up the service discovery since it tries to load balance the UDP ports used internally for this purpose.
