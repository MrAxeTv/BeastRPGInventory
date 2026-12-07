# Commands and configuration

Use `/rpginventory`, `/rpginv`, or `/brpg`. Existing `/mmoinventory`, `/mmoinv`, and `/bmmo` aliases remain available.

| Command | Permission |
| --- | --- |
| `/rpginventory`, `/rpginventory texture` | `beastrpginventory.open` |
| Equipment editing | `beastrpginventory.equip` |
| `/rpginventory reload` | `beastrpginventory.admin.reload` |
| `/rpginventory animations status`, `/rpginventory animations reload` | `beastrpginventory.admin.reload` |
| `/rpginventory example <id>` | `beastrpginventory.admin.examples` |
| `/rpginventory arms <modeled or original or legacy or toggle or status>` | `beastrpginventory.admin.arms` |
| `/rpginventory debug <on or off or toggle>` | `beastrpginventory.admin.debug` |

The open and equip permissions default to players. Admin permission nodes default to operators.

Edit `config.yml` for equipment, layout, portrait, and feature switches. Change messages in `Lang/en-US.yml`. Set `Menu.EquipmentEditing.Enabled: false` for a read-only equipment view. An invalid reload keeps the last valid configuration.

Layout 7 is the bundled default. Recognized unmodified stock layouts from 1 through 6 migrate with a configuration backup. Custom layouts keep their positions and must be aligned with their own pack artwork. Test changes with the paired pack, a real accessory swap, and enough free return cells.

If a preview or pack fails, include server and client versions, BeastLib and plugin versions, pack mode, and the affected layout. [Beast Community Discord](https://discord.com/invite/a2pdAsPS7G)
