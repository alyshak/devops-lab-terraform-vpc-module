# Submission

Fork URL: <!-- paste the URL of your fork here -->

## Files to commit

- [ ] `terraform/` with your root module and `modules/network/`

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Paste the plan for adding the `qa` environment. How many resources, which addresses? Then paste the plan for removing it again. Why is `for_each` over a map safer than `count` for this?

**Your answer:**

data.external.me: Reading...
data.external.me: Read complete after 1s [id=-]
module.network["staging"].data.aws_availability_zones.available: Reading...
module.network["dev"].data.aws_availability_zones.available: Reading...
module.network["qa"].data.aws_availability_zones.available: Reading...
module.network["dev"].aws_vpc.this: Refreshing state... [id=vpc-09c27b3936de6ae0f]
module.network["staging"].aws_vpc.this: Refreshing state... [id=vpc-0280fc6eb6a848b04]
module.network["dev"].data.aws_availability_zones.available: Read complete after 1s [id=us-east-1]
module.network["qa"].data.aws_availability_zones.available: Read complete after 1s [id=us-east-1]
module.network["staging"].data.aws_availability_zones.available: Read complete after 1s [id=us-east-1]
module.network["dev"].aws_internet_gateway.this: Refreshing state... [id=igw-035bf3dc59c9c6958]
module.network["staging"].aws_internet_gateway.this: Refreshing state... [id=igw-07113266677146647]
module.network["staging"].aws_subnet.public["us-east-1a"]: Refreshing state... [id=subnet-0496d2741bfc61dbd]
module.network["dev"].aws_subnet.public["us-east-1a"]: Refreshing state... [id=subnet-005ccf8411c8130b3]
module.network["dev"].aws_subnet.public["us-east-1b"]: Refreshing state... [id=subnet-0dfd4ce762c7f0586]
module.network["staging"].aws_subnet.private["us-east-1b"]: Refreshing state... [id=subnet-0a593d15c1d53442a]
module.network["staging"].aws_subnet.public["us-east-1b"]: Refreshing state... [id=subnet-0f39dbac7bd35ce2e]
module.network["staging"].aws_subnet.private["us-east-1a"]: Refreshing state... [id=subnet-01bd00b7e045139a5]
module.network["dev"].aws_subnet.private["us-east-1b"]: Refreshing state... [id=subnet-0a17b3a2df923b946]
module.network["dev"].aws_subnet.private["us-east-1a"]: Refreshing state... [id=subnet-09df89a06e73e7c86]
module.network["dev"].aws_route_table.public: Refreshing state... [id=rtb-06a62c02080bfc223]
module.network["staging"].aws_route_table.public: Refreshing state... [id=rtb-0a09e5d8708dc1390]
module.network["dev"].aws_route_table_association.public["us-east-1b"]: Refreshing state... [id=rtbassoc-0532e4487fd2e220b]
module.network["staging"].aws_route_table_association.public["us-east-1b"]: Refreshing state... [id=rtbassoc-08b6b605a15c50337]
module.network["staging"].aws_route_table_association.public["us-east-1a"]: Refreshing state... [id=rtbassoc-031208f3a8ad3913b]
module.network["dev"].aws_route_table_association.public["us-east-1a"]: Refreshing state... [id=rtbassoc-08d5f3142025abf31]

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  + create

