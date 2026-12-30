# Contrato API - DAVS Hidro (v1)

Formato: `application/json`  
Fechas: ISO 8601 en UTC (ej. `2026-12-30T15:00:00Z`)

---

## 1. Enviar lectura de sensor (`ms-sensores`)

Usado por los dispositivos externos (Node-RED) para reportar telemetría en tiempo real.

- **Método**: `POST`
- **Ruta**: `/v1/telemetry`
- **Headers requeridos**:
  - `Content-Type: application/json`
  - `x-device-key: <clave-del-dispositivo>`

### Cuerpo (Request Body)

```json
{
  "eventId": "2f0c6f0e-8a3b-4c8e-9d0a-1b2c3d4e5f60",
  "recordedAt": "2026-12-30T15:00:00Z",
  "ph": 6.1,
  "temperatureC": 24.5,
  "humidityPct": 61
}
```

### Respuestas

- **`202 Accepted` (Éxito)**: La lectura fue recibida y procesada.
  ```json
  {
    "result": "applied"
  }
  ```
  *(También puede responder `"duplicate"` si el `eventId` ya existía, o `"stale"` si la lectura llegó atrasada).*

---

## 2. Crear un comando (`ms-actuadores`)

Usado por un operador para enviar una orden hacia un actuador físico (bomba o extractor).

- **Método**: `POST`
- **Ruta**: `/v1/greenhouses/{greenhouseId}/commands`
- **Headers requeridos**:
  - `Content-Type: application/json`
  - `Authorization: Bearer <jwt>`
  - `Idempotency-Key: <clave-unica-por-intento>`

### Cuerpo (Request Body)

```json
{
  "actuator": "pump",
  "action": "ON"
}
```

### Respuestas

- **`202 Accepted` (Éxito)**: El comando fue registrado en la base de datos y encolado para su envío a Node-RED.
  ```json
  {
    "id": "981c2a9e-4b3d-4c55-9a0e-1d2f3a4b5c6d",
    "greenhouseId": "6b1e0000-0000-0000-0000-000000000001",
    "actuator": "pump",
    "action": "ON",
    "status": "PENDING",
    "createdAt": "2026-12-30T15:01:00Z"
  }
  ```

---

## 3. Consultar comandos (`ms-actuadores`)

Obtiene el historial o estado actual de los comandos de un invernadero.

- **Método**: `GET`
- **Ruta**: `/v1/greenhouses/{greenhouseId}/commands`
- **Query Params (opcional)**: `?status=FAILED` (`PENDING`, `SENT`, `ACK`, `FAILED`)
- **Headers requeridos**:
  - `Authorization: Bearer <jwt>`

### Respuestas

- **`200 OK` (Éxito)**: Retorna la lista de comandos del invernadero.
  ```json
  [
    {
      "id": "981c2a9e-4b3d-4c55-9a0e-1d2f3a4b5c6d",
      "actuator": "pump",
      "action": "ON",
      "status": "FAILED",
      "lastError": "Timeout waiting for ACK from Node-RED",
      "createdAt": "2026-12-30T15:01:00Z"
    }
  ]
  ```

---

## 4. Códigos de error

| Código | Significado | Cuándo ocurre |
| :--- | :--- | :--- |
| `400 Bad Request` | Petición inválida | Faltan campos, `ph` fuera de 0–14, JSON mal formado o falta `Idempotency-Key`. |
| `401 Unauthorized` | No autenticado | Falta o es inválida la `x-device-key` o el token JWT. |
| `403 Forbidden` | Sin permiso | El usuario autenticado tiene rol `VIEWER` e intenta crear un comando. |
| `404 Not Found` | No encontrado | El invernadero o comando no existe (o pertenece a otro usuario). |
| `409 Conflict` | Conflicto | Se reutilizó una `Idempotency-Key` con un `actuator` o `action` diferente. |
| `500 Internal Server Error` | Error del servidor | Falla inesperada en el servidor. |