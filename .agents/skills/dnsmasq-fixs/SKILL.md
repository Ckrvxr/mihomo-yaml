---
name: dnsmasq-fixs
description: Maintain Source/Addition/DnsmasqFixs.yaml in mihomo-yaml so domains misclassified as CN by dnsmasq-china-list are proxied before GEOSITE,cn. Use when auditing or fixing DnsmasqFixs rules after upstream geosite changes.
---

# DnsmasqFixs Maintenance

Keep `Source/Addition/DnsmasqFixs.yaml` accurate so misclassified domains route to `🚀 PROXY` before `GEOSITE,cn`. All paths are relative to the mihomo-yaml repository root. Follow the six steps in order:

1. **Download rules**: Download the latest MetaCubeX `geosite.dat`, plus upstream `v2fly/domain-list-community` and `felixonmars/dnsmasq-china-list` (`accelerated-domains.china.conf`). Read the current `Source/Addition/DnsmasqFixs.yaml`, `Source/Override/STD.js`, and `Source/Override/PLUS.js` before editing.
2. **Compare rules**: Parse `geosite.dat` and compare `CN` against `GEOLOCATION-!CN` and `GFW`. List domains in both `CN` and `GEOLOCATION-!CN` or `GFW`, confirm each appears in dnsmasq-china-list, and record the matching rule type and source.
3. **Remove stale rules**: Remove active rules whose domains no longer conflict: absent from the `CN`/`!CN` overlap, no longer in dnsmasq-china-list, offline, or normally direct. Keep commented-out rules such as games unless asked otherwise. Do not touch unrelated rules or files.
4. **Add new rules**: Add every `CN` ∩ `GEOLOCATION-!CN` overlap and GFW overlap domain, grouped into one comment block per brand with an English comment and popular Chinese name, no blank lines, using `DOMAIN-SUFFIX` entries. Default proxy-needed domains to active rules; keep all overlaps in the file rather than omitting them.
5. **Comment unwanted rules**: Comment out rules that should stay direct—game-related domains and domestic vendors—as `# - DOMAIN-SUFFIX,...` instead of deleting them, so they fall back to `GEOSITE,cn,🏡 DIRECT` for better latency. Keep unknown/unclear domains active; keep the brand comment beside its commented rules.
6. **Final overall check**: Re-fetch latest datasets and audit steps 3–5: stale rules removed or justified, no policy-matching conflicts or GFW overlaps missing, all unwanted/game rules commented out. Verify no blank lines or duplicates with `yq`, keep `DnsmasqFixs` provider and `RULE-SET,DnsmasqFixs,🚀 PROXY` before `GEOSITE,cn` in `STD.js`/`PLUS.js`, update `README.md`, run `node --check`, never commit/push without permission.