Terraform will perform the following actions:

  # module.network["qa"].aws_internet_gateway.this will be created
  + resource "aws_internet_gateway" "this" {
      + arn      = (known after apply)
      + id       = (known after apply)
      + owner_id = (known after apply)
      + region   = "us-east-1"
      + tags     = {
          + "Environment" = "qa"
          + "Name"        = "qa-igw"
        }
      + tags_all = {
          + "Environment" = "qa"
          + "Name"        = "qa-igw"
          + "lab"         = "terraform-vpc-module"
          + "student"     = "alisha"
        }
      + vpc_id   = (known after apply)
    }

  # module.network["qa"].aws_route_table.public will be created
  + resource "aws_route_table" "public" {
      + arn              = (known after apply)
      + id               = (known after apply)
      + owner_id         = (known after apply)
      + propagating_vgws = (known after apply)
      + region           = "us-east-1"
      + route            = [
          + {
              + cidr_block                 = "0.0.0.0/0"
              + gateway_id                 = (known after apply)
                # (12 unchanged attributes hidden)
            },
        ]
      + tags             = {
          + "Environment" = "qa"
          + "Name"        = "qa-public"
        }
      + tags_all         = {
          + "Environment" = "qa"
          + "Name"        = "qa-public"
          + "lab"         = "terraform-vpc-module"
          + "student"     = "alisha"
        }
      + vpc_id           = (known after apply)
    }

  # module.network["qa"].aws_route_table_association.public["us-east-1a"] will be created
  + resource "aws_route_table_association" "public" {
      + id             = (known after apply)
      + region         = "us-east-1"
      + route_table_id = (known after apply)
      + subnet_id      = (known after apply)
    }

  # module.network["qa"].aws_route_table_association.public["us-east-1b"] will be created
  + resource "aws_route_table_association" "public" {
      + id             = (known after apply)
      + region         = "us-east-1"
      + route_table_id = (known after apply)
      + subnet_id      = (known after apply)
    }

  # module.network["qa"].aws_subnet.private["us-east-1a"] will be created
  + resource "aws_subnet" "private" {
      + arn                                            = (known after apply)
      + assign_ipv6_address_on_creation                = false
      + availability_zone                              = "us-east-1a"
      + availability_zone_id                           = (known after apply)
      + cidr_block                                     = "10.30.10.0/24"
      + enable_dns64                                   = false
      + enable_resource_name_dns_a_record_on_launch    = false
      + enable_resource_name_dns_aaaa_record_on_launch = false
      + id                                             = (known after apply)
      + ipv6_cidr_block                                = (known after apply)
      + ipv6_cidr_block_association_id                 = (known after apply)
      + ipv6_native                                    = false
      + map_public_ip_on_launch                        = false
      + network_firewall_connectivity_type             = (known after apply)
      + owner_id                                       = (known after apply)
      + private_dns_hostname_type_on_launch            = (known after apply)
      + region                                         = "us-east-1"
      + tags                                           = {
          + "Environment" = "qa"
          + "Name"        = "qa-private-us-east-1a"
        }
      + tags_all                                       = {
          + "Environment" = "qa"
          + "Name"        = "qa-private-us-east-1a"
          + "lab"         = "terraform-vpc-module"
          + "student"     = "alisha"
        }
      + vpc_id                                         = (known after apply)
    }

  # module.network["qa"].aws_subnet.private["us-east-1b"] will be created
  + resource "aws_subnet" "private" {
      + arn                                            = (known after apply)
      + assign_ipv6_address_on_creation                = false
      + availability_zone                              = "us-east-1b"
      + availability_zone_id                           = (known after apply)
      + cidr_block                                     = "10.30.11.0/24"
      + enable_dns64                                   = false
      + enable_resource_name_dns_a_record_on_launch    = false
      + enable_resource_name_dns_aaaa_record_on_launch = false
      + id                                             = (known after apply)
      + ipv6_cidr_block                                = (known after apply)
      + ipv6_cidr_block_association_id                 = (known after apply)
      + ipv6_native                                    = false
      + map_public_ip_on_launch                        = false
      + network_firewall_connectivity_type             = (known after apply)
      + owner_id                                       = (known after apply)
      + private_dns_hostname_type_on_launch            = (known after apply)
      + region                                         = "us-east-1"
      + tags                                           = {
          + "Environment" = "qa"
          + "Name"        = "qa-private-us-east-1b"
        }
      + tags_all                                       = {
          + "Environment" = "qa"
          + "Name"        = "qa-private-us-east-1b"
          + "lab"         = "terraform-vpc-module"
          + "student"     = "alisha"
        }
      + vpc_id                                         = (known after apply)
    }

  # module.network["qa"].aws_subnet.public["us-east-1a"] will be created
  + resource "aws_subnet" "public" {
      + arn                                            = (known after apply)
      + assign_ipv6_address_on_creation                = false
      + availability_zone                              = "us-east-1a"
      + availability_zone_id                           = (known after apply)
      + cidr_block                                     = "10.30.0.0/24"
      + enable_dns64                                   = false
      + enable_resource_name_dns_a_record_on_launch    = false
      + enable_resource_name_dns_aaaa_record_on_launch = false
      + id                                             = (known after apply)
      + ipv6_cidr_block                                = (known after apply)
      + ipv6_cidr_block_association_id                 = (known after apply)
      + ipv6_native                                    = false
      + map_public_ip_on_launch                        = true
      + network_firewall_connectivity_type             = (known after apply)
      + owner_id                                       = (known after apply)
      + private_dns_hostname_type_on_launch            = (known after apply)
      + region                                         = "us-east-1"
      + tags                                           = {
          + "Environment" = "qa"
          + "Name"        = "qa-public-us-east-1a"
        }
      + tags_all                                       = {
          + "Environment" = "qa"
          + "Name"        = "qa-public-us-east-1a"
          + "lab"         = "terraform-vpc-module"
          + "student"     = "alisha"
        }
      + vpc_id                                         = (known after apply)
    }

  # module.network["qa"].aws_subnet.public["us-east-1b"] will be created
  + resource "aws_subnet" "public" {
      + arn                                            = (known after apply)
      + assign_ipv6_address_on_creation                = false
      + availability_zone                              = "us-east-1b"
      + availability_zone_id                           = (known after apply)
      + cidr_block                                     = "10.30.1.0/24"
      + enable_dns64                                   = false
      + enable_resource_name_dns_a_record_on_launch    = false
      + enable_resource_name_dns_aaaa_record_on_launch = false
      + id                                             = (known after apply)
      + ipv6_cidr_block                                = (known after apply)
      + ipv6_cidr_block_association_id                 = (known after apply)
      + ipv6_native                                    = false
      + map_public_ip_on_launch                        = true
      + network_firewall_connectivity_type             = (known after apply)
      + owner_id                                       = (known after apply)
      + private_dns_hostname_type_on_launch            = (known after apply)
      + region                                         = "us-east-1"
      + tags                                           = {
          + "Environment" = "qa"
          + "Name"        = "qa-public-us-east-1b"
        }
      + tags_all                                       = {
          + "Environment" = "qa"
          + "Name"        = "qa-public-us-east-1b"
          + "lab"         = "terraform-vpc-module"
          + "student"     = "alisha"
        }
      + vpc_id                                         = (known after apply)
    }

  # module.network["qa"].aws_vpc.this will be created
  + resource "aws_vpc" "this" {
      + arn                                  = (known after apply)
      + cidr_block                           = "10.30.0.0/16"
      + default_network_acl_id               = (known after apply)
      + default_route_table_id               = (known after apply)
      + default_security_group_id            = (known after apply)
      + dhcp_options_id                      = (known after apply)
      + enable_dns_hostnames                 = true
      + enable_dns_support                   = true
      + enable_network_address_usage_metrics = (known after apply)
      + id                                   = (known after apply)
      + instance_tenancy                     = "default"
      + ipv6_association_id                  = (known after apply)
      + ipv6_cidr_block                      = (known after apply)
      + ipv6_cidr_block_network_border_group = (known after apply)
      + main_route_table_id                  = (known after apply)
      + network_firewall_association         = (known after apply)
      + owner_id                             = (known after apply)
      + region                               = "us-east-1"
      + tags                                 = {
          + "Environment" = "qa"
          + "Name"        = "qa"
        }
      + tags_all                             = {
          + "Environment" = "qa"
          + "Name"        = "qa"
          + "lab"         = "terraform-vpc-module"
          + "student"     = "alisha"
        }
    }

