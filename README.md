# Maven repository of Velron Devs

The published files of [Applied Energistics 2 Community Edition](https://github.com/Velron-Devs/Applied-Energistics-2-CE) and [GuideME Community Edition](https://github.com/Velron-Devs/GuideME-Community-Edition), served by GitHub Pages at <https://velron-devs.github.io/Maven/>, which lists every version.

```groovy
repositories {
    maven {
        name = 'Velron Devs'
        url = 'https://velron-devs.github.io/Maven/'
        content { includeGroup 'io.github.velron-devs' }
    }
}
```

| Mod | Artifacts |
|---|---|
| Applied Energistics 2 Community Edition | `ae2-neoforge`, `ae2-fabric`, each also with `:api` |
| GuideME Community Edition | `guideme-neoforge`, `guideme-fabric`, `guideme-common` |

The version is `<mod_version>+mc<minecraft_version>`, such as `22.0.1+mc1.21.1`.

The release workflow of each mod adds its versions here, with the `MAVEN_TOKEN` secret of its repository. Never change or replace a version that is already here: publish a new one.
