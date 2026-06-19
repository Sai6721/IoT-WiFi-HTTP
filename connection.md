# WiFi Connection Details

## Hardware

- ESP32 Development Board
- USB Cable

## WiFi Configuration

Replace the following values in the code:

- SSID = Your WiFi Name
- PASSWORD = Your WiFi Password

## Server Used

worldtimeapi.org

## Port

80

## HTTP Request

GET /api/ip HTTP/1.1

## Working

1. ESP32 connects to the WiFi network.
2. A connection is established with the server.
3. An HTTP GET request is sent.
4. The server returns data.
5. The response is displayed in the Serial Monitor.