Plan: 9 to add, 0 to change, 0 to destroy.

Changes to Outputs:
  ~ vpc_ids = {
      + qa      = (known after apply)
        # (2 unchanged attributes hidden)
    }

    data.external.me: Reading...
data.external.me: Read complete after 1s [id=-]
module.network["dev"].data.aws_availability_zones.available: Reading...
module.network["staging"].data.aws_availability_zones.available: Reading...
module.network["qa"].aws_vpc.this: Refreshing state... [id=vpc-011c941996614b867]
module.network["staging"].aws_vpc.this: Refreshing state... [id=vpc-0280fc6eb6a848b04]
module.network["dev"].aws_vpc.this: Refreshing state... [id=vpc-09c27b3936de6ae0f]
module.network["dev"].data.aws_availability_zones.available: Read complete after 1s [id=us-east-1]
module.network["staging"].data.aws_availability_zones.available: Read complete after 1s [id=us-east-1]
module.network["qa"].aws_internet_gateway.this: Refreshing state... [id=igw-0dbd0a15523dbc57d]
module.network["staging"].aws_internet_gateway.this: Refreshing state... [id=igw-07113266677146647]
module.network["qa"].aws_subnet.private["us-east-1b"]: Refreshing state... [id=subnet-0c70c77200fbab872]
module.network["dev"].aws_subnet.private["us-east-1a"]: Refreshing state... [id=subnet-09df89a06e73e7c86]
module.network["qa"].aws_subnet.public["us-east-1b"]: Refreshing state... [id=subnet-07142625bb4bfbd4b]
module.network["staging"].aws_subnet.private["us-east-1b"]: Refreshing state... [id=subnet-0a593d15c1d53442a]
module.network["qa"].aws_subnet.private["us-east-1a"]: Refreshing state... [id=subnet-03246306768619bbe]
module.network["dev"].aws_internet_gateway.this: Refreshing state... [id=igw-035bf3dc59c9c6958]
module.network["dev"].aws_subnet.private["us-east-1b"]: Refreshing state... [id=subnet-0a17b3a2df923b946]
module.network["staging"].aws_subnet.private["us-east-1a"]: Refreshing state... [id=subnet-01bd00b7e045139a5]
module.network["dev"].aws_subnet.public["us-east-1a"]: Refreshing state... [id=subnet-005ccf8411c8130b3]
module.network["dev"].aws_subnet.public["us-east-1b"]: Refreshing state... [id=subnet-0dfd4ce762c7f0586]
module.network["staging"].aws_subnet.public["us-east-1a"]: Refreshing state... [id=subnet-0496d2741bfc61dbd]
module.network["qa"].aws_subnet.public["us-east-1a"]: Refreshing state... [id=subnet-0c051941f5a490f35]
module.network["staging"].aws_subnet.public["us-east-1b"]: Refreshing state... [id=subnet-0f39dbac7bd35ce2e]
module.network["qa"].aws_route_table.public: Refreshing state... [id=rtb-0f9f430cfdc078798]
module.network["dev"].aws_route_table.public: Refreshing state... [id=rtb-06a62c02080bfc223]
module.network["staging"].aws_route_table.public: Refreshing state... [id=rtb-0a09e5d8708dc1390]
module.network["dev"].aws_route_table_association.public["us-east-1a"]: Refreshing state... [id=rtbassoc-08d5f3142025abf31]
module.network["qa"].aws_route_table_association.public["us-east-1a"]: Refreshing state... [id=rtbassoc-0051e584ba9ee3e8a]
module.network["qa"].aws_route_table_association.public["us-east-1b"]: Refreshing state... [id=rtbassoc-0d9007b317077262b]
module.network["dev"].aws_route_table_association.public["us-east-1b"]: Refreshing state... [id=rtbassoc-0532e4487fd2e220b]
module.network["staging"].aws_route_table_association.public["us-east-1b"]: Refreshing state... [id=rtbassoc-08b6b605a15c50337]
module.network["staging"].aws_route_table_association.public["us-east-1a"]: Refreshing state... [id=rtbassoc-031208f3a8ad3913b]

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  - destroy

