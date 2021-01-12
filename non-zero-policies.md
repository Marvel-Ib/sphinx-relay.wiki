### publishing non-zero node policies to hub

Relay will include a `non_zero_policies` array in the ping to hub. Each item in the array is an object with:
```js
{
  chan_id: string,
  node: string, // "node1_policy" or "node2_policy"
  fee_base_msat: number
}
```