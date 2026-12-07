# Contributing to BIOFIN-EU

Thank you for your interest in the BIOFIN-EU Dashboard. The dashboard was developed in the BIOFIN-EU project (Horizon Europe, Grant Agreement no. 101135476), which ended in December 2026. It continues to run on the infrastructure of Maastricht University, and we welcome contributions from anyone working on biodiversity, finance or nature-based solutions.

This guide applies to every repository in the BIOFIN-EU organisation. Some repositories add their own rules in a `CONTRIBUTING.md` of their own; where they do, follow both.

## Ways to contribute

- **Report a problem or suggest an improvement:** open an issue in the repository concerned. Describe what you did, what you expected and what happened instead. Screenshots or the response of the API help.
- **Fix or improve something:** see [Making a change](#making-a-change).
- **Connect your own model:** biodiversity and financial models, similar to the Vulnerability Index, can be connected to the dashboard. See [Connecting a model](#connecting-a-model).
- **Reuse a service:** each service can be deployed on its own and integrated into another platform. You do not need to contribute anything back to do this, but we are glad to hear about it.

Not sure which repository a question belongs to? Open an issue in [frontend-ui](https://github.com/BIOFIN-EU/frontend-ui) and we will move it.

## The repositories

| Repository | What it does |
|---|---|
| [frontend-ui](https://github.com/BIOFIN-EU/frontend-ui) | The web interface (Next.js) |
| [gateway-api](https://github.com/BIOFIN-EU/gateway-api) | The only public API: checks the login token and routes requests to the services |
| [auth-api](https://github.com/BIOFIN-EU/auth-api) | User accounts, login and platform roles |
| [physical-api](https://github.com/BIOFIN-EU/physical-api) | Projects, pathways (Temporal workflows), documents, access control, Biodiversity Net Gain and the linked data export |
| [Risk-Score-Framework](https://github.com/BIOFIN-EU/Risk-Score-Framework) | The Vulnerability Index: biodiversity assessment of a site |
| [deploy-biofin-services](https://github.com/BIOFIN-EU/deploy-biofin-services) | Docker Compose configuration to run all services together |
| [ontology](https://github.com/BIOFIN-EU/ontology) | The BIOFIN-EU Ontology, the data standard used by the export |

The README of each repository explains how to run it locally and how to run its tests.

## Making a change

1. For anything larger than a small fix, open an issue first and describe what you would like to change. This avoids work that cannot be merged, for example because it changes a financing pathway that others rely on.
2. Fork the repository and create a branch from an up-to-date `main`.
3. Keep each pull request to one change. Several small pull requests are reviewed faster than one large one.
4. Add or update tests for what you change, and make sure the existing tests pass (see the README of the repository).
5. Update the README or other documentation where your change affects how the service is installed, configured or used.
6. If your change needs a database migration, include it and say so in the pull request, together with how to deploy it.
7. Open the pull request against `main` and describe what it changes and why.

### Conventions

- Never commit secrets, passwords, tokens or `.env` files. Add new settings to the example environment file of the repository (e.g. `example.env` or `.env.example`).
- Services other than the gateway must not be reachable from the internet; new endpoints are exposed through gateway-api.
- Project data is private to the members of a project. New endpoints must check the user's access to the project, in the same way as existing ones.
- Write commit messages and pull request descriptions in English.

## Connecting a model

The Vulnerability Index is provided by a separate service (Risk-Score-Framework) behind the API gateway. Other models can be connected in the same way. A model needs to be provided as a service that:

- accepts the boundary of a site, i.e. a polygon in WKT format, together with the country in which it is located;
- returns its result under an identifier, by which the result can be retrieved at a later stage; and
- documents its endpoints (e.g. with OpenAPI) and the datasets and method behind its results.

At present the dashboard calls the Risk Score Framework directly, and there is no generic interface yet through which additional models are registered and displayed. If you would like to connect a model, please open an issue describing it, so that we can agree on the approach before you start.

## Security

Please do not report security problems in a public issue. Contact us at louis.powell@maastrichtuniversity.nl instead.

## Licence

All repositories are published under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). By submitting a pull request, you agree that your contribution is licensed under the same licence.

## Contact

Contributions are reviewed by the BIOFIN-EU team at Maastricht University. For questions that do not fit in an issue, contact louis.powell@maastrichtuniversity.nl.