Terraform will perform the following actions:

  # module.network["qa"].aws_internet_gateway.this will be destroyed
  # (because module.network["qa"] is not in configuration)
  - resource "aws_internet_gateway" "this" {
      - arn      = "arn:aws:ec2:us-east-1:686699774218:internet-gateway/igw-0dbd0a15523dbc57d" -> null
      - id       = "igw-0dbd0a15523dbc57d" -> null
      - owner_id = "686699774218" -> null
      - region   = "us-east-1" -> null
      - tags     = {
          - "Environment" = "qa"
          - "Name"        = "qa-igw"
        } -> null
      - tags_all = {
          - "Environment" = "qa"
          - "Name"        = "qa-igw"
          - "lab"         = "terraform-vpc-module"
          - "student"     = "alisha"
        } -> null
      - vpc_id   = "vpc-011c941996614b867" -> null
    }

  # module.network["qa"].aws_route_table.public will be destroyed
  # (because module.network["qa"] is not in configuration)
  - resource "aws_route_table" "public" {
      - arn              = "arn:aws:ec2:us-east-1:686699774218:route-table/rtb-0f9f430cfdc078798" -> null
      - id               = "rtb-0f9f430cfdc078798" -> null
      - owner_id         = "686699774218" -> null
      - propagating_vgws = [] -> null
      - region           = "us-east-1" -> null
      - route            = [
          - {
              - cidr_block                 = "0.0.0.0/0"
              - gateway_id                 = "igw-0dbd0a15523dbc57d"
                # (12 unchanged attributes hidden)
            },
        ] -> null
      - tags             = {
          - "Environment" = "qa"
          - "Name"        = "qa-public"
        } -> null
      - tags_all         = {
          - "Environment" = "qa"
          - "Name"        = "qa-public"
          - "lab"         = "terraform-vpc-module"
          - "student"     = "alisha"
        } -> null
      - vpc_id           = "vpc-011c941996614b867" -> null
    }

  # module.network["qa"].aws_route_table_association.public["us-east-1a"] will be destroyed
  # (because module.network["qa"] is not in configuration)
  - resource "aws_route_table_association" "public" {
      - id             = "rtbassoc-0051e584ba9ee3e8a" -> null
      - region         = "us-east-1" -> null
      - route_table_id = "rtb-0f9f430cfdc078798" -> null
      - subnet_id      = "subnet-0c051941f5a490f35" -> null
        # (1 unchanged attribute hidden)
    }

  # module.network["qa"].aws_route_table_association.public["us-east-1b"] will be destroyed
  # (because module.network["qa"] is not in configuration)
  - resource "aws_route_table_association" "public" {
      - id             = "rtbassoc-0d9007b317077262b" -> null
      - region         = "us-east-1" -> null
      - route_table_id = "rtb-0f9f430cfdc078798" -> null
      - subnet_id      = "subnet-07142625bb4bfbd4b" -> null
        # (1 unchanged attribute hidden)
    }

  # module.network["qa"].aws_subnet.private["us-east-1a"] will be destroyed
  # (because module.network["qa"] is not in configuration)
  - resource "aws_subnet" "private" {
      - arn                                            = "arn:aws:ec2:us-east-1:686699774218:subnet/subnet-03246306768619bbe" -> null
      - assign_ipv6_address_on_creation                = false -> null
      - availability_zone                              = "us-east-1a" -> null
      - availability_zone_id                           = "use1-az1" -> null
      - cidr_block                                     = "10.30.10.0/24" -> null
      - enable_dns64                                   = false -> null
      - enable_lni_at_device_index                     = 0 -> null
      - enable_resource_name_dns_a_record_on_launch    = false -> null
      - enable_resource_name_dns_aaaa_record_on_launch = false -> null
      - id                                             = "subnet-03246306768619bbe" -> null
      - ipv6_native                                    = false -> null
      - map_customer_owned_ip_on_launch                = false -> null
      - map_public_ip_on_launch                        = false -> null
      - owner_id                                       = "686699774218" -> null
      - private_dns_hostname_type_on_launch            = "ip-name" -> null
      - region                                         = "us-east-1" -> null
      - tags                                           = {
          - "Environment" = "qa"
          - "Name"        = "qa-private-us-east-1a"
        } -> null
      - tags_all                                       = {
          - "Environment" = "qa"
          - "Name"        = "qa-private-us-east-1a"
          - "lab"         = "terraform-vpc-module"
          - "student"     = "alisha"
        } -> null
      - vpc_id                                         = "vpc-011c941996614b867" -> null
        # (5 unchanged attributes hidden)
    }

  # module.network["qa"].aws_subnet.private["us-east-1b"] will be destroyed
  # (because module.network["qa"] is not in configuration)
  - resource "aws_subnet" "private" {
      - arn                                            = "arn:aws:ec2:us-east-1:686699774218:subnet/subnet-0c70c77200fbab872" -> null
      - assign_ipv6_address_on_creation                = false -> null
      - availability_zone                              = "us-east-1b" -> null
      - availability_zone_id                           = "use1-az2" -> null
      - cidr_block                                     = "10.30.11.0/24" -> null
      - enable_dns64                                   = false -> null
      - enable_lni_at_device_index                     = 0 -> null
      - enable_resource_name_dns_a_record_on_launch    = false -> null
      - enable_resource_name_dns_aaaa_record_on_launch = false -> null
      - id                                             = "subnet-0c70c77200fbab872" -> null
      - ipv6_native                                    = false -> null
      - map_customer_owned_ip_on_launch                = false -> null
      - map_public_ip_on_launch                        = false -> null
      - owner_id                                       = "686699774218" -> null
      - private_dns_hostname_type_on_launch            = "ip-name" -> null
      - region                                         = "us-east-1" -> null
      - tags                                           = {
          - "Environment" = "qa"
          - "Name"        = "qa-private-us-east-1b"
        } -> null
      - tags_all                                       = {
          - "Environment" = "qa"
          - "Name"        = "qa-private-us-east-1b"
          - "lab"         = "terraform-vpc-module"
          - "student"     = "alisha"
        } -> null
      - vpc_id                                         = "vpc-011c941996614b867" -> null
        # (5 unchanged attributes hidden)
    }

  # module.network["qa"].aws_subnet.public["us-east-1a"] will be destroyed
  # (because module.network["qa"] is not in configuration)
  - resource "aws_subnet" "public" {
      - arn                                            = "arn:aws:ec2:us-east-1:686699774218:subnet/subnet-0c051941f5a490f35" -> null
      - assign_ipv6_address_on_creation                = false -> null
      - availability_zone                              = "us-east-1a" -> null
      - availability_zone_id                           = "use1-az1" -> null
      - cidr_block                                     = "10.30.0.0/24" -> null
      - enable_dns64                                   = false -> null
      - enable_lni_at_device_index                     = 0 -> null
      - enable_resource_name_dns_a_record_on_launch    = false -> null
      - enable_resource_name_dns_aaaa_record_on_launch = false -> null
      - id                                             = "subnet-0c051941f5a490f35" -> null
      - ipv6_native                                    = false -> null
      - map_customer_owned_ip_on_launch                = false -> null
      - map_public_ip_on_launch                        = true -> null
      - owner_id                                       = "686699774218" -> null
      - private_dns_hostname_type_on_launch            = "ip-name" -> null
      - region                                         = "us-east-1" -> null
      - tags                                           = {
          - "Environment" = "qa"
          - "Name"        = "qa-public-us-east-1a"
        } -> null
      - tags_all                                       = {
          - "Environment" = "qa"
          - "Name"        = "qa-public-us-east-1a"
          - "lab"         = "terraform-vpc-module"
          - "student"     = "alisha"
        } -> null
      - vpc_id                                         = "vpc-011c941996614b867" -> null
        # (5 unchanged attributes hidden)
    }

  # module.network["qa"].aws_subnet.public["us-east-1b"] will be destroyed
  # (because module.network["qa"] is not in configuration)
  - resource "aws_subnet" "public" {
      - arn                                            = "arn:aws:ec2:us-east-1:686699774218:subnet/subnet-07142625bb4bfbd4b" -> null
      - assign_ipv6_address_on_creation                = false -> null
      - availability_zone                              = "us-east-1b" -> null
      - availability_zone_id                           = "use1-az2" -> null
      - cidr_block                                     = "10.30.1.0/24" -> null
      - enable_dns64                                   = false -> null
      - enable_lni_at_device_index                     = 0 -> null
      - enable_resource_name_dns_a_record_on_launch    = false -> null
      - enable_resource_name_dns_aaaa_record_on_launch = false -> null
      - id                                             = "subnet-07142625bb4bfbd4b" -> null
      - ipv6_native                                    = false -> null
      - map_customer_owned_ip_on_launch                = false -> null
      - map_public_ip_on_launch                        = true -> null
      - owner_id                                       = "686699774218" -> null
      - private_dns_hostname_type_on_launch            = "ip-name" -> null
      - region                                         = "us-east-1" -> null
      - tags                                           = {
          - "Environment" = "qa"
          - "Name"        = "qa-public-us-east-1b"
        } -> null
      - tags_all                                       = {
          - "Environment" = "qa"
          - "Name"        = "qa-public-us-east-1b"
          - "lab"         = "terraform-vpc-module"
          - "student"     = "alisha"
        } -> null
      - vpc_id                                         = "vpc-011c941996614b867" -> null
        # (5 unchanged attributes hidden)
    }

  # module.network["qa"].aws_vpc.this will be destroyed
  # (because module.network["qa"] is not in configuration)
  - resource "aws_vpc" "this" {
      - arn                                  = "arn:aws:ec2:us-east-1:686699774218:vpc/vpc-011c941996614b867" -> null
      - assign_generated_ipv6_cidr_block     = false -> null
      - cidr_block                           = "10.30.0.0/16" -> null
      - default_network_acl_id               = "acl-0b6f3648f03b73883" -> null
      - default_route_table_id               = "rtb-099f4fb5c5f9a877a" -> null
      - default_security_group_id            = "sg-0a5bdb289f0f3cfa4" -> null
      - dhcp_options_id                      = "dopt-0d5b6b21a0df85bf4" -> null
      - enable_dns_hostnames                 = true -> null
      - enable_dns_support                   = true -> null
      - enable_network_address_usage_metrics = false -> null
      - id                                   = "vpc-011c941996614b867" -> null
      - instance_tenancy                     = "default" -> null
      - ipv6_netmask_length                  = 0 -> null
      - main_route_table_id                  = "rtb-099f4fb5c5f9a877a" -> null
      - network_firewall_association         = [] -> null
      - owner_id                             = "686699774218" -> null
      - region                               = "us-east-1" -> null
      - tags                                 = {
          - "Environment" = "qa"
          - "Name"        = "qa"
        } -> null
      - tags_all                             = {
          - "Environment" = "qa"
          - "Name"        = "qa"
          - "lab"         = "terraform-vpc-module"
          - "student"     = "alisha"
        } -> null
        # (4 unchanged attributes hidden)
    }

