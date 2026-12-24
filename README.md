# ![Obtainium Icon](./assets/graphics/icon_small.png) Obtainium

Obtén actualizaciones de apps de Android directamente desde la fuente.

Obtainium te permite instalar y actualizar aplicaciones directamente desde sus páginas de versiones, y recibir notificaciones cuando se publiquen nuevas versiones disponibles.

Más información:
- [Wiki de Obtainium](https://wiki.obtainium.imranr.dev/) ([repositorio](https://github.com/ImranR98/Obtainium-Wiki))
- [Obtainium 101](https://www.youtube.com/watch?v=0MF_v2OBncw) - Vídeo tutorial
- [Cómo usar Obtainium: guía de principiante a avanzado](https://www.youtube.com/watch?v=BlzdK-L5wFg)

Otros enlaces:
- [Sitio web](https://obtainium.imranr.dev) ([repositorio](https://github.com/ImranR98/obtainium.imranr.dev))
- [apps.obtainium.imranr.dev](https://apps.obtainium.imranr.dev/) - Configuraciones de apps colaborativas ([repositorio](https://github.com/ImranR98/apps.obtainium.imranr.dev))
- ["Apps verificadas"](https://github.com/privacyguides/verified-apps-android) - Herramienta de verificación de apps (recomendada, se integra con Obtainium)
- [Side Of Burritos - Deberías usar esto en lugar de F-Droid | Cómo usar el RSS de apps](https://youtu.be/FFz57zNR_M0) - Motivación original de esta app

Fuentes de apps actualmente soportadas:
- Código abierto - General:
  - [GitHub](https://github.com/)
  - [GitLab](https://gitlab.com/)
  - [Forgejo](https://forgejo.org/) ([Codeberg](https://codeberg.org/))
  - [F-Droid](https://f-droid.org/)
  - Repositorios F-Droid de terceros
  - [IzzyOnDroid](https://android.izzysoft.de/)
  - [SourceHut](https://git.sr.ht/)
- Otras - General:
  - [APKPure](https://apkpure.net/)
  - [Aptoide](https://aptoide.com/)
  - [Uptodown](https://uptodown.com/)
  - [itch.io](https://itch.io/)
  - [Huawei AppGallery](https://appgallery.huawei.com/)
  - [Tencent App Store](https://sj.qq.com/)
  - [vivo App Store (CN)](https://h5.appstore.vivo.com.cn/)
  - [RuStore](https://rustore.ru/)
  - [Farsroid](https://www.farsroid.com)
  - [Samsung Galaxy Store](https://galaxystore.samsung.com/)
  - [LiteAPKs](https://liteapks.com/)
  - [APK4Free](https://apk4free.net/)
  - [CoolApk](https://coolapk.com/)
  - [SourceForge](https://sourceforge.net/)
  - Jenkins Jobs
  - [APKMirror](https://apkmirror.com/) *(Solo seguimiento)*
  - [RockMods](https://rockmods.net/) *(Solo seguimiento)*
- Otras - Específicas por app:
  - [Telegram App](https://telegram.org/)
  - [Neutron Code](https://neutroncode.com/)
- Enlace directo a APK
- "HTML" (alternativa): Cualquier URL que devuelva una página HTML con enlaces a archivos APK

## Encontrar configuraciones de apps

Puedes encontrar configuraciones de apps creadas por la comunidad en [apps.obtainium.imranr.dev](https://apps.obtainium.imranr.dev).

Si no encuentras la configuración de una app que quieres, puedes dejar una solicitud en la [página de issues](https://github.com/ImranR98/apps.obtainium.imranr.dev/issues).

O contribuye con algunas configuraciones al sitio web creando un PR en [este repositorio](https://github.com/ImranR98/apps.obtainium.imranr.dev).

## Instalación

[<img src="https://github.com/machiav3lli/oandbackupx/blob/034b226cea5c1b30eb4f6a6f313e4dadcbb0ece4/badge_github.png"
    alt="Consíguelo en GitHub"
    height="80">](https://github.com/ImranR98/Obtainium/releases)
[<img src="https://gitlab.com/IzzyOnDroid/repo/-/raw/master/assets/IzzyOnDroid.png"
     alt="Consíguelo en IzzyOnDroid"
     height="80">](https://apt.izzysoft.de/fdroid/index/apk/dev.imranr.obtainium)
[<img src="https://fdroid.gitlab.io/artwork/badge/get-it-on.png"
    alt="Consíguelo en F-Droid"
    height="80">](https://f-droid.org/packages/dev.imranr.obtainium.fdroid/)

### Google TV o Fire TV

Usa la app `Downloader` con el código 4982362.

### Información de verificación

- ID del paquete: `dev.imranr.obtainium`
- Hash SHA-256 del certificado de firma:
  ```text
  B3:53:60:1F:6A:1D:5F:D6:60:3A:E2:F5:0B:E8:0C:F3:01:36:7B:86:B6:AB:8B:1F:66:24:3D:A9:6C:D5:73:62
  ```
  - Nota: La firma anterior también es válida para la versión F-Droid de Obtainium, gracias a las [compilaciones reproducibles](https://f-droid.org/docs/Reproducible_Builds/).
- Clave pública PGP (para verificar los hashes de los APK): [pgp-public-key.asc](pgp-public-key.asc)
  - Huella: `8E27 EC48 A4FE 21C7 1055 E2E3 C4EB 2B69 C138 EBEA`
  - También disponible en [GitHub](https://github.com/ImranR98.gpg) y [keyserver.ubuntu.com](https://keyserver.ubuntu.com/pks/lookup?op=get&search=0x8e27ec48a4fe21c71055e2e3c4eb2b69c138ebea)

## Contribuir / Desarrollar

Consulta la documentación pertinente, [sobre contribuciones](docs/CONTRIBUTING.md) y [la guía del desarrollador](docs/DEVELOPER_GUIDE.md) (descripción de la arquitectura).

## Limitaciones
- En algunas fuentes, los datos se obtienen mediante web scraping y pueden dejar de funcionar fácilmente debido a cambios en el diseño del sitio web. En esos casos, puede que no haya métodos más fiables disponibles.

## Capturas de pantalla

| <img src="./assets/screenshots/1.apps.png" alt="Página de Apps" /> | <img src="./assets/screenshots/2.dark_theme.png" alt="Tema oscuro" /> | <img src="./assets/screenshots/3.material_you.png" alt="Material You" /> |
| ------------------------------------------------------ | ----------------------------------------------------------------------- | -------------------------------------------------------------------- |
| <img src="./assets/screenshots/4.app.png" alt="Página de App" /> | <img src="./assets/screenshots/5.app_opts.png" alt="Opciones de App" /> | <img src="./assets/screenshots/6.app_webview.png" alt="Web View de App" /> |
