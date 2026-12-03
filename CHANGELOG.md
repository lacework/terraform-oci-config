# v0.8.0

## Features
* feat(RAIN-98498): grant inspect on capture filters (#38) (eharrisLacework)([d1e0fc2](https://github.com/lacework/terraform-oci-config/commit/d1e0fc2f402efa159a8f2a2ce5ab12260384a4c3))
## Other Changes
* ci: version bump to v0.7.1-dev (Lacework)([ba63e50](https://github.com/lacework/terraform-oci-config/commit/ba63e50b9ca9f9aeef2843a4444baa842af48952))
---
# v0.7.0

## Features
* feat(RAIN-98526): grant read on tag namespaces (#36) (eharrisLacework)([b442626](https://github.com/lacework/terraform-oci-config/commit/b442626ea091dec559ada89b47405e9b705839a3))
## Other Changes
* ci: version bump to v0.6.1-dev (Lacework)([4ea3658](https://github.com/lacework/terraform-oci-config/commit/4ea3658e3476572557ba93283b243e1048b8fd41))
---
# v0.6.0

## Features
* feat(RAIN-97755): grant file systems (#33) (Ryan Nicholson)([28cfb02](https://github.com/lacework/terraform-oci-config/commit/28cfb021c7a4b09fef637c6e361256b47bf5d47e))
* feat(RAIN-97986): grant authentication policies (#34) (Ryan Nicholson)([6987393](https://github.com/lacework/terraform-oci-config/commit/69873939b4df5c0ef93c74e1448a039b0e6ddb94))
* feat(RAIN-97757): grant vaults and keys (#29) (Ryan Nicholson)([edd7f5f](https://github.com/lacework/terraform-oci-config/commit/edd7f5fd2d221ca2a8a10b15905c664edbfc6bc8))
## Other Changes
* ci: version bump to v0.5.2-dev (Lacework)([21e23af](https://github.com/lacework/terraform-oci-config/commit/21e23afc9efa3e2b046c04c5622c73d313efa6dd))
---
# v0.5.1

## Bug Fixes
* fix(CAD-2404): raise wait_time default to 180s for OCI API key propagation (#31) (Lokesh Vadlamudi)([2d263c4](https://github.com/lacework/terraform-oci-config/commit/2d263c40cab83d59fb6558d4fd7d4f1c05c16e42))
## Other Changes
* ci: version bump to v0.5.1-dev (Lacework)([0218fea](https://github.com/lacework/terraform-oci-config/commit/0218fea3cd86f5d4c4a210ef6db79bc2745e054a))
---
# v0.5.0

## Features
* feat(RAIN-97751): grant log groups (#28) (Ryan Nicholson)([55c6fda](https://github.com/lacework/terraform-oci-config/commit/55c6fda3420026dcca39f0547a0d42c910ff9367))
* feat(RAIN-97750): grant events rules and notification topics and subscriptions (#27) (Ryan Nicholson)([543b6cd](https://github.com/lacework/terraform-oci-config/commit/543b6cd75602438b3a82dc78247c9126289c052b))
## Other Changes
* ci: version bump to v0.4.1-dev (Lacework)([941e2ef](https://github.com/lacework/terraform-oci-config/commit/941e2ef3a645301e7d1332095b4be4ccdeb10a7b))
---
# v0.4.0

## Features
* feat(RAIN-97752): grant inspect on cloud-guard-config (#22) (Ryan Nicholson)([92805b3](https://github.com/lacework/terraform-oci-config/commit/92805b3446564fa4dfc9a55fd677465bececd299))
## Bug Fixes
* fix: replace removed git whatchanged in verify_release (#25) (Lokesh Vadlamudi)([80ab3fc](https://github.com/lacework/terraform-oci-config/commit/80ab3fcd48225870f293687edad35cdb51afd672))
## Other Changes
* chore: transfer code ownership to eng-customer-administration (#23) (Lokesh Vadlamudi)([127cb59](https://github.com/lacework/terraform-oci-config/commit/127cb59fee6ff88b1b5c9a1f947e1b73ecd47c46))
* ci: version bump to v0.3.4-dev (Lacework)([2c1226e](https://github.com/lacework/terraform-oci-config/commit/2c1226ed3e23554ab3e8b53d657b28138d2043c1))
---
# v0.3.3

## Other Changes
* chore(GROW-2952): add codeowners (#19) (Matt Cadorette)([a884362](https://github.com/lacework/terraform-oci-config/commit/a884362079a74d407bacc1fce5d8e1032df819d1))
* ci: migrate from codefresh to github actions (#18) (Timothy MacDonald)([be3c9c5](https://github.com/lacework/terraform-oci-config/commit/be3c9c5d7801cc5f57396e59fcac99b25fcc52dd))
* ci: version bump to v0.3.3-dev (Lacework)([f8c6bab](https://github.com/lacework/terraform-oci-config/commit/f8c6bab3b3dd665d763ab4292fba426cb38bb36c))
---
# v0.3.2

## Other Changes
* chore: set local var module name (#16) (Darren)([347d60b](https://github.com/lacework/terraform-oci-config/commit/347d60b7117b5eae27a8ac18f5ff7bcd46b9dbee))
* ci: version bump to v0.3.2-dev (Lacework)([a0c7633](https://github.com/lacework/terraform-oci-config/commit/a0c763387af7554233118ef4430da8d6a35db397))
---
# v0.3.1

## Other Changes
* chore: add lacework_metric_module datasource (#14) (Darren)([6964f07](https://github.com/lacework/terraform-oci-config/commit/6964f07ae35fa124e98ae4932808631f8c441eb7))
* ci: version bump to v0.3.1-dev (Lacework)([601e7b4](https://github.com/lacework/terraform-oci-config/commit/601e7b4b449d5bbce8164aabf7580642179aa647))
---
# v0.3.0

## Features
* feat(SPM-1806): add random string to resources to avoid collissions (#12) (Kolbeinn)([4986a10](https://github.com/lacework/terraform-oci-config/commit/4986a109c16dc081c84843be0817ffccabed524b))
## Documentation Updates
* docs(readme): add terraform docs automation  (#11) (Timothy MacDonald)([dab8533](https://github.com/lacework/terraform-oci-config/commit/dab8533257b0d0f9661c6b52fe274eb6b8740835))
* docs: add a note about OCI eventual consistency issues (#9) (Kolbeinn)([db545e2](https://github.com/lacework/terraform-oci-config/commit/db545e2f070c47f7ec8e1c9f18fe0ae544dbcaa3))
## Other Changes
* ci: version bump to v0.2.2-dev (Lacework)([33d5213](https://github.com/lacework/terraform-oci-config/commit/33d52135ce232829075c17024493b48989a3f4d6))
---
# v0.2.1

## Bug Fixes
* fix: Add wait before lacework integration creation (#6) (Ross)([cd6b429](https://github.com/lacework/terraform-oci-config/commit/cd6b4297253eaa4adca1f7b03ef2ef330759cdea))
* fix: align default example README and example (#5) (Irwin Kennedy)([a5e1d9f](https://github.com/lacework/terraform-oci-config/commit/a5e1d9f5951f5bd04024ebda89d3b2536681ca31))
* fix: update tf policy statements to include new coverage (#7) (Zhiming Xu)([f5539ec](https://github.com/lacework/terraform-oci-config/commit/f5539ec2808acf99a120267a9bdbe57a5d05a899))
## Other Changes
* ci: version bump to v0.2.1-dev (Lacework)([5e7d5e5](https://github.com/lacework/terraform-oci-config/commit/5e7d5e5b9e0af10c540b846423ff9b139e3d8c96))
---
# v0.2.0

## Features
* feat: add module logic (#3) (Kolbeinn)([351fa32](https://github.com/lacework/terraform-oci-config/commit/351fa322f9bd0e91550b01a846eef215e49b037f))
## Other Changes
* chore: apply Terraform module scaffolding (#1) (Kolbeinn)([d529e38](https://github.com/lacework/terraform-oci-config/commit/d529e384a0e54e833109aeb6e6df9865e836fa5d))
---
