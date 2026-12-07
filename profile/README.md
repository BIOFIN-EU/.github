# BIOFIN-EU

**Open tools for financing nature-based solutions with biodiversity data.**

BIOFIN-EU (Horizon Europe, Grant Agreement no. 101135476) developed the BIOFIN-EU Dashboard, which helps NbS providers, funders, intermediaries and experts prepare, assess and share the information needed to finance nature-based solutions. The project ended in December 2026; the dashboard continues to run on the infrastructure of Maastricht University, and all of its code is open source.

- **Dashboard:** https://dev.biofindashboard.eu
- **API documentation:** https://api.dev.biofindashboard.eu/docs
- **Project website:** https://biofin-project.eu

## What the dashboard does

- **Financing pathways:** step-by-step workflows for private lending, public/private financing and Biodiversity Net Gain, in which each step is completed or approved by a defined role.
- **Vulnerability Index:** a biodiversity assessment of each project site, calculated from open datasets on climate, species, land cover, protected areas, critical habitat and human pressure, with recommended management actions and an explanation of each result.
- **Collaboration and evidence:** private projects shared by invitation, with access levels, roles and a record of who viewed or downloaded each document.
- **Open data standard:** each project can be exported as linked data (JSON-LD) based on the [BIOFIN-EU Ontology](https://github.com/BIOFIN-EU/ontology).

## Use the parts you need

The dashboard is built as a set of services, each with its own repository and container image. You can run the whole platform with [deploy-biofin-services](https://github.com/BIOFIN-EU/deploy-biofin-services), or take only the services relevant to you, for example the Vulnerability Index, the pathway and workflow service or the linked data export, and integrate them into your own platform.

| Service | Repository |
|---|---|
| Web interface | [frontend-ui](https://github.com/BIOFIN-EU/frontend-ui) |
| API gateway | [gateway-api](https://github.com/BIOFIN-EU/gateway-api) |
| Accounts and login | [auth-api](https://github.com/BIOFIN-EU/auth-api) |
| Projects, pathways, documents, BNG, export | [physical-api](https://github.com/BIOFIN-EU/physical-api) |
| Vulnerability Index | [Risk-Score-Framework](https://github.com/BIOFIN-EU/Risk-Score-Framework) |
| Deployment | [deploy-biofin-services](https://github.com/BIOFIN-EU/deploy-biofin-services) |
| Ontology | [ontology](https://github.com/BIOFIN-EU/ontology) |

## Contribute

We welcome contributions, in particular new biodiversity and financial models that can be connected to the dashboard in the same way as the Vulnerability Index, so that more indicators and analyses become available to its users. See the [contributing guide](https://github.com/BIOFIN-EU/.github/blob/main/CONTRIBUTING.md) to get started.

*Funded by the European Union. Views and opinions expressed are however those of the author(s) only and do not necessarily reflect those of the European Union or the European Research Executive Agency (REA). Neither the European Union nor the granting authority can be held responsible for them.*
