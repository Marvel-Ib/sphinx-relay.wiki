You need a channel in order to send messages on the Sphinx network! We suggest a zero-fee channel to one of our routing hubs:

```
lncli connect SPHINX_HUB_PUBKEY@54.159.193.149:9735

lncli openchannel SPHINX_HUB_PUBKEY --local_amt=*** --push_amt=*** --sat_per_byte=***
```

```
lncli updatechanpolicy --base_fee_msat=0 --fee_rate=0.000001 --time_lock_delta=40 --chan_point=***        
```

Or of course you can use RTL or Thunderhub UI