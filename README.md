# IPv4 remaining statistics

How much IPv4 is left, and how fast it is going: the IPv4 addresses each Regional Internet Registry can still issue, the blocks each registry's file dates to every month since 1982, and the waiting lists.

At the 1 December 2026 update the five registries list 3,446,080 IPv4 addresses as available: APNIC 2,872,384, AFRINIC 562,688, LACNIC 6,912, RIPE NCC 4,096 and ARIN 0.

| File | What it holds |
|---|---|
| `ipv4-remaining-statistics.csv` | One row per registry and month: `registry`, `month`, `blocks`, `ipv4_addresses` (the blocks the registry's file dates to that month and the addresses in them), December 1982 to today. |
| `ipv4-remaining-statistics.json` | The full dataset: the addresses available today in total and per registry, every registry's addresses by status (allocated, assigned, reserved, available), yearly and monthly issue counts in total and per registry, the waiting lists, and the source files with their publication dates. |

The files are the ones LARUS publishes at <https://larus.net/data/ipv4-remaining-statistics.csv> and <https://larus.net/data/ipv4-remaining-statistics.json> with the page [How Much IPv4 Is Left?](https://larus.net/ipv4-remaining-statistics/). They are refreshed every month from the latest published files.

## Read it

```sh
# addresses each registry lists as available today
curl -s https://larus.net/data/ipv4-remaining-statistics.json | jq '.registries[] | {registry, available}'

# blocks and addresses issued in the last three years, all registries together
curl -s https://larus.net/data/ipv4-remaining-statistics.json | jq '.yearly[-3:]'

# the waiting lists as the registries publish them
curl -s https://larus.net/data/ipv4-remaining-statistics.json | jq '.waitingLists'
```

```python
import pandas as pd
issued = pd.read_csv("https://raw.githubusercontent.com/LARUS-Limited/ipv4-remaining-statistics/main/ipv4-remaining-statistics.csv")
print(issued[issued["month"] >= "2026-01"].groupby("registry")["ipv4_addresses"].sum())
```

## Sources

Each registry publishes a daily delegated-statistics file in one shared format: one line per resource block, with its country, type, first-issue date, size and status. Each figure here comes from the file below; open it to check the number.

| Registry | Published file |
|---|---|
| ARIN | <https://ftp.arin.net/pub/stats/arin/delegated-arin-extended-latest> |
| RIPE NCC | <https://ftp.ripe.net/pub/stats/ripencc/delegated-ripencc-extended-latest> |
| APNIC | <https://ftp.apnic.net/stats/apnic/delegated-apnic-extended-latest> |
| LACNIC | <https://ftp.lacnic.net/pub/stats/lacnic/delegated-lacnic-extended-latest> |
| AFRINIC | <https://ftp.afrinic.net/pub/stats/afrinic/delegated-afrinic-extended-latest> |

The waiting-list figures come from each registry's own waiting-list page; the JSON file carries the address of each.

## Use and citation

The compiled tables and this description are published under the Creative Commons Attribution 4.0 International licence ([CC BY 4.0](LICENSE)). Use them in research, articles, tools and models; name LARUS as the source and link to <https://larus.net/ipv4-remaining-statistics/>.

Cite as: LARUS Limited, *IPv4 remaining statistics*, <https://github.com/LARUS-Limited/ipv4-remaining-statistics> (the month you read it). `CITATION.cff` carries the same reference for citation tools.

Related data: [IPv4 transfer statistics](https://github.com/LARUS-Limited/ipv4-transfer-statistics) · [LARUS IPv4 lease price index](https://github.com/LARUS-Limited/ipv4-lease-price-index)

## LARUS

IPv4 Leasing with Guaranteed Renewal. Your business runs on its IPs. Lease them from the first-party operator whose court-recognized rights foundation, direct operations and Continuity Critical keep them renewing with you. Lease IPv4 You’ll Never Lose.

For ISPs, hosting platforms, data centres and network operators. From your first /24 to Unlimited IPv4, your plan grows with your services.

- [Lease IPv4 addresses from LARUS](https://larus.net/ip-leasing-continuity-assurance/)
- [Global IPv4 pricing and market statistics](https://larus.net/global-ipv4-pricing-market-statistics/)
- [IPv4 leasing: your questions answered](https://larus.net/blog/ipv4-leasing-questions-answered/)
- Tools: [lease-or-buy calculator](https://larus.net/ipv4-lease-or-buy-calculator/) · [IP address lookup](https://larus.net/ip-lookup/) · [what is my IP](https://larus.net/what-is-my-ip/) · [subnet calculator](https://larus.net/ipv4-subnet-calculator/) · [transfer statistics](https://larus.net/ipv4-transfer-statistics/) · [transfer checker](https://larus.net/ipv4-transfer-checker/)
