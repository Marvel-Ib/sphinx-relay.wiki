### multitenant relay

Apps will need to make some changes:
- HUB /api/v1/signup POST endpoint now return addition `pubkey` field (used as described on next item) and new `route_hint` key inside the invite object returned. 
- the PUT contacts/tokens route requires "pubkey" in body now (the pubkey got from HUB on signup endpoint)
- When creating INVITER contact record during signup, add `route_hint` as long as `nickname` and `pubkey` (all of them coming inside INVITE object on signup response)
- "self" contact no longer is guaranteed to have id=1. ALL places in apps where id=1 is checked need to be changed. `isOwner` needs to be used to find owner record

### route hints
- "route_hint" is a new field on createContact and updateContact route (new text field needs to be added on **PROFILE** view and **CONTACT DETAILS** view)
- "owner_route_hint" on joinTribe route (if it exists on tribe server)
- "route_hint" should be included in the query for GET /route

  - we will need to figure out a new "contact sharing" string that includes route hint (pubkey:hub_pubkey:chan_id)

### HUB needed changes
- on signup endpoint response add new "pubkey" key with the node pubkey value (invite.node.pubkey)