---
title: Loxone Integration
category: integrations
tags:
- loxone
- home_automation
- energy_monitoring
- smart_home
difficulty: intermediate
device_compatibility:
- WW_Go_1.2
- all
last_verified: '2025-10-08'
---

# Loxone Integration

## Document Context

- **Purpose**: Complete integration guide for connecting whatwatt Go devices with Loxone home automation system for energy monitoring and control
- **When to use**: Smart home setups with Loxone Miniserver, energy management automation, consumption monitoring, load balancing scenarios
- **Prerequisites**: Loxone Miniserver Gen 1/2, Loxone Config software, whatwatt Go device on network, basic Loxone programming knowledge
- **Related to**: HTTP virtual inputs, energy monitoring blocks, data visualization, automation triggers based on energy consumption
- **Verification scope**: HTTP input settings and authentication compatibility were checked against the product documentation.

## Key Facts

- **Integration method**: HTTP REST API polling via Loxone Virtual HTTP Input
- **Update frequency**: Configurable polling interval (recommended: 30-60 seconds)
- **Data format**: JSON energy measurements parsed by Loxone
- **Authentication**: The native Loxone Virtual HTTP Input supports HTTP Basic only. A password-protected whatwatt Go running firmware 1.10.x or later requires HTTP Digest, so this input cannot poll it directly.
- **License**: Requires Plus or higher because the integration polls `/api/v1/report`
- **Monitoring capabilities**: Real-time power, energy counters, voltage, current, frequency
- **Automation potential**: Load shedding, solar optimization, peak demand management
- **Visualization**: Built-in Loxone energy monitoring widgets
- **Error handling**: Connection monitoring and fallback logic

This guide shows how to integrate whatwatt Go energy monitoring into Loxone for comprehensive smart home energy management.

## Overview

The Virtual HTTP Input polls `/api/v1/report` for grid measurements. Check authentication compatibility before configuring the input.

--8<-- "../_partials/license-plus-note.md"

## Prerequisites

### Hardware

- Loxone Miniserver (Gen 1 or Gen 2)
- whatwatt Go device (firmware 1.2+)
- Stable network connection for both devices

### Software

- Loxone Config (latest version)
- Access to Loxone configuration

### Network Setup

- Both devices on same network or accessible via routing
- HTTP connectivity from Miniserver to whatwatt Go
- Optional: Static IP for whatwatt Go device

## Step 1: Prepare whatwatt Go Device

### 1.1 Find Device IP Address

Use device discovery to find your whatwatt Go:

```bash
# Method 1: mDNS hostname
ping whatwatt-XXXXXX.local

# Method 2: Network scan
nmap -sn 192.168.1.0/24 | grep -A2 -B2 whatwatt
```

### 1.2 Test API Access

From a computer, check the endpoints and inspect the response headers. A protected device responds to these unauthenticated requests with HTTP 401 and a `WWW-Authenticate` header.

```bash
# Test system endpoint
curl -i http://DEVICE_IP/api/v1/system

# Test energy data
curl -i http://DEVICE_IP/api/v1/report
```

The second request works only when the device license is Plus or higher.

Expected response format:

```json
{
  "report": {
    "id": 7892,
    "interval": 6.749,
    "tariff": 1,
    "date_time": "2025-10-07T14:26:10Z",
    "date_time_local": "2025-10-07T14:26:10+02:00",
    "instantaneous_power": {
      "active": {
        "positive": {
          "total": 2.456,
          "l1": 0.823,
          "l2": 0.891,
          "l3": 0.742
        },
        "negative": {
          "total": 0,
          "l1": 0,
          "l2": 0,
          "l3": 0
        }
      }
    },
    "voltage": {
      "l1": 231.2,
      "l2": 230.8,
      "l3": 232.1
    },
    "current": {
      "l1": 3.6,
      "l2": 3.9,
      "l3": 3.2
    },
    "energy": {
      "active": {
        "positive": {
          "total": 1234.5678
        },
        "negative": {
          "total": 98.7654
        }
      }
    }
  },
  "meter": {
    "status": "OK",
    "interface": "MBUS",
    "protocol": "DLMS",
    "logical_name": "LGZ1030784855204"
  },
  "system": {
    "id": "ECC9FF5C7F14",
    "date_time": "2025-10-07T14:26:24Z"
  }
}
```

