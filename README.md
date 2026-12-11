# Groovehaus

Groovehaus is a React storefront for browsing vinyl records and seeing why a record was recommended. It was built for CSX4207 Decision Support and Recommender Systems at Assumption University.

**Completed course project.** The previous Netlify demo and classroom database were retired. This repository preserves the storefront source; the [companion backend](https://github.com/PracticalSwan/vinyl_record_store_backend) owns the catalog, accounts, and recommendations.

## Try it locally

Install Node.js and npm. Start the companion backend first; its default seed catalog does not need a database. Then, from this repository:

```sh
npm ci
npm run dev
```

Open http://localhost:5173. The frontend expects the API at http://localhost:3000. If the API is elsewhere, see [the environment template](.env.example) for `VITE_API_BASE_URL`.

You can browse the catalog, search and filter records, and see recommendation explanations. Account features require a configured local backend; the checkout is a preview, not a real purchase.

## Learn more

- [Documentation](docs/README.md): pages, data ownership, and test coverage.
- [API contract](docs/API_CONTRACT_PLAN.md): requests and responses used by the storefront.
- [Recommendation behavior](docs/RECOMMENDER_SYSTEM_PLAN.md): modes, explanations, and fallback behavior.
- [License](LICENSE)
