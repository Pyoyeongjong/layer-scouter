# layer-scouter
This project explores a Layer 2 transaction data pipeline architecture.

## Architecture (Draft)
- Collect Ethereum Layer 2 transaction data from Alchemy in real time
- Stream incoming data to the Redpanda Kafka `transaction` topic
- Split Redpanda pub/sub paths:
  - Real-time dashboard path: forward to an MQTT queue
  - Analytics path: persist into Delta Lake
- Run high-performance Delta Lake queries with DataFusion when analysis is requested
- Generate transaction statistics from query results
- Backend: Axum (Rust + Tokio + DataFusion)
- Frontend: Next.js