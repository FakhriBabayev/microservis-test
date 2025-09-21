# MicroservisEurekaDemo

Minimal multi-module demo with **Eureka Server + API Gateway + User Service**.

## Modules
- `discovery-server` — Eureka registry (port 8761)
- `ms-user` — simple REST service registered in Eureka (port 8082)
- `api-gateway` — Spring Cloud Gateway routing to `ms-user` via Eureka (port 8080)

## Run (IntelliJ recommended)
1. Open the root `build.gradle` in IntelliJ (Open as Project).
2. Run main classes in this order:
   - `com.unitech.discoveryserver.DiscoveryServerApplication`
   - `com.unitech.user.UserApplication`
   - `com.unitech.apigateway.ApiGatewayApplication`
3. Test:
   - Eureka UI: http://localhost:8761
   - Service direct: http://localhost:8082/api/v1/users
   - Through gateway: http://localhost:8080/api/v1/users

## Run with Gradle CLI (if installed)
```bash
gradle :discovery-server:bootRun
gradle :ms-user:bootRun
gradle :api-gateway:bootRun
```
