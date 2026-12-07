# Getting started

## Requirements

Install [BeastLib](https://modrinth.com/plugin/beastlib) 1.6.32 or newer and BeastRPGInventory in the server's `plugins` directory. The API baseline is Spigot 1.20.2. Use your server's required Java runtime. Java 1.20.2 and Java 26.2 have separate client packs. Layered portraits, modeled arms, and equipment component features have additional runtime and pack requirements.

## First use

1. Start the server and review `plugins/BeastRPGInventory/config.yml`.
2. Run `/rpginventory` to open the plain menu. Run `/rpginventory texture` to choose the textured menu.
3. Use a matching [resource pack](portraits-and-packs.md) for the artwork. Accept the server's RPG pack offer if your server uses supported session delivery.
4. With the default recipe-book shortcut enabled, press **E** and click the recipe-book toggle with an empty cursor and crafting grid to open the textured menu.
5. To try the bundled accessories and containers, ask an operator to run `/rpginventory example equipment_testkit` in their own test session. Leave nine empty native storage cells first.

The plugin keeps the vanilla personal inventory screen. Its textured RPG menu uses existing chest inventory hitboxes under the artwork.
