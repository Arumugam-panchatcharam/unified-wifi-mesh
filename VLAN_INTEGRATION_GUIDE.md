# VLAN Integration Guide: OneWiFi Agent → rdk-wifi-hal
## Traffic Separation Feature - Complete Code Flow

**Branch**: `/feature/traffic-separation/main`  
**Purpose**: Document the complete integration path for SSID-to-VLAN mapping from configuration receipt to hardware layer VLAN interface creation.

---

## Quick Overview

```
OneWiFi Event (SSID + VID)
    ↓
em_agent_t::handle_onewifi_private_cb()
    ↓
dm_easy_mesh_agent_t::analyze_onewifi_vap_cb()
    ↓ (Decode & Extract VLAN ID)
    ↓
em_cmd_ow_cb_t Command Object
    ↓
em_orch_agent_t::submit_commands()
    ↓
handle_500ms_tick() → Process Queue
    ↓
cmd->execute() (Passes VLAN ID back to OneWiFi)
    ↓
rdk-wifi-hal: create_vap(ssid, vlan_id)
    ↓
Hardware: Create VLAN interface + Bridge
```

---

## Key Code Sections

### Entry Point
**File**: `src/agent/em_agent.cpp` ~ Line 100
```cpp
void em_agent_t::handle_onewifi_private_cb(em_bus_event_t *evt)
{
    num = m_data_model.analyze_onewifi_vap_cb(evt, pcmd);
    m_orch->submit_commands(pcmd, num);
}
```

### Data Model Analysis
**File**: `src/agent/dm_easy_mesh_agent.cpp` ~ Line 395
```cpp
int dm_easy_mesh_agent_t::analyze_onewifi_vap_cb(em_bus_event_t *evt, em_cmd_t *pcmd[])
{
    // Key: Decode JSON and extract VLAN ID
    webconfig_easymesh_decode(&config, (char *)evt->u.raw_buff, &ext, &type);
    
    // VLAN is stored here:
    dm.get_bss(0)->get_bss_info()->vid = 100;
    
    pcmd[num] = new em_cmd_ow_cb_t(evt->params, dm);
}
```

### Command Execution
**File**: `src/agent/em_agent.cpp` ~ Line 1300
```cpp
void em_agent_t::handle_500ms_tick()
{
    m_orch->handle_timeout();  // Processes queued commands
}
```

### VLAN Data Structure
**File**: `inc/dm_easy_mesh.h` (Core BSS Info)
```cpp
em_bss_info_t {
    char ssid[32];
    unsigned short vid;        // ← VLAN ID (0-4094)
    em_auth_type_t auth_type;
    mac_address_t ruid;        // Radio ID
};
```

---

## VLAN Flow Checklist

- [ ] OneWiFi sends `em_bus_event_type_onewifi_private_cb` with JSON containing VLAN
- [ ] `webconfig_easymesh_decode()` parses JSON into `dm` data model
- [ ] `dm.get_bss(0)->get_bss_info()->vid` contains VLAN ID (e.g., 100)
- [ ] `em_cmd_ow_cb_t` command created with data model
- [ ] Command queued via `submit_commands()`
- [ ] On 500ms tick: `handle_500ms_tick()` → `m_orch->handle_timeout()`
- [ ] Command executed: `cmd->execute()` extracts VLAN and sends to OneWiFi
- [ ] OneWiFi calls `rdk-wifi-hal::create_vap(ssid, vlan_id)`
- [ ] Hardware creates VLAN interface: `ip link add eth0.100 type vlan id 100`
- [ ] Traffic tagged with VLAN 100

---

## Integration with dm_ssid_2_vid_map_t

Your VLAN mapping persistence layer coordinates as follows:

```cpp
// After VAP creation (in execute()):
dm_ssid_2_vid_map_t vlan_map;
vlan_map.set_config(db_client, 
    [{"SSID": "GuestNetwork", "VID": 100}],
    device_mac);

// Stores in SSIDtoVIDMapping table
// Row: ID="GuestNetwork@AA:BB:CC:DD:EE:FF", SSID="GuestNetwork", VID=100
```

---

## Debugging

**Enable VLAN tracing**:
```cpp
// In analyze_onewifi_vap_cb()
em_printfout("VLAN ID extracted: %u", dm.get_bss(0)->get_bss_info()->vid);
```

**Verify JSON encoding**:
```cpp
// In cmd->execute()
em_printfout("Sending to OneWiFi: %s", encoded_json);
```

**Check hardware**:
```bash
ip link show | grep -E "eth0\.|vlan"
brctl show
```

---

**See `integration_flow_vlan_ssid_to_rid.md` for complete 800+ line detailed analysis with sequence diagrams and troubleshooting guide.**
