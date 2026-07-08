[Bark Service Scraper](https://apify.com/muscular_quadruplet/bark-service-scraper?fpr=data)

# Bark Service Providers Scraper

Find local service professionals from Bark.com.

## Features

- Search by service type
- Filter by city and country
- Get reviews and ratings
- Works in US, UK, Australia, Canada

## Input

```
{
  "serviceType": "photographers",
  "location": "new-york",
  "country": "us",
  "maxProviders": 50
}
```

## Output

```
{
  "name": "Sarah Photography",
  "rating": 4.9,
  "reviewCount": 156,
  "services": ["Wedding Photography", "Portrait"],
  "location": "New York, NY",
  "responseTime": "Within 1 hour",
  "url": "https://bark.com/..."
}
```

## Service Types

- plumbers, electricians
- photographers, videographers
- wedding-planners, cleaners
- tutors, personal-trainers

## Countries

- us (USA)
- gb (UK)
- au (Australia)
- ca (Canada)

## Usage with AI (MCP)

Connect to [mcp.apify.com](https://mcp.apify.com) and ask:

- "Find wedding photographers in London"
- "Get plumber reviews in Sydney"
- "List personal trainers in Toronto"