# Probe results

| Source | Result | Note |
|---|---|---|
| Amazon autocomplete | HTTP 200 | suggestions: ['maze book for kids'] (0.3s, 432 bytes) |
| Google suggest | HTTP 200 | suggestions: ['maze book for kids', 'maze book for 5 year old', 'maze book for 4 year old', 'maze book for adults', 'maze book for 6 year old', 'maze book for preschoolers', 'maze book for 8 year old', 'maze book for 3 year old'] (0.1s, 379 bytes) |
| Amazon search page | HTTP 200 | BLOCKED/captcha; asin tags found: 54 (0.9s, 1391975 bytes) |
| Amazon bestsellers page | HTTP 200 | BLOCKED/captcha; asin links found: 30 (0.8s, 692829 bytes) |
| Amazon product page | HTTP 200 | BLOCKED/captcha; has review text: True (2.0s, 2546665 bytes) |
| Google Trends (pytrends) | ERROR | The request failed: Google returned a response with code 429 |
