\# FlashCart



A multi-tenant flash-sale backend built to practise production failure modes:

concurrency, caching, idempotency, resilience and observability.



\## Run locally



&#x20;   docker compose up -d

&#x20;   dotnet exec src/FlashCart.Api/bin/Debug/net11.0/FlashCart.Api.dll --urls "http://localhost:5055"



> The SA password in `docker-compose.yml` is a \*\*local dev-only\*\* credential.

> Real deployments use Azure Key Vault (see ADR, week 7).



