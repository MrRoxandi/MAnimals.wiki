# Permissions

`true` means everyone by default, `op` means operators and `false` requires an explicit grant. The command gate and rights on a particular animal are separate. Check [ownership](Ownership) and [region flags](WorldGuard) as well.

For a content reviewer start with `manimals.admin.validate` and `manimals.admin.preview`. Add `manimals.admin.inspect` for live inspection. Keep `reload` separate. `behavior` also permits state changes and event injection; it is not read-only.

| Node | Default | Scope or inherited nodes |
|---|---|---|
| `manimals.animals` | `true` | List and manage your own animals with /animals  |
| `manimals.ownership.bypass` | `op` | Use animals that belong to other players  |
| `manimals.breed` | `op` | Use the configured reproduction selector and castration item  |
| `manimals.vet` | `false` | See exact animal diagnoses and get the configured veterinary treatment bonus  |
| `manimals.profession.groom` | `false` | Profession: groom  |
| `manimals.profession.vet` | `false` | Profession: vet `manimals.vet` |
| `manimals.profession.breeder` | `false` | Profession: breeder  |
| `manimals.profession.smith` | `false` | Profession: smith  |
| `manimals.profession.saddler` | `false` | Profession: saddler  |
| `manimals.profession.butcher` | `false` | Profession: butcher  |
| `manimals.profession.leatherworker` | `false` | Profession: leatherworker  |
| `manimals.profession.trainer` | `false` | Profession: trainer  |
| `manimals.admin` | `op` | Use every MAnimals command `manimals.admin.*` |
| `manimals.admin.*` | `op` | Use every MAnimals command through the wildcard `manimals.admin.reload` `manimals.admin.validate` `manimals.admin.cosmetic` `manimals.admin.pack` `manimals.admin.spawn` `manimals.admin.inspect` `manimals.admin.debug` `manimals.admin.behavior` `manimals.admin.time` `manimals.admin.schema` `manimals.admin.docs` `manimals.admin.new` `manimals.admin.lang` `manimals.admin.preview` |
| `manimals.admin.schema` | `op` | Export the content schemas  |
| `manimals.admin.docs` | `op` | Export the DSL reference  |
| `manimals.admin.new` | `op` | Create species files from templates  |
| `manimals.admin.lang` | `op` | Extract literal names into language files  |
| `manimals.admin.preview` | `op` | Preview pending species  |
| `manimals.admin.reload` | `op` | Reload the content  |
| `manimals.admin.cosmetic` | `op` | See [cosmetic tuning](Cosmetics)  |
| `manimals.admin.pack` | `op` | Inspect, enable and disable content packs  |
| `manimals.admin.validate` | `op` | Validate the content  |
| `manimals.admin.spawn` | `op` | Spawn an animal  |
| `manimals.admin.inspect` | `op` | Inspect an animal  |
| `manimals.admin.debug` | `op` | Debug the animals  |
| `manimals.admin.behavior` | `op` | Inspect and change a behavior  |
| `manimals.admin.time` | `op` | Change the game clock scale  |
| `manimals.card.state` | `true` | See the state tab of the animal card  |
| `manimals.card.breeder` | `false` | See exact genes without using a spyglass  |

---

[← Commands](Commands) · [Home](Home) · [Integrations →](Integrations)