Plan: 0 to add, 0 to change, 9 to destroy.

Changes to Outputs:
  ~ vpc_ids = {
      - qa      = "vpc-011c941996614b867"
        # (2 unchanged attributes hidden)
    }

─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

Note: You didn't use the -out option to save this plan, so Terraform can't guarantee to take exactly these actions if you run "terraform apply" now.
anupshakya@alysh

─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

Note: You didn't use the -out option to save this plan, so Terraform can't guarantee to take exactly these actions if you run "terraform apply" now.

for_each uses names, so removing qa removes only QA. count uses list positions, so removing one item can shift the others and make Terraform change them too.

### Q2. You first wrote `count` for the subnets and then removed the first availability zone. What did the plan want to do to the other subnets, and why? How does `for_each` avoid it?

**Your answer:**

count uses list positions. When I removed the first zone, the other zones moved up. Terraform wanted to change the first two entries and delete the last one.

for_each uses zone names. Terraform wanted to delete only us-east-1a, the zone I removed.

### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**

PASS  no AWS keys in the repository
== The networks in AWS ==
Your handle (from your IAM user name): alisha
PASS  exactly two VPCs, for dev and staging (qa was added and removed again)
PASS  dev is 10.10.0.0/16 and staging is 10.20.0.0/16
PASS  dev: 2 public and 2 private subnets in 2 availability zones, all /24 inside the VPC
PASS  dev: the public subnets route to the internet gateway, the private ones do not
PASS  staging: 2 public and 2 private subnets in 2 availability zones, all /24 inside the VPC
PASS  staging: the public subnets route to the internet gateway, the private ones do not
PASS  no NAT Gateway exists (enable_nat is off)
== Terraform state ==
PASS  the state tracks both environments, and only those
PASS  terraform plan finds nothing to change

ALL CHECKS PASSED (25/25)

### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**
Checking account 686699774218, region us-east-1
Your handle: alisha
PASS  no VPC tagged lab=terraform-vpc-module and student=alisha
PASS  no NAT Gateway tagged lab=terraform-vpc-module and student=alisha (they bill every hour)
PASS  no Elastic IP tagged lab=terraform-vpc-module and student=alisha
PASS  no internet gateway tagged lab=terraform-vpc-module and student=alisha
PASS  no subnet tagged lab=terraform-vpc-module and student=alisha
PASS  no state file left in terraform/

TEARDOWN VERIFIED (6/6) in account 686699774218
