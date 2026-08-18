# Mango Cloud Billing API
Mango Cloud Billing API is the billing backend used by
[Mango Cloud](https://www.mangowifi.cloud/), Router Architects'
open-source managed Wi-Fi and connectivity operations platform.

The service is based on the open-source Lago billing platform and is
integrated into Mango Cloud to support provider billing and subscription
workflows.

## Role in Mango Cloud

This service provides the billing backend for
[Mango Cloud](https://www.mangowifi.cloud/).

Within Mango Cloud, the billing layer supports service-provider workflows
such as:

- Subscription and plan management
- Usage-based and recurring billing
- Customer and subscriber billing records
- Invoice generation
- Service lifecycle and billing-state integration
- Integration with Mango Cloud subscriber and OSS/BSS workflows

The billing service connects the managed connectivity platform with the
commercial workflows ISPs and MSPs use to sell and operate services.

## Upstream Project

This service is based on [Lago](https://github.com/getlago/lago), an
open-source billing platform supporting usage-based and subscription billing.

Router Architects integrates and extends the billing service as part of
Mango Cloud's OSS/BSS and service-provider workflows.

For upstream Lago documentation, refer to the Lago project documentation.

# Lago API
Lago is an open-source Stripe Billing alternative.

This library will allow you to build an entire billing logic from scratch, even the most complex one. Lago is a real-time event-based library made for usage-based billing, subscription-based billing, and all the nuances of pricing in between.

## Current Releases

| Project            | Release Badge                                                                                       |
|--------------------|-----------------------------------------------------------------------------------------------------|
| **Lago**           | [![Lago Release](https://img.shields.io/github/v/release/getlago/lago)](https://github.com/getlago/lago/releases) |
| **Lago API**     | [![Lago API Release](https://img.shields.io/github/v/release/getlago/lago-api)](https://github.com/getlago/lago-api/releases) |

## Documentation

The official Lago documentation is available here : https://doc.getlago.com

## Contributing

The contribution documentation is available [here](https://github.com/getlago/lago-api/blob/main/CONTRIBUTING.md)

## Development Environment

Check the wiki [guide](https://github.com/getlago/lago-api/wiki)

## License

Lago is distributed under [AGPL-3.0](LICENSE).
