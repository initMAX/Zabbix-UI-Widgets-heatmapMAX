<div align="center">

<h1>heatmapMAX</h1>

<p>
developed and maintained by
<a href="https://www.initmax.com"><img alt="initMAX" src="./.readme/logo/initmax-logo-framed.svg" height="22" valign="middle"></a>
and community
</p>

<p><strong>See which hours are busiest and when problems recur.</strong><br>
Compare measurements and problem counts on the same Zabbix dashboard, then inspect an interval to see the numbers behind its colour.</p>

<p>
<img src="./.readme/badge/zabbix.svg" alt="Zabbix 6.0-8.0">
<img src="./.readme/badge/version.svg" alt="version 2.0.0">
<img src="./.readme/badge/php.svg" alt="PHP 7.4+">
<img src="./.readme/badge/pro.svg" alt="PRO commercial">
<img src="./.readme/badge/gpg.svg" alt="GPG signed">
</p>

<p>
<a href="#what-you-can-build"><strong>Features</strong></a> &nbsp;·&nbsp;
<a href="#examples"><strong>Examples</strong></a> &nbsp;·&nbsp;
<a href="#install"><strong>Install</strong></a> &nbsp;·&nbsp;
<a href="#free-vs-pro"><strong>FREE vs PRO</strong></a> &nbsp;·&nbsp;
<a href="https://portal.initmax.com"><strong>Portal</strong></a> &nbsp;·&nbsp;
<a href="https://www.initmax.com/wiki/heatmapmax/"><strong>Docs</strong></a>
</p>

<br>

<img src="./.readme/screen/01-overview.png" width="880" alt="Fourteen days of CPU measurements and problem events shown in five heatmapMAX widgets">

</div>

---

## Why heatmapMAX

A line chart can show a CPU spike. A calendar can show whether that spike happens every morning at the same hour. Put a problem histogram next to it to see whether alerts arrive at the same time.

## What you can build

<table>
<tr>
<td width="50%"><strong>Weekly patterns</strong><br>Put days on the horizontal axis and hours on the vertical axis. Compare a busy shift with the same hours yesterday.</td>
<td width="50%"><strong>Value distributions</strong><br>Group samples into ranges. See whether high CPU usage is typical or limited to a few observations.</td>
</tr>
<tr>
<td><strong>Problem volume</strong><br>Count new problem events by interval. Split bars by severity to see which problems account for the rise.</td>
<td><strong>Repeated incidents</strong><br>Use an event calendar and highlight intervals that exceed a chosen count.</td>
</tr>
<tr>
<td><strong>Compact comparisons</strong><br>Stack narrow colour bands for several systems and use the same scale on each one.</td>
<td><strong>Shared layouts</strong><br>Load a built-in preset. A Super admin can save a display configuration for other dashboard editors to reuse.</td>
</tr>
</table>

## Examples

The examples use simulated CPU measurements and problem events.

<table>
<tr>
<td width="50%"><img src="./.readme/screen/02-calendar.png" alt="Average CPU utilisation by hour and day"><br>Hourly averages in a daily calendar</td>
<td width="50%"><img src="./.readme/screen/03-distribution.png" alt="CPU measurements grouped into ranges"><br>Value distribution over time</td>
</tr>
<tr>
<td><img src="./.readme/screen/04-histogram.png" alt="Problem events stacked by severity"><br>Daily problem counts by severity</td>
<td><img src="./.readme/screen/05-events.png" alt="Problem event calendar with highlighted intervals"><br>Intervals that exceed the storm threshold</td>
</tr>
</table>

## Configuration

1. Edit a dashboard and add **heatmapMAX**. Choose **Values** for numerical items or **Problem events** for incident counts.
2. Select the objects to include. For measurements, pick items with the same units. Keep the item limit small for broad patterns.
3. Choose a rendering mode and period. Follow the dashboard time selector or set a fixed interval for this widget.
4. Set the scale and thresholds, then apply the widget and save the dashboard. Hover a cell or use the arrow keys and press Enter to inspect it. Escape closes a pinned detail.

<p align="center"><img src="./.readme/screen/06-settings.png" width="760" alt="Widget settings with data source, item filters and rendering options"></p>

Selecting a preset shows its name. **Load** applies its settings to the editor. Check the selection before saving the dashboard.

<p align="center"><img src="./.readme/screen/07-presets.png" width="880" alt="The preset selector open on the dashboard"></p>

## Install

### Easiest way - the guided installer on the Portal

Sign in with a PRO entitlement. Select your frontend operating system, copy the installation command and run it on each Zabbix frontend. Check **Administration → General → Modules** and add the widget to a dashboard.

<p align="center"><a href="https://portal.initmax.com/catalog/zabbix-heatmapmax#how-to-install"><strong>Open the installer on the Portal</strong></a></p>

For a manual installation, download the source ZIP from the Portal and follow the included installation guide. Back up the current module directory and dashboard configuration before upgrading. Keep the existing registration and replace the old files with the matching runtime.

## FREE vs PRO

heatmapMAX is available as a single PRO edition.

| Feature | PRO |
| --- | :---: |
| Value calendar, distribution heatmap and continuous colour band | ✅ |
| Item, host and group filters, name patterns and tags | ✅ |
| Dashboard time range or a custom interval | ✅ |
| Problem event calendar and histogram with optional severity stacks | ✅ |
| Custom scales, fixed thresholds and simple trigger comparisons | ✅ |
| Highlight intervals above an event count | ✅ |
| Built-in and shared display presets | ✅ |
| One package for Zabbix 6.0 - 8.0 | ✅ |
| Localised into all supported locales (27 Zabbix display languages) | ✅ |
| High availability ready | ✅ |
| Licence | [Commercial](./LICENSE-PRO.md) |

## Requirements

| Requirement | Details |
| --- | --- |
| **Zabbix** | 6.0 · 6.2 · 6.4 · 7.0 · 7.2 · 7.4 · 8.0 |
| **PHP** | 7.4 or newer, subject to your Zabbix version |
| **OS** | Debian/Ubuntu, RHEL-compatible distributions, SUSE or Alpine |
| **Editions** | PRO |
| **Permissions** | The viewer needs access to monitored objects. Only Super admins manage shared presets. |
| **Languages** | 27 Zabbix display languages |
| **High availability** | Install the same package on every frontend. Presets live in the Zabbix database and dashboard configuration follows the widget. |

### One package, seven Zabbix versions

Zabbix 6.0 and 6.2 use manifest v1. The installer selects manifest v2 from 6.4 onwards. On 6.x, select objects directly and use the dashboard or a custom time range. Zabbix 7.0 and newer also support time references from another widget.

## Support &amp; links

- **[Documentation / Wiki](https://www.initmax.com/wiki/heatmapmax/)**
- **[Product page](https://www.initmax.com/product/heatmapmax/)**
- **[Portal](https://portal.initmax.com)** - downloads, tokens, support tickets
- **[support@initmax.com](mailto:support@initmax.com)**

---

<div align="center">
<sub>PRO: <a href="./LICENSE-PRO.md">commercial</a> &nbsp;·&nbsp; © 2021-2026 initMAX s.r.o.</sub>
</div>
