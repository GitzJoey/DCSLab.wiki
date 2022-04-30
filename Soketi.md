Soketi is your simple, fast, and resilient open-source WebSockets server. Soketi can be used as pusher.com alternatives.

# Docker/PodMan Installation
  * Repo
    ```
    quay.io/soketi/soketi
    ```
  * Settings
    ```
    Port Mapping
    6001:6001
    9601:9601

    Environment variables
    DEFAULT_APP_ID=dcslab
    DEFAULT_APP_KEY=dcslab-key
    DEFAULT_APP_SECRET=dcslab-secret

    Enable Metrics
    METRICS_ENABLED=true
    
    ```