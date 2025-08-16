# Event Registration — Facade Pattern (Bazel, Java client + Python microservices)

A small event registration system showcasing the **Facade Pattern**.  
The Java client calls a single facade (`EventFacade`) which hides two HTTP clients:
1) a **Token Generator** microservice (Flask, port 8080) and  
2) an **Event** microservice (Flask, port 8081).

The facade centralizes the flow (role check → get token → register → record preferences) so the UI code never touches the microservices directly.

## Overview
- **Client (Java, Bazel)**  
  - `EventFacade` coordinates calls.
  - `TokenGeneratorClient` → POST `http://localhost:8080/tokenGenerator/getToken`
  - `EventClient` → POST `http://localhost:8081/event/registerEvent` and `.../recordPreferences`
  - Console `Main` drives a simple menu.
- **Server (Python/Flask, Bazel)**  
  - **TokenGeneratorMicroservice** (port **8080**): returns a salted SHA-256 token for `name + id`.
  - **EventMicroservice** (port **8081**): verifies token, registers employee, records event preferences, exposes simple list endpoints.

**Role gating:** in `EventFacade`, only employees with role `MANAGER` are allowed to register.

## Tech Stack
- **Build:** Bazel (Bzlmod)  
- **Client:** Java 17, Spring Web (`RestTemplate`)  
- **Server:** Python 3.8, Flask

## Build & Run

### Prerequisites
- Bazel 
- JDK 17 on PATH
- Python 3.8 available for Bazel’s Python toolchain

> A `requirements_lock.txt` is already present. If you ever regenerate it:  
> `touch server-side/requirements_lock.txt && bazel run //server-side:requirements.update`

### 1) Start the Python microservices (two terminals)
```bash
# Terminal A
bazel run //server-side/TokenGeneratorMicroservice:token_generator_microservice
# serves: POST http://localhost:8080/tokenGenerator/getToken

# Terminal B
bazel run //server-side/EventMicroservice:event_microservice
# serves: POST http://localhost:8081/event/registerEvent
#        POST http://localhost:8081/event/recordPreferences
#        GET  http://localhost:8081/event/registeredList
#        GET  http://localhost:8081/event/preferencesList