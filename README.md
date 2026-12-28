<p align="center">
  <a href="https://amper-ip.info">
    <img src="logo.svg" alt="Amper IP Info" width="72" height="72">
  </a>
</p>

<h1 align="center">Amper IP Info country blocks</h1>

<p align="center">
  Weekly IPv4 and IPv6 prefixes grouped by country, exported from the Amper IP Info database.
</p>

<p align="center">
  <a href="https://amper-ip.info"><img src="https://img.shields.io/badge/website-amper--ip.info-2797FF" alt="Website"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-CC%20BY%204.0-blue" alt="License: CC BY 4.0"></a>
  <img src="https://img.shields.io/badge/updated-weekly-success" alt="Updated weekly">
  <img src="https://img.shields.io/badge/IPv4%20%2B%20IPv6-CIDR-informational" alt="IPv4 and IPv6 CIDR">
  <a href="https://github.com/amper-team/amper-ip-info/stargazers"><img src="https://img.shields.io/github/stars/amper-team/amper-ip-info?style=flat&amp;v=20261228" alt="GitHub stars"></a>
</p>

<p align="center">
  <a href="https://amper-ip.info">Live lookup</a> ·
  <a href="https://amper-ip.info/data/amper-ipinfo.mmdb.gz">Download MMDB</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="countries.json">Country index</a>
</p>

---

Ready-to-use country lists for firewalls, `ipset`, nginx `geo`, and similar tooling. Each file is a plain list of CIDR prefixes for one country, taken from the same weekly Amper IP Info database that [amper-ip.info](https://amper-ip.info) uses for live lookup and that we publish as the [MMDB](https://amper-ip.info/data/amper-ipinfo.mmdb.gz).

For a single IP address, use [amper-ip.info](https://amper-ip.info). The full weekly MMDB is available at [amper-ip.info/data](https://amper-ip.info/data/amper-ipinfo.mmdb.gz) and includes country, ASN, ISP, and city.

## The database behind the lists

Amper IP Info keeps its own weekly database of the public Internet and uses it for the live lookup on [amper-ip.info](https://amper-ip.info). The country files here are the country view of that same release, so a prefix you put into a firewall belongs to the same build as the answer on the site and in the published MMDB.

The current release covers 253 countries, 337,573 IPv4 prefixes, and 381,991 IPv6 prefixes, and country is present for 98.6% of the networks in the MMDB. Each file is already aggregated into CIDR form, which means you can download one country and use it without parsing the full database or regrouping networks yourself. [`metadata.json`](metadata.json) records the build time and the SHA-256 of the MMDB this export was taken from.

## Quick start

Download one country:

```bash
curl -fsSL https://raw.githubusercontent.com/amper-team/amper-ip-info/main/country/us/ipv4.txt
curl -fsSL https://raw.githubusercontent.com/amper-team/amper-ip-info/main/country/us/ipv6.txt
```

Preview the first prefixes:

```bash
curl -fsSL https://raw.githubusercontent.com/amper-team/amper-ip-info/main/country/us/ipv4.txt | head
curl -fsSL https://raw.githubusercontent.com/amper-team/amper-ip-info/main/country/us/ipv6.txt | head
```

```text
1.32.232.0/21
2.24.16.0/20
2.24.64.0/18
2.24.192.0/19
2.25.64.0/18
```

```text
2001:4:112::/48
2001:200:135::/48
2001:200:17a::/47
2001:400::/32
2001:418::/36
```

Clone everything:

```bash
git clone https://github.com/amper-team/amper-ip-info.git
```

## Overview

- IPv4 and IPv6 prefixes in CIDR notation
- One directory per country (`ISO 3166-1 alpha-2`)
- Updated with each weekly Amper IP Info MMDB release
- Current build details in [`metadata.json`](metadata.json)

| Item | Value |
|---|---|
| Countries | 253 |
| IPv4 prefixes | 337,573 |
| IPv6 prefixes | 381,991 |
| Format | CIDR, one prefix per line |
| Cadence | Weekly |

## Layout

```text
country/us/ipv4.txt
country/us/ipv6.txt
country/de/ipv4.txt
country/de/ipv6.txt
...
countries.json
metadata.json
logo.svg
```

Each `ipv4.txt` and `ipv6.txt` has one prefix per line. A country directory always has `ipv4.txt`, and it has `ipv6.txt` when this release contains IPv6 prefixes for that country. [`countries.json`](countries.json) lists the country codes and how many IPv4 and IPv6 prefixes each country holds. [`metadata.json`](metadata.json) records `built_at` and the SHA-256 of the MMDB the export was taken from.

## Updates

The lists are published right after the weekly MMDB goes out, which is around 03:00 UTC on Mondays. The build itself starts at 02:30 UTC, so a download taken at the start of the run can still be the previous release. The `built_at` field in `metadata.json` is the timestamp of the release currently in this repository.

## Notes

Country assignment follows the Amper IP Info MMDB, and a live lookup on amper-ip.info can be more specific for a single address. Anycast and CDN networks are often registered in one country and served from many others, which is why these lists work best as a coarse filter. The data is provided as-is.

## License

Country prefix lists, [`countries.json`](countries.json), and [`metadata.json`](metadata.json) are licensed under [CC BY 4.0](LICENSE). You may use, share, and adapt the lists, including commercially, if you credit **Amper IP Info**, link to [https://amper-ip.info](https://amper-ip.info) and [this repository](https://github.com/amper-team/amper-ip-info), and indicate if you changed the data. The Amper name and logo are trademarks and are not covered by this license.
