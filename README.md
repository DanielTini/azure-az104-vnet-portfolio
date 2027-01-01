# Azure Virtual Networking — ARM Template Deployment

ARM (Azure Resource Manager) templates for the VNet/subnet portion of [AZ-104 Lab 04 — Implement Virtual Networking](https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/Instructions/Labs/LAB_04-Implement_Virtual_Networking.html): a resource group with two VNets sized for an existing "core services" footprint and a growing "manufacturing" IoT/sensor footprint.

The templates were exported from a working deployment in my own Azure subscription (region: `australiasoutheast`) and cleaned up for reuse.

## Architecture

This follows the official lab architecture — one resource group (`az104-rg4`) containing both VNets, an NSG on `SharedServicesSubnet` communicating with an ASG on `SensorSubnet1` (Task 3), and public/private DNS zones linked to each VNet (Task 4):

```mermaid
graph TB
    subgraph RG["az104-rg4"]
        subgraph CoreServicesVnet["CoreServicesVnet — 10.20.0.0/16"]
            SS["SharedServicesSubnet<br/>10.20.10.0/24<br/>🛡️ NSG: myNSGSecure"]
            DB["DatabaseSubnet<br/>10.20.20.0/24"]
        end

        subgraph ManufacturingVnet["ManufacturingVnet — 10.30.0.0/16"]
            S1["SensorSubnet1<br/>10.30.20.0/24<br/>🖥️ ASG: asg-web"]
            S2["SensorSubnet2<br/>10.30.21.0/24"]
        end

        S1 -- "AllowASG inbound 80,443<br/>(Task 3)" --> SS
    end

    DNS1["Public DNS zone<br/>contoso.com"] -.-> CoreServicesVnet
    DNS2["Private DNS zone<br/>private.contoso.com"] -.-> ManufacturingVnet
```

| VNet | Address space | Subnets |
|---|---|---|
| **CoreServicesVnet** | `10.20.0.0/16` | `SharedServicesSubnet` (10.20.10.0/24), `DatabaseSubnet` (10.20.20.0/24) |
| **ManufacturingVnet** | `10.30.0.0/16` | `SensorSubnet1` (10.30.20.0/24), `SensorSubnet2` (10.30.21.0/24) |

Both VNets are deployed with private endpoint network policies disabled on their subnets and no default outbound internet access — a baseline that assumes egress will be handled explicitly (e.g. via NAT gateway or firewall) rather than left on by default.

> **Scope note:** the two ARM templates in this repo cover Tasks 1–2 of the lab (VNet and subnet creation, one via portal export, one via template deploy). The NSG/ASG pairing and DNS zones from Tasks 3–4 were completed in the portal per the lab steps and aren't captured as IaC here yet — see "What I'd add next" below.

## Repository structure

```
azure-az104-vnet-portfolio/
├── CoreServicesVnet/
│   ├── CoreServicesVnet_template.json
│   └── CoreServicesVnet_parameters.json
├── ManufacturingVnet/
│   ├── ManufacturingVnet_template.json
│   └── ManufacturingVnet_parameters.json
├── LICENSE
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

This repo captures Tasks 1–2 of the lab as IaC. The obvious next steps, in order of priority:

- **Codify Task 3** — the `myNSGSecure` NSG, the `asg-web` ASG, and the `AllowASG`/`DenyInternetOutbound` rules were built in the portal per the lab steps but aren't in this repo as a template yet. Adding them as ARM/Bicep resources with an `Microsoft.Network/networkSecurityGroups` + `applicationSecurityGroups` pair would close that gap.
- **Codify Task 4** — same story for the `contoso.com` public DNS zone and `private.contoso.com` private zone (with its `manufacturing-link` VNet link); currently portal-only.
- **VNet peering** between `CoreServicesVnet` and `ManufacturingVnet` so shared services are reachable from the manufacturing segment without public exposure — not part of the original lab, but a natural extension.
- **Parameterise the address space and location** instead of hard-coding them in the template, so the same template can be reused across environments (dev/test/prod) by swapping the parameters file.
- **Bicep conversion** — these were exported as ARM JSON; converting to Bicep would be a natural follow-up to demonstrate IaC tooling breadth.

## Background

I work in technical support and am building toward a CloudOps-focused role; this repo is part of building hands-on Azure networking experience alongside AZ-104 study. See my other repos for related work.

## License

[MIT](LICENSE)
