# OpenWeatherSDK

A Python SDK for interacting with the OpenWeather API.

## Installation

```bash
pip install git+https://github.com/tendryAxel/openweathersdk.git
```

## Usage

```python
from openweathersdk import OpenWeatherSDK

# Initialize the SDK with your API key
sdk = OpenWeatherSDK(api_key="your_api_key_here")

# Get current weather for a city
weather = sdk.get_current_weather("London")
print(weather)
```

## Development

1. Clone the repository
2. Create a virtual environment
3. Install in development mode:
   ```bash
   pip install -e .
   ```

## License

MIT