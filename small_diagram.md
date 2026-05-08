# Small Project Diagram

```mermaid
flowchart LR
    A["Frontend<br/>React + Vite"] --> B["Backend<br/>FastAPI"]
    B --> C["Data Pipeline"]
    C --> D["Gold Price Data"]
    B --> E["LSTM / Fallback Prediction"]
    B --> F["Sentiment / Fallback Logic"]
    E --> G["Trading Signal"]
    F --> G
    B --> H["MongoDB (Optional)"]
```
