Cloud communication uses the Ayla Networks API. It is the easiest way to get started but relies on an internet connection.

# Authentication
You need a valid refresh_token to authenticate. Save this in a JSON file (e.g., token.json).

**token.json:**
```
{
  "refresh_token": "YOUR_REFRESH_TOKEN_HERE"
}
```

# Usage
Use the `Client` class to retrieve your devices and control them.

```py
from cremalink import Client, device_map

# Initialize the client with your token file
client = Client(token_path="token.json")

# List all device DSNs (Device Serial Numbers)
dsns = client.get_devices()
print(f"Found devices: {dsns}")

# Get a specific device
device = client.get_device(dsn=dsns[0])

# Check health
print(f"Device Online: {device.health()}")

# Send a command (e.g., turn on command)
device.send_command("0d07840f02015512")

# Or assign a device_map (e.g., AY008ESP1 for PrimaDonna Soul)
device = client.get_device(dsn=dsns[0], device_map_path=device_map("AY008ESP1"))

# Send a command (e.g., make Espresso Soul)
# Commands depend on your device model's JSON map
device.do("espresso_soul")
```