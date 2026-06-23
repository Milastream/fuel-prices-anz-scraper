[Fuel Prices Anz Scraper](https://apify.com/abotapi/fuel-prices-anz-scraper?fpr=data)

# Fuel Prices ANZ Scraper

![Fuel Prices ANZ Scraper](https://images.apifyusercontent.com/RdVXvpPi896IEHfYL6xVcB4Hhrzlish2Kwk44U0DrBU/w:1800/cb:1/aHR0cHM6Ly9pLnBvc3RpbWcuY2MvNTAxUEY1Z00vYmFubmVyLnBuZw.webp)

Scrapes petrol and fuel prices data across Australia and New Zealand. Search by address or coordinates to find nearby stations with current fuel prices.

## Features

- **Address-Based Search**: Search by suburb, postcode, or full address (e.g., "Sydney CBD", "3168", "Clayton VIC")
- **Coordinate Search**: Search by latitude/longitude for precise location targeting
- **Offline Geocoding**: Uses local AU/NZ postcode datasets - no external API dependencies
- **Price Analytics**: Automatic price summaries with min/max/avg per fuel type
- **Cheapest Fuel Finder**: Highlight the cheapest station for a specific fuel type
- **Proxy Support**: Built-in Apify proxy configuration for reliable scraping

## Use Cases

- **Fuel Price Monitoring**: Track fuel prices across suburbs and regions
- **Cost Optimization**: Find the cheapest fuel stations in your area
- **Market Analysis**: Analyze fuel price trends and variations
- **Fleet Management**: Monitor fuel costs for business vehicle operations
- **AI/ML Training Data**: Build datasets for price prediction models

## Input Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `address` | string | - | Search address (e.g., "Sydney CBD", "Clayton VIC", "2000") |
| `lat` | number | - | Latitude coordinate (use with `lng` if no address) |
| `lng` | number | - | Longitude coordinate (use with `lat` if no address) |
| `radiusKm` | number | `5` | Search radius in kilometers (1-50) |
| `fuelType` | string | - | Optional fuel type filter (U91, E10, Diesel, U95, U98, LPG) |
| `proxy` | object | - | Optional proxy configuration |

**Note**: Either `address` OR both `lat` and `lng` must be provided.

## Usage Examples

### Search by Suburb

```
{
  "address": "Sydney CBD",
  "radiusKm": 5,
  "fuelType": "U91"
}
```

### Search by Postcode

```
{
  "address": "3168",
  "radiusKm": 10
}
```

### Search by Coordinates

```
{
  "lat": -33.8688,
  "lng": 151.2093,
  "radiusKm": 5,
  "fuelType": "E10"
}
```

### With Proxy Configuration

```
{
  "address": "Auckland",
  "radiusKm": 5,
  "proxy": {
    "useApifyProxy": true,
    "apifyProxyGroups": ["RESIDENTIAL"],
    "apifyProxyCountry": "AU"
  }
}
```

## Output Format

### Station Data (Dataset)

Each station is stored as a separate record:

```
{
  "stationId": "556fcfdccf79db30f9694c0b",
  "name": "Z Mount Albert",
  "brand": "Z",
  "location": {
    "lat": -36.8805,
    "lng": 174.7249,
    "address": "774 New North Rd",
    "suburb": "Mount Albert",
    "state": "",
    "postcode": "1025"
  },
  "phone": "+6498463964",
  "prices": {
    "U91": {
      "price": 287.9,
      "updatedAt": 1739137133695,
      "reportedBy": "Leacim",
      "relevant": false
    },
    "U95": {
      "price": 306.9,
      "updatedAt": 1739137133694,
      "reportedBy": "Leacim",
      "relevant": false
    },
    "DIESEL": {
      "price": 219.9,
      "updatedAt": 1739137133694,
      "reportedBy": "Leacim",
      "relevant": false
    }
  },
  "tradingHours": null,
  "isAdBlueAvailable": false,
  "verified": false,
  "searchContext": {
    "searchLocation": {
      "lat": -36.8609,
      "lng": 174.7695,
      "address": "Auckland, Auckland 1148, NZ"
    },
    "boundingBox": {...},
    "radiusKm": 5
  }
}
```

### Summary Output (Key-Value Store)

The `OUTPUT` key contains aggregated results:

```
{
  "searchLocation": {
    "lat": -36.8609,
    "lng": 174.7695,
    "address": "Auckland, Auckland 1148, NZ"
  },
  "radiusKm": 5,
  "totalStations": 39,
  "priceSummary": {
    "totalStations": 39,
    "fuelTypes": {
      "U91": {
        "min": 235.9,
        "max": 290.9,
        "avg": 263.5,
        "count": 34
      },
      "U95": {
        "min": 235,
        "max": 306.9,
        "avg": 282.2,
        "count": 28
      },
      "DIESEL": {
        "min": 151.7,
        "max": 245,
        "avg": 195.2,
        "count": 38
      }
    },
    "generatedAt": "2025-12-01T07:59:11.317619"
  },
  "stations": [...]
}
```

## Supported Fuel Types

| Code | Description |
| --- | --- |
| U91 | Unleaded 91 |
| E10 | Ethanol 10 |
| U95 | Unleaded 95 |
| U98 | Unleaded 98 |
| Diesel | Diesel |
| LPG | Liquefied Petroleum Gas |
| PremDSL | Premium Diesel |
| TruckDSL | Truck Diesel |
| AdBlue | AdBlue |
| E85 | Ethanol 85 |

## Supported Regions

### Australia

All states and territories: NSW, VIC, QLD, SA, WA, TAS, NT, ACT

### New Zealand

All regions including Auckland, Wellington, Canterbury, Otago, and more

## Output Storage

### Dataset

- Each station is stored as a separate record
- Exportable to JSON, CSV, Excel, XML

### Key-Value Store

- `OUTPUT`: Complete results with price summary and all stations

## Standby Mode (HTTP API)

This Actor supports **Standby mode** for real-time HTTP API access with low latency. When enabled, the Actor runs as a persistent HTTP server.

### Base URL

```
https://<your-username>--fuel-prices-anz-scraper.apify.actor
```

### Endpoints

| Endpoint | Method | Description |
| --- | --- | --- |
| `/` | GET | API information and available endpoints |
| `/health` | GET | Health check endpoint |
| `/search` | GET/POST | Search for fuel stations |

### Search Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `suburb` | string | Suburb or city name (e.g., "Sydney", "Melbourne", "Auckland") |
| `lat` | number | Latitude (use with `lng`) |
| `lng` | number | Longitude (use with `lat`) |
| `radiusKm` | number | Search radius in km (default: 5) |
| `fuelType` | string | Filter by fuel type (U91, E10, U95, U98, Diesel, LPG) |

### Example Requests

**Search by suburb (GET):**

```
$curl "https://<username>--fuel-prices-anz-scraper.apify.actor/search?suburb=Sydney&radiusKm=5&token=YOUR_TOKEN"
```

**Search by coordinates (GET):**

```
$curl "https://<username>--fuel-prices-anz-scraper.apify.actor/search?lat=-33.8688&lng=151.2093&radiusKm=5&token=YOUR_TOKEN"
```

**Search with fuel type filter (POST):**

```
curl -X POST "https://<username>--fuel-prices-anz-scraper.apify.actor/search?token=YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"suburb": "Melbourne", "radiusKm": 10, "fuelType": "U91"}'
```

### Response Format

```
{
  "searchLocation": {
    "lat": -33.8688,
    "lng": 151.2093,
    "address": "Sydney, NSW 2000, AU"
  },
  "radiusKm": 5,
  "totalStations": 42,
  "priceSummary": {
    "U91": {"min": 175.9, "max": 189.9, "avg": 182.4, "count": 38},
    "E10": {"min": 172.9, "max": 186.9, "avg": 179.8, "count": 35}
  },
  "cheapest": {
    "stationId": "...",
    "name": "Metro Petroleum",
    "price": 172.9,
    "fuelType": "E10"
  },
  "stations": [...]
}
```

### Enabling Standby Mode

1. Go to the Actor's **Settings** in Apify Console
2. Navigate to the **Standby** tab
3. Enable Standby mode and configure memory/timeout settings
4. Save changes - the Actor will start as an HTTP server