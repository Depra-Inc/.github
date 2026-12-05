## Depra

Indie team making first-person shooters.

[![BLEEDING](bleeding.jpg)](https://store.steampowered.com/app/3844800/Bleeding/?utm_source=smm&utm_campaign=github&utm_medium=info&utm_content=22092025)

**BLEEDING** is a hyperaggressive dieselpunk first-person shooter about a blue-collar worker with a combat prosthetic anvil.

[Wishlist on Steam](https://store.steampowered.com/app/3844800/Bleeding/?utm_source=smm&utm_campaign=github&utm_medium=info&utm_content=22092025) · [Website](https://bleeding.depra.org/) · [Discord](https://discord.gg/ACMYzwMdvv)

### Open source

We publish the Unity packages we build for our games. A few to start with:

| Package | What it does |
|---|---|
| [Ecs.Hybrid](https://github.com/Depra-Inc/Ecs.Hybrid) | Converts GameObjects to entities for Depra.Ecs |
| [Assets.Unity](https://github.com/Depra-Inc/Assets.Unity) | Loads Unity assets in several ways through one interface |
| [Serialization](https://github.com/Depra-Inc/Serialization) | Serialization interface with ready-made serializers and extension points |
| [Stateful](https://github.com/Depra-Inc/Stateful) | A simple finite state machine |
| [Spine.FMOD](https://github.com/Depra-Inc/Spine.FMOD) | FMOD integration for Spine |
| [SerializeReference.Extensions](https://github.com/Depra-Inc/SerializeReference.Extensions) | Type picker for `[SerializeReference]` fields in the inspector |

Unity packages (`com.depra.*`) are published to our registry. Add it to `Packages/manifest.json`:

```json
"scopedRegistries": [
  {
    "name": "Depra",
    "url": "https://depra.org/npm",
    "scopes": ["com.depra"]
  }
]
```

### Links

[YouTube](https://www.youtube.com/channel/UCC3Rek2fu6GR6bePOytcaaQ) · [Unity Asset Store](https://assetstore.unity.com/publishers/90645) · [X](https://x.com/deprateam) · [Bluesky](https://bsky.app/profile/deprateam.bsky.social) · [LinkedIn](https://www.linkedin.com/company/deprateam) · [Telegram](https://t.me/deprateam) · [VK](https://vk.com/deprateam) · [DTF](https://dtf.ru/id2493486)
