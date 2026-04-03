# Stockyard Terraform Provider

Provision and manage Stockyard tools with Terraform.

## Usage

```hcl
terraform {
  required_providers {
    stockyard = {
      source = "stockyard-dev/stockyard"
    }
  }
}

provider "stockyard" {
  host = "http://localhost:4200"
}

resource "stockyard_tool" "bounty" {
  slug = "bounty"
  port = 9320
}

resource "stockyard_feature_flag" "dark_mode" {
  tool    = "saltlick"
  key     = "dark-mode"
  enabled = true
}

resource "stockyard_monitor" "api" {
  tool     = "bellwether"
  name     = "Production API"
  url      = "https://api.example.com/health"
  interval = 60
}
```

## Resources

| Resource | Description |
|----------|-------------|
| `stockyard_tool` | Install and configure a tool |
| `stockyard_feature_flag` | Manage feature flags (Salt Lick) |
| `stockyard_monitor` | Create uptime monitors (Bellwether) |
| `stockyard_secret` | Manage secrets (Strongbox) |

## Status

Early development. Contributions welcome.

## License

Apache 2.0
