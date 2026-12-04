# Integrate whatwatt Go with evcc

For evcc 0.320.0 and newer, use the built-in `whatwatt-go` template as your **Grid meter**.
It measures net power at the grid connection for functions such as solar surplus charging.

## Requirements

- An active whatwatt Plus license or higher.
- Access to the local whatwatt Go REST API from the system running evcc.
- Synchronized clocks on whatwatt Go and the system running evcc.

The optional `password` field takes the local whatwatt Go web interface password on devices
with firmware that supports HTTP Digest authentication.

## Configure the grid meter

### evcc web interface

1. Open **Configuration** → **Grid** in evcc.
2. In the **Grid meter** section, select **whatwatt Go** as the meter model.
3. Enter the local IP address or hostname of whatwatt Go and save the meter.

### `evcc.yaml`

Use this entry under `meters` if you manage the grid meter in `evcc.yaml`.

```yaml
meters:
  - name: my_grid
    type: template
    template: whatwatt-go
    usage: grid
    host: 192.0.2.2
```

Replace the example IP address `192.0.2.2` in `host` with your device's local IP address.
For a new entry, set `site.meters.grid` to `my_grid`. When replacing an existing entry referenced
by `site.meters.grid`, keep its name in place of `my_grid`. Use a single meter entry for this
measurement point across the web interface and `evcc.yaml`. Save the file and restart evcc.

## How readings are interpreted

evcc reads `GET /api/v1/report` directly from whatwatt Go on the local network, without a cloud
service. It calculates net grid power in watts as `(positive.total − negative.total) × 1000`,
using the two active power totals in kW. Positive power means grid import and negative power
means grid export. Both totals must be numbers. A `null` value means the power total is unavailable.

Imported and exported energy are separate cumulative counters in kWh. Their availability depends
on the connected meter model.

The template rejects a report if the meter status differs from `OK` or if the report timestamp
is more than 60 seconds old or more than 10 seconds ahead of the evcc clock.
The default `cache` setting lets evcc reuse an HTTP response for 1 second. The connected meter
and its reporting configuration determine when new measurements are available.

## Verify before enabling charging control

With the same configuration as your evcc service, query the configured meter.

```sh
evcc meter my_grid
```

Use the configured name if it differs from `my_grid`. To select a YAML file explicitly, run
`evcc -c /path/to/evcc.yaml meter my_grid`. For a meter configured through the web interface,
run `evcc meter` with the service's database to list meters and find the assigned name.

1. Check for positive power while the site draws power from the grid.
2. Check for negative power while the site exports power to the grid.
3. If the meter model provides both energy counters, check that evcc reports both import and
   export totals in kWh.

If the checks fail, review the evcc logs and verify the device address, license and clocks.

## Migrating an older configuration

The former REST example read imported power only, which is unsuitable for solar surplus charging.
Replace that entry with the built-in template when upgrading to evcc 0.320.0 or newer.

## Related documentation

- [whatwatt Go meter template](https://docs.evcc.io/en/meters/whatwatt-go/)
- [evcc configuration guide](https://docs.evcc.io/en/installation/configuration/)
- [evcc meter command](https://docs.evcc.io/en/reference/cli/evcc_meter/)
- [evcc 0.320.0 release notes](https://github.com/evcc-io/evcc/releases/tag/0.320.0)
- [Local REST polling and report fields](../20-rest/polling.md)
