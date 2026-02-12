## Daily Synchronization Procedure

To keep the Digital Twin updated and synchronized with the production IXP, three essential data sources must be regularly refreshed:

### Three Core Data Sources

1. **Peering List** - The current list of connected peers at the IXP
2. **Route Server Configuration** - The active BGP configuration running on the route server
3. **RIB Dump** - The current routing information base and route announcements

### Recommended Daily Synchronization Workflow

The following procedure should be executed once per day, typically during a maintenance window:

#### Step 1: Update Peering List

**Source:** IXP Manager API (or equivalent management system)

**Procedure:**
- Query your IXP Manager's peering export API endpoint
- Save the response to the Digital Twin resources directory as `peerings.json`
- Example: `curl -s https://your-ixp-manager.com/api/v4/peeringdb-export/ixf/config_peerings.json > <resources-dir>/peerings.json`
- This file represents the current state of all connected members

#### Step 2: Update Route Server Configuration

**Source:** Production Route Server or configuration management system

**Procedure:**
- Retrieve the active route server configuration from your production environment
- This could be obtained by:
  - Exporting directly from the route server daemon
  - Pulling from your configuration management backend (where production configs are maintained)
  - Fetching from configuration version control
- Save it to the Digital Twin resources directory (e.g., `bird.conf`, `openbgpd.conf`)
- Ensure the file matches your production route server software (BIRD, OpenBGPD, etc.)

#### Step 3: Update RIB Dump

**Source:** Production Route Server (live routing state)

**Procedure:**
- Connect to your production route server(s)
- Export the current RIB dump using the appropriate command for your route server software:
  - BIRD: `birdc show route all`
  - OpenBGPD: `bgpctl show rib`
- Capture the output and save to the Digital Twin resources directory
- For dual-stack setups, maintain separate dumps for IPv4 and IPv6 (e.g., `rsv4.dump`, `rsv6.dump`)

#### Step 4: Reload the Digital Twin

**Procedure:**
- Once all three data sources are updated in the resources directory, trigger a reload of the Digital Twin
- This can be done through:
  - The dedicated [reload.py](https://github.com/KatharaFramework/ixp-digital-twin/blob/main/reload.py) script in the digital twin repository.
  - The reload button in the Digital Twin Dashboard
- The reload ensures the Digital Twin's internal state reflects all updated information
