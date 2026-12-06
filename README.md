# ecommerce-platform

Express/MongoDB storefront with product catalog and server-priced demo checkout; no payment processing.

## Run locally

```sh
npm install
cp .env.example .env
npm start
```

## Architecture

```mermaid
flowchart LR
Browser --> Express --> MongoDB
```

Demo project; review security, configuration and tests before production use. No client data.
