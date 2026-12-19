# WristLab Prometheus

Investigate failed scrapes and firing alerts in Prometheus.

![WristLab Prometheus simulator preview](images/preview.png)

## Key features

Select a job. A reading of 75% with Scrape success at 3/4 means three targets responded at the latest scrape. Open Failed to find the fourth. Alerts shows firing alerts. Database shows series, sample rate and block bytes.

## Quick start

Download **WLPrometheus-Setup.zip** from the [latest release](https://github.com/willtheorangeguy/garmin-prometheus/releases/latest). Follow [Getting started](getting-started.md) to connect your watch to WristLab Gateway v2.

## Where to next

<div class="grid cards" markdown>

- [Choose a watch build](compatibility.md)
- [Configure the gateway and watch](configuration.md)
- [Explore Jobs](usage.md)
- [Fix a connection problem](troubleshooting.md)

</div>

## Support

[Report an issue](https://github.com/willtheorangeguy/garmin-prometheus/issues/new) with the watch profile, release tag and connection result. Remove tokens and private hostnames first.