## Step 2: Configure Loxone Integration

### 2.1 Create Virtual HTTP Input

1. **Open Loxone Config**
2. **Navigate to Periphery → Virtual Inputs**
3. **Add new Virtual HTTP Input**:
   - **Name**: `whatwatt_Energy`
   - **Address**: `http://DEVICE_IP/api/v1/report`
   - **Polling cycle**: `60` seconds between requests in this example

### 2.2 Configure HTTP Settings

Set **Timeout** in milliseconds. Loxone accepts **10–8000 ms**. For example, enter `3000` to wait up to three seconds for a response. The polling cycle is a separate setting in seconds. [Loxone Virtual HTTP Input properties](https://www.loxone.com/enen/kb/virtual-http-input/)

If a Web UI password is set, check the authentication scheme in the response from step 1.2.
Firmware before 1.10.x uses Basic, which the input supports. Firmware 1.10.x and later uses Digest.
A Digest challenge rules out direct polling with this input, even with the correct password.
[whatwatt Go REST authentication](../20-rest/polling.md#endpoint-details)

### 2.3 Parse JSON Response

Add multiple Virtual HTTP Input Commands to extract data:

| Command Name | JSON Path | Description |
|--------------|-----------|-------------|
| `Power_Total` | `report.instantaneous_power.active.positive.total` | Grid import power (kW) |
| `Power_Export` | `report.instantaneous_power.active.negative.total` | Grid export power (kW) |
| `Power_L1` | `report.instantaneous_power.active.positive.l1` | Phase L1 grid import power (kW) |
| `Power_L2` | `report.instantaneous_power.active.positive.l2` | Phase L2 grid import power (kW) |
| `Power_L3` | `report.instantaneous_power.active.positive.l3` | Phase L3 grid import power (kW) |
| `Energy_Import` | `report.energy.active.positive.total` | Cumulative grid import (kWh) |
| `Energy_Export` | `report.energy.active.negative.total` | Cumulative grid export (kWh) |
| `Voltage_L1` | `report.voltage.l1` | Phase L1 voltage (V) |
| `Voltage_L2` | `report.voltage.l2` | Phase L2 voltage (V) |
| `Voltage_L3` | `report.voltage.l3` | Phase L3 voltage (V) |
| `Current_L1` | `report.current.l1` | Phase L1 current (A) |
| `Current_L2` | `report.current.l2` | Phase L2 current (A) |
| `Current_L3` | `report.current.l3` | Phase L3 current (A) |
| `Meter_Status` | `meter.status` | Meter communication status |
| `Device_ID` | `system.id` | Device unique identifier |

## Step 3: Create Energy Monitoring Logic

### 3.1 Add Energy Monitor Block

For the legacy Energy Monitor block, select **Object Inputs** as the data source and set `Abs = 1`
so the block reads the cumulative energy counters as absolute values.

| Energy Monitor input | Connect | Unit |
| --- | --- | --- |
| `Gpwr` (grid power) | `Power_Total − Power_Export` | kW |
| `Gi` (grid import) | `Energy_Import` | kWh |
| `Ge` (grid export) | `Energy_Export` | kWh |

Update `Gpwr` only when both power readings are valid numbers from the same report and `meter.status` is `OK`.
Positive means grid import, negative means grid export, and zero means the flows balance.
If either reading is missing or `null`, mark grid power unavailable and skip that update.
Use a separate inverter or load measurement for automations that need PV production or household consumption.
[Loxone Energy Monitor inputs and parameters](https://www.loxone.com/enus/kb/energy-monitor/)

The three inputs above use the API units directly. If you use a Meter Bidirectional block configured for W and Wh,
multiply net grid power by 1000 for `Pf` (W). Apply the same ×1000 conversion to
`Energy_Import` for `Mrc` (Wh) and `Energy_Export` for `Mrd` (Wh).
Set its power/flow direction to match positive grid import.
[Loxone Meter Bidirectional units and direction](https://www.loxone.com/enen/kb/meter-bidirectional/)

### 3.2 Create Analog Memory for Values

Add Analog Memory blocks for each measurement:

```txt
Power_Total → Analog Memory → "Grid_Import_kW"
Energy_Import → Analog Memory → "Grid_Import_kWh"
Voltage_L1 → Analog Memory → "Voltage_L1"
```

### 3.3 Add Monitoring Logic

Create monitoring logic for:

- **High grid import alerts**
- **Power quality monitoring**
- **Energy cost calculation**
- **Load balancing triggers**

## Step 4: Visualization and Controls

### 4.1 Energy Dashboard

Create a room in Loxone Config for energy monitoring:

1. **Add Room**: "Energy Monitoring"
2. **Add Controls**:
   - **State Display**: Current grid import
   - **Analog Display**: Real-time power values
   - **Info Box**: Daily/monthly energy totals
   - **Chart**: Grid import power history

### 4.2 Alerts and Notifications

Configure push notifications:

```txt
Power_Total > 5 kW → Push Message: "Grid import exceeds 5 kW"
Voltage_L1 < 220V → Push Message: "Low voltage on L1"
```

## Step 5: Advanced Automation

### 5.1 Load Shedding

Create automatic load shedding based on grid import and a separate solar power reading:

```txt
IF Power_Total > 4 kW AND Solar_Available < 1 kW
THEN
  Switch OFF non-essential loads
  Send notification
```

### 5.2 Solar Optimization

Optimize energy usage with solar production:

```txt
IF Solar_Production > Power_Consumption + 0.5 kW
THEN
  Start heat pump
  Start EV charging
```

### 5.3 Peak Demand Management

Prevent expensive peak demand charges:

```txt
IF 15min_Average_Power > Peak_Threshold
THEN
  Reduce loads by priority
  Delay non-critical operations
```

## Troubleshooting

### Common Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| No data received | Network connectivity | Check IP address and network |
| Timeout errors | Slow response | Check the connection and adjust the response timeout within 10–8000 ms |
| JSON parse errors | Wrong API endpoint | Verify `/api/v1/report` endpoint |
| HTTP 401 Unauthorized | Authentication required | Inspect `WWW-Authenticate`. For Basic, check the credentials. For Digest, the native input cannot authenticate. |

### Debug Steps

1. **Test API manually**: Use curl/browser to verify API response
2. **Check Loxone logs**: Monitor for HTTP request errors
3. **Verify JSON format**: Ensure response matches expected structure
4. **Network diagnostics**: Ping test between devices

### Error Monitoring

Add error handling in Loxone:

```txt
IF HTTP_Status ≠ 200
THEN
  Set error flag
  Send notification
  Mark readings stale and suspend grid-power triggers
```

## Performance Optimization

### Update Frequency

- **Real-time monitoring**: 30-60 seconds
- **Historical data**: 5-10 minutes
- **Billing purposes**: 15 minutes

### Network Optimization

- Use static IP for whatwatt Go
- Consider QoS settings for reliable communication
- Monitor network latency

## Example Automation Scenarios

### Scenario 1: Smart EV Charging

```txt
IF Solar_Production > House_Consumption + 2 kW
AND EV_Connected = TRUE
THEN
  Start EV charging at available solar power
```

### Scenario 2: Heat Pump Optimization

```txt
IF Time = 06:00 AND Forecast_Solar > 3 kW
THEN
  Pre-heat house using night tariff
  Prepare for solar heating
```

### Scenario 3: Battery Management

```txt
IF Grid_Power > 0 AND Battery_SOC < 20%
THEN
  Charge battery from grid (night tariff)
ELSE IF Solar_Excess > 1 kW
THEN
  Charge battery from solar
```

## Security Considerations

- **Network security**: Keep devices on private network
- **Authentication**: Keep the existing Web UI password enabled on protected devices.
- **Regular updates**: Keep firmware updated
- **Monitoring**: Log access attempts and unusual patterns

## Next Steps

- **Expand monitoring**: Add more whatwatt Go devices for detailed monitoring
- **Energy optimization**: Implement advanced load balancing algorithms
- **Cost tracking**: Integrate with utility billing data
- **Predictive control**: Use weather forecasts for heating/cooling optimization

## Support and Resources

- **Loxone Documentation**: Energy monitoring best practices
- **Community Forum**: Share automation ideas and troubleshooting
- **Professional Setup**: Consider Loxone Partner for complex installations
