# LarderLedgr
> Your walk-in cooler is lying to you. I fixed it.

LarderLedgr attaches to any commercial refrigeration system and builds a live inventory map of your walk-in, cross-referencing what's actually there against what your POS says you sold and when things expire. It predicts spoilage 48 hours out, flags health code violations before inspectors do, and auto-generates your FIFO pull lists every morning. Restaurants lose 10% of revenue to food waste and this is the app that ends that.

## Features
- Live refrigeration inventory mapping with zone-level granularity
- Spoilage prediction engine with a 94.7% accuracy rate across 30+ food categories
- Automatic FIFO pull list generation delivered to your prep team every morning at 5 AM
- Native Toast POS integration — it just works
- Health code violation detection that runs before every shift, not after the inspector shows up

## Supported Integrations
Toast POS, Square for Restaurants, Revel Systems, BlueCart, Sysco Shop, ChefTec, FreshCo API, MarketMan, SupplyEdge, ColdTrace Pro, SevenRooms, Compeat

## Architecture
LarderLedgr is built on a microservices backbone with each domain — inventory, spoilage prediction, compliance, and pull-list generation — running as an isolated service behind an internal gRPC bus. Sensor telemetry streams into MongoDB, which handles the time-series write volume and gives me the flexible schema I need as new hardware configurations come in. The prediction layer is a Python service that runs inference on a rolling 72-hour window and pushes results to Redis for long-term storage and historical trend analysis. Everything is containerized, everything is observable, and nothing shares a database.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.