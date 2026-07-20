<p align="center">
  <img src="images/project/logo.svg" height="170" align="middle" alt="TIP OpenWiFi Logo" />
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <img src="images/project/mango-logo.png" height="90" align="middle" alt="Mango Cloud Logo" />
</p>

# OpenWiFi Firmware Management Service (OWFMS)

## Overview
The OpenWiFi Firmware Management Service (OWFMS / `ucentralfms`) is a core microservice within the Telecom Infra Project (TIP) OpenWiFi CloudSDK (OWSDK) ecosystem.

OWFMS facilitates the task of tracking, validating, and upgrading proper firmware releases for all uCentral-compatible APs and switches deployed in your OpenWiFi solution. You may either [build it from source](#building) or deploy the [Docker version](#docker).

## Role in Mango Cloud
This service is part of [Mango Cloud](https://www.mangowifi.cloud/), Router Architects’ open-source platform for managed Wi-Fi and connectivity operations.

Within Mango Cloud, **OWFMS** serves as the **Central Firmware Repository & Upgrade Engine**.

Key integrations include:
* **Firmware Tracker**: Syncs automatically with TIP S3 bucket endpoints to populate available stable, release candidate (RC), and development firmware releases for all registered hardware boards.
* **REST Upgrade Orchestrator**: Exposes endpoints to check firmware ages and trigger upgrade commands, which are executed via the Controller Service (`owgw`).
* **Intra-Microservice Auth**: Uses access tokens issued by the Security Service (`owsec`) to secure firmware validation APIs.

### Resources
* [Mango Cloud Website](https://www.mangowifi.cloud/)
* [Mango Cloud Deployment Guide](https://github.com/routerarchitects/mango-cloud-deployment)
* [Router Architects GitHub Organization](https://github.com/routerarchitects)

### Firmware Guides
* [Firmware Management & Upgrades](https://www.mangowifi.cloud/docs/operations/device-operations-owgw/firmware-management)

## OpenAPI
The OpenAPI definition is available directly in the [GitHub repository](openapi/owfms.yaml).
You can load the [raw OpenAPI definition file](https://raw.githubusercontent.com/routerarchitects/ra-wlan-cloud-ucentralfms/main/openapi/owfms.yaml) into [Swagger UI](https://petstore.swagger.io/) to view interactive API docs.

## Building
To build the microservice from source, please follow the instructions in [BUILDING.md](./BUILDING.md).

## Docker
To run this service as part of the CloudSDK containerized deployment, refer to the [mango-cloud-deployment](https://github.com/routerarchitects/mango-cloud-deployment) repository instructions.

## Firewall Considerations
The microservice exposes three main network interfaces. Ensure your firewall or container ingress rules are configured accordingly:

| Port | Description | Configurable |
| :--- | :--- | :---: |
| `16004` | Default port for public REST API Access to the OWFMS | yes |
| `17004` | Default port for internal REST API Access (intra-service communications) | yes |
| `16104` | Default port for Application Load Balancer (ALB) Health Checks | yes |

### OWFMS Service Configuration
All configuration parameters are stored in the `owfms.properties` file. For a complete guide to all available properties, check [CONFIGURATION.md](./CONFIGURATION.md).

## Kafka topics
The service uses Kafka to stream firmware upgrade events and device statuses. To read more about the Kafka integration, review [KAFKA.md](https://github.com/routerarchitects/ra-wlan-cloud-ucentralgw/blob/main/KAFKA.md).

## Contributions
We welcome and appreciate community contributions. Please review [CONTRIBUTING.md](./CONTRIBUTING.md) to get started.

## Pull Requests
When submitting pull requests:
1. Create a branch named after the JIRA issue you are resolving or the feature you are implementing.
2. Submit your pull request targeting the `main` branch.

## Additional OWSDK Microservices
Here is the index of additional OpenWiFi microservices:

| Name | Description | Link | OpenAPI |
| :--- | :--- | :---: | :---: |
| **OWSEC** | Security Service | [here](https://github.com/routerarchitects/ra-wlan-cloud-ucentralsec) | [here](https://github.com/routerarchitects/ra-wlan-cloud-ucentralsec/blob/main/openapi/owsec.yaml) |
| **OWGW** | Controller Service | [here](https://github.com/routerarchitects/ra-wlan-cloud-ucentralgw) | [here](https://github.com/routerarchitects/ra-wlan-cloud-ucentralgw/blob/main/openapi/owgw.yaml) |
| **OWFMS** | Firmware Management Service | [here](https://github.com/routerarchitects/ra-wlan-cloud-ucentralfms) | [here](https://github.com/routerarchitects/ra-wlan-cloud-ucentralfms/blob/main/openapi/owfms.yaml) |
| **OWPROV** | Provisioning Service | [here](https://github.com/routerarchitects/ra-wlan-cloud-owprov) | [here](https://github.com/routerarchitects/ra-wlan-cloud-owprov/blob/main/openapi/owprov.yaml) |
| **OWANALYTICS** | Analytics Service | [here](https://github.com/routerarchitects/ra-wlan-cloud-analytics) | [here](https://github.com/routerarchitects/ra-wlan-cloud-analytics/blob/main/openapi/owanalytics.yaml) |
| **OWSUB** | Subscriber Portal Service | [here](https://github.com/routerarchitects/ra-wlan-cloud-userportal) | [here](https://github.com/routerarchitects/ra-wlan-cloud-userportal/blob/main/openapi/userportal.yaml) |
| **NW-Topology** | Network Topology Service | [here](https://github.com/routerarchitects/ra-openlan-nw-topology) | [here](https://github.com/routerarchitects/ra-openlan-nw-topology/blob/main/openapi/nwtopology.yaml) |
