# Micro-Architecture Guide: Multi-Project Docker Container Interconnect

This guide documents the multi-project architectural pattern used to interconnect independent `docker-compose` projects on a single Linux/Ubuntu host. It specifically outlines how to configure a centralized reverse proxy (e.g., Caddy, Nginx) running in one container ecosystem to securely route ingress traffic to a separate, isolated container network environment.

---

## The Problem Profile

When hosting multiple applications via separate `docker-compose.yml` deployments on the same physical server:
1. Each compose stack initializes its own isolated **User-Defined Bridge Network**.
2. A container inside Stack A cannot naturally resolve the network alias or the internal IP of a container running inside Stack B.
3. Attempting to use `reverse_proxy localhost:<port>` inside a reverse proxy container fails because `localhost` resolves internally to the proxy container itself, not the physical host loopback.

---

## The Host-Gateway Bridging Pattern

The optimal, zero-dependency pattern to bridge these networks relies on the Docker Host Gateway hook (`host.docker.internal`). This routes traffic out of the isolated container network, across the virtual bridge interface, and hooks into the host machine’s loopback adapter.

```
                  ┌────────────────────────────────────────────────────────┐
                  │                   UBUNTU LINUX HOST                    │
                  │                                                        │
┌──────────────┐  │  ┌──────────────────┐          ┌────────────────────┐  │
│ PUBLIC HTTP/ │  │  │ DOCKER COMPOSE A │          │  DOCKER COMPOSE B  │  │
│ HTTPS TRAFFIC│──┼─>│ (Inbound Edge)   │          │  (Internal App)    │  │
└──────────────┘  │  │                  │          │                    │  │
                  │  │ ┌──────────────┐ │          │ ┌────────────────┐ │  │
                  │  │ │    Caddy /   │ │          │ │ Backend Engine │ │  │
                  │  │ │ ReverseProxy │ │          │ │ (e.g., Python, │ │  │
                  │  │ └──────┬───────┘ │          │ │  Node, Go)     │ │  │
                  │  └────────┼─────────┘          │ └───────▲────────┘ │  │
                  │           │                    └─────────┼──────────┘  │
                  │           │ host.docker.internal         │             │
                  │           └──────────────────────────────┴───────────  │
                  │             (Maps to host-gateway on Port :8000)       │
                  └────────────────────────────────────────────────────────┘
```

---

## Deployment Blueprint

### 1. Inbound Stack Configuration (Project A)

Inject the `extra_hosts` declaration under your reverse proxy service definition. This forces the Docker daemon to write the host's bridge IP into the container's `/etc/hosts` file at startup.

```yaml
# project-a/compose.yml
services:
  caddy:
    image: dhimanparas20/caddy:latest  # Or alternative base images
    container_name: caddy
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    
    # --- CRITICAL NETWORK BRIDGE HOOK ---
    extra_hosts:
      - "host.docker.internal:host-gateway"
      
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
      - caddy_data:/data
      - caddy_config:/config
    networks:
      - edge-network

networks:
  edge-network:
    driver: bridge

volumes:
  caddy_data:
  caddy_config:
```

### 2. Upstream Target Application Configuration (Project B)

The second application must expose its internal service port explicitly to the host interface loopback. Ensure the service application binds its runtime to `0.0.0.0` inside its own wrapper container.

```yaml
# project-b/compose.yml
services:
  app:
    image: my-internal-app:latest
    container_name: upstream-app-service
    restart: unless-stopped
    
    # --- EXPOSE TO HOST INTERFACE ---
    ports:
      - "8000:8000"  # Format: "HOST_PORT:CONTAINER_PORT"
      
    networks:
      - internal-network
    command: uvicorn main:app --host 0.0.0.0 --port 8000 --proxy-headers

networks:
  internal-network:
    driver: bridge
```

### 3. Proxy Configuration Mapping

Configure your proxy server rules to trap incoming virtual hosts and fire them out through the newly instantiated network mapping hook.

#### Configuration Example (Caddyfile)
```caddy
# Inbound Edge Proxy Router File

app1.domain.local {
    # Traditional Intracompose routing (Same stack network)
    reverse_proxy internal-service-name:5050 
}

app2.domain.local {
    # Multi-Project Gateway routing (Across separate stacks via host)
    reverse_proxy host.docker.internal:8000
}
```

#### Alternative Configuration Example (Nginx `.conf`)
```nginx
server {
    listen 80;
    server_name app2.domain.local;

    location / {
        proxy_pass http://host.docker.internal:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

---

## Operations & State Verification

To activate configuration updates seamlessly across your container network layers:

1. **Rebuild the Structural Ingress Proxy Stack:**
   ```bash
   docker compose -f project-a/compose.yml up -d --force-recreate caddy
   ```

2. **Verify Environment Resolution Inside the Proxy:**
   Ensure the host-gateway alias is mapped accurately inside the runtime container namespace:
   ```bash
   docker compose -f project-a/compose.yml exec caddy getent hosts host.docker.internal
   ```

3. **Validate Port Listening States on Linux Host:**
   Confirm your target application is successfully monitoring inbound interface traffic on the expected physical port:
   ```bash
   ss -tulpn | grep :8000
   ```

---

## Security Hardening Guidelines

* **Restricting Interface Bindings:** If Project B's port exposure should be hidden from external public scans entirely, tighten your port mapping binding array declaration inside Project B's configuration to force local loopback constraint:
  ```yaml
  ports:
    - "127.0.0.1:8000:8000"
  ```
* **Firewall Adjustments (UFW):** If you leverage standard Ubuntu firewalls (`ufw`), standard docker traffic bypassing logic applies. If cross-bridge packet drop metrics occur, explicitly whitelist internal Docker bridge interfaces to talk to each other safely:
  ```bash
  sudo ufw route allow in on docker0 out on docker0
  ```