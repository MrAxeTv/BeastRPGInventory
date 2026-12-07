# Portraits and resource packs

| Minecraft Java client | Matching base ZIP | Visual scope |
| --- | --- | --- |
| 1.20.2 | File ending in `-resource-pack.zip` | Slate-and-gold menu art and enlarged-head portrait. |
| 26.2 | File ending in `-resource-pack-26.2.zip` | Modern layered portrait with supported equipment and animation. Modeled arms need a compatible runtime and session setup. |

Use the full ZIP paired with your plugin version. Place a manual ZIP in the client's `resourcepacks` directory and enable it in **Options → Resource Packs**. Shared shader, item, or font changes from other packs can affect the result. Test your actual pack stack.

Supported 26.2 setups can offer a server-hosted session pack. Remote players must be able to reach its hosting address and accept the offer. Use the plain menu to check the plugin independently when textured resources are missing. Gray panes are expected in the plain view.

The modern portrait controls change size, open the animation picker, or rotate the view. Portraits use supported cosmetic, hand, and armor layers. A compatible pack and runtime are necessary for the layered view and modeled arms. For updates, reselect the new matching manual ZIP or reconnect to accept the current session pack.

For owners creating cosmetics or portrait animations, the separate Beast Animation Studio tool supports a compatible exported animation library. Match the library's base pack and original artwork to your installed plugin release, and retain your authoring project when updating.
