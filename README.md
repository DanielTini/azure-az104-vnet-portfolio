# Azure Virtual Networking — ARM Template Deployment

ARM (Azure Resource Manager) templates for deploying a two-VNet hub-style network topology on Azure, built while completing the Microsoft Learn module [Configure network security groups](https://learn.microsoft.com/en-us/training/modules/configure-network-security-groups/) and the [AZ-104 Implement Virtual Networking lab](https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/Instructions/Labs/LAB_04-Implement_Virtual_Networking.html).

The templates were exported from a working deployment in my own Azure subscription (region: `australiasoutheast`) and cleaned up for reuse.

## Architecture

```mermaid
graph TB
    subgraph CoreServicesVnet["CoreServicesVnet — 10.20.0.0/16"]
        SS["SharedServicesSubnet<br/>10.20.10.0/24"]
        DB["DatabaseSubnet<br/>10.20.20.0/24"]
    end

    subgraph ManufacturingVnet["ManufacturingVnet — 10.30.0.0/16"]
        S1["SensorSubnet1<br/>10.30.20.0/24"]
        S2["SensorSubnet2<br/>10.30.21.0/24"]
    end

    CoreServicesVnet -. "no peering configured yet" .- ManufacturingVnet
```

| VNet | Address space | Subnets |
|---|---|---|
| **CoreServicesVnet** | `10.20.0.0/16` | `SharedServicesSubnet` (10.20.10.0/24), `DatabaseSubnet` (10.20.20.0/24) |
| **ManufacturingVnet** | `10.30.0.0/16` | `SensorSubnet1` (10.30.20.0/24), `SensorSubnet2` (10.30.21.0/24) |

Both VNets are deployed with private endpoint network policies disabled on their subnets and no default outbound internet access — a baseline that assumes egress will be handled explicitly (e.g. via NAT gateway or firewall) rather than left on by default.

## Repository structure

```
azure-vnet-portfolio/
├── CoreServicesVnet/
│   ├── CoreServicesVnet_template.json
│   └── CoreServicesVnet_parameters.json
├── ManufacturingVnet/
│   ├── ManufacturingVnet_template.json
│   └── ManufacturingVnet_parameters.json
└── README.md
```

## Deploy

Requires the [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) and an active subscription (`az login`).

```bash
# Create a resource group (skip if deploying into an existing one)
az group create --name rg-networking-demo --location australiasoutheast

# Deploy CoreServicesVnet
az deployment group create \
  --resource-group rg-networking-demo \
  --template-file CoreServicesVnet/CoreServicesVnet_template.json \
  --parameters CoreServicesVnet/CoreServicesVnet_parameters.json \
  --parameters virtualNetworks_CoreServicesVnet_name=CoreServicesVnet

# Deploy ManufacturingVnet
az deployment group create \
  --resource-group rg-networking-demo \
  --template-file ManufacturingVnet/ManufacturingVnet_template.json \
  --parameters ManufacturingVnet/ManufacturingVnet_parameters.json \
  --parameters virtualNetworks_ManufacturingVnet_name=ManufacturingVnet
```

The parameter files ship with the VNet name set to `null`, so either pass `virtualNetworks_<name>_name` on the command line as above, or fill in the `value` field in the parameters file directly.

## What I'd add next

This repo is a snapshot of a Microsoft Learn lab, not a finished landing zone. The obvious next steps, in order of priority:

- **Network Security Groups** on each subnet — the source lab is titled around NSGs, but the exported templates only cover VNet/subnet creation, so NSGs aren't in here yet. Next iteration would add an NSG per subnet with least-privilege inbound rules and associate them via `subnets[].properties.networkSecurityGroup`.
- **VNet peering** between `CoreServicesVnet` and `ManufacturingVnet` so shared services (DNS, monitoring agents) are reachable from the manufacturing segment without public exposure.
- **Parameterise the address space and location** instead of hard-coding them in the template, so the same template can be reused across environments (dev/test/prod) by swapping the parameters file.
- **Bicep conversion** — these were exported as ARM JSON; converting to Bicep would be a natural follow-up to demonstrate IaC tooling breadth.

## Background

I'm a Level 1 Technical Support Engineer working toward a CloudOps-focused role, and this repo is part of building hands-on Azure networking experience alongside AZ-104 study. See my other repos for related work.

## License

[MIT](LICENSE)
