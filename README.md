# School Bus Tracking System – HTTP Relay

FastAPI HTTP Relay for communication between ESP32 + SIM800L and the main backend.

The relay allows SIM800L devices to send HTTP requests while forwarding them to the backend through Cloudflare HTTPS.

### Technology Stack
- Python 3.10+
- FastAPI
- HTTPX
- Uvicorn
- ngrok
- Cloudflare Tunnel

### 1. Prerequisites
- Git
- Python 3.10+
- ngrok

### 2. Clone Repository

```bash
git clone https://github.com/patilamar184/bus-tracking-http-relay.git
cd bus-tracking-http-relay
```

### 3. Create Virtual Environment

```bash
python -m venv .venv
.venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure Environment

Create `.env`:

```cmd
copy .env.example .env
```

Configure:

```env
BACKEND_URL=https://YOUR-CLOUDFLARE-URL.trycloudflare.com
```

**Important:** Whenever the Cloudflare URL changes, update `BACKEND_URL` and restart the relay.

### 6. Start HTTP Relay

```bash
uvicorn relay:app --host 0.0.0.0 --port 8080
```

Test:

```bash
curl.exe http://localhost:8080/
```

### 7. Start ngrok Tunnel

Open another terminal:

```bash
ngrok http 8080
```

Copy the generated public HTTP URL.

Example:

```text
http://example.ngrok-free.dev
```

Use this URL in the ESP32 firmware.

### 8. ESP32 Configuration

```cpp
const char RELAY_URL[] = "http://YOUR-NGROK-URL";

const char DEVICE_ID[] = "BUS-2";

const char API_KEY[] = "YOUR_DEVICE_API_KEY";
```

If the ngrok URL changes, update the firmware and upload it again.

### 9. Supported Endpoints

| Method | Endpoint |
|---|---|
| POST | `/api/device/heartbeat` |
| POST | `/api/device/location` |

The relay forwards the JSON body and `X-API-Key` header to the backend.

### 10. Security Notes
- Never expose API keys or `.env` files.
- HTTP communication between SIM800L and ngrok is unencrypted.
- This architecture is intended for prototype testing.

### Related Repositories
- Backend: https://github.com/patilamar184/bus-tracking-system-backend
- Frontend: https://github.com/patilamar184/bus-tracking-system-frontend