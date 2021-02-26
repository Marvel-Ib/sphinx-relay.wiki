### multitenant relay

Apps will need to make some changes:

- the PUT contacts/tokens route requires "pubkey" in body now
- "self" contact no longer is guaranteed to have id=1. ALL places in apps where id=1 is checked need to be changed (to find self using pubkey instead)

### route hints
- "route_hint" is a new field on createContact route
  - we will need to figure out a new "contact sharing" string that includes route hint (pubkey:hub_pubkey:chan_id)
- "owner_route_hint" on joinTribe route (if it exists on tribe server)
- "route_hint" should be included in the query for GET /route

### HUB needed changes
- on signup endpoint response add new "pubkey" key with the node pubkey value (invite.node.pubkey)