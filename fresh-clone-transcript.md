# Fresh-clone reproduction transcript

Method: the pack was copied to a clean directory (`/tmp/fresh-pack`,
no `.git`, no caches) and the commands below were run there with
Python 3.12 (standard library only). The inventory re-extraction step
additionally reads a postfiatd checkout at the pinned commit
`0085a1ff885d6a446369cf73a4430f75af22be55`; CI performs the same steps
from a fresh clone of `https://github.com/postfiatorg/postfiatd.git`.

```sh
cp -r <pack> /tmp/fresh-pack
cd /tmp/fresh-pack
python3 scripts/run_checks.py > /tmp/fresh-checks.log; echo exit=$?
# exit=0
diff outputs/checks.log /tmp/fresh-checks.log; echo exit=$?
# exit=0  (byte-identical)
tail -1 /tmp/fresh-checks.log
# SUMMARY pass=79 fail=0 untestable=4
python3 scripts/inventory.py <postfiatd-at-0085a1f> /tmp/fresh-inventory.json > /tmp/fresh-inventory.log; echo exit=$?
# exit=0
head -1 /tmp/fresh-inventory.log
# rpc_commands=74 rpc_admin=23 peer_message_types=21 peer_messages=28 grpc_methods=4 config_ports=5 error_codes=71 limits=11 resource_charges=16 gating_sites=15/15
diff outputs/inventory.json /tmp/fresh-inventory.json; echo exit=$?
# exit=0  (byte-identical)
diff outputs/inventory.log /tmp/fresh-inventory.log; echo exit=$?
# exit=0  (byte-identical)
python3 scripts/verify_digests.py; echo exit=$?
# exit=0  (all SHA256SUMS entries OK; PRIMARY_DIGEST printed in full)
sha256sum outputs/checks.log outputs/inventory.json outputs/inventory.log
```

SHA-256 of the committed evidence outputs (full 64-char hex):

```
1bee6ed4f21f201144f6f919b4f988f7c1991640cd34c3758fc1e5946a97fea2  outputs/checks.log
cdd538c035abdea550ac0f9c271eb1a5ce6bcbd9b84bfc5ae899daaf92bce723  outputs/inventory.json
8c7202b3c5f2010c513fbc7a035c26672d1298624ad00982c01becf9a5499f11  outputs/inventory.log
```

Primary digest definition: SHA-256 of the `SHA256SUMS` file itself,
recorded in `manifest.json` and printed by
`python3 scripts/verify_digests.py`. It is deliberately not embedded
in this transcript, since this file is itself covered by `SHA256SUMS`.
