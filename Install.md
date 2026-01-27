If you are upgrading from Kenshi Extension Plugin version 0.8 or earlier, follow these steps.
- [How to upgrade](#how-to-upgrade)

# How to install

Install using the following steps:
1. [Install RE_Kenshi](#install-re_kenshi)
1. [Install Kenshi Extension Plugin](#install-kenshi-extension-plugin)
1. [Enable the KenshiExtensionPlugin in the game launcher](#launch-kenshi)

## Install RE_Kenshi

Install version 0.3.0 or later. Please follow the installer's instructions to complete the installation.

The RE_Kenshi installer can be downloaded from [Nexus Mods](https://www.nexusmods.com/kenshi/mods/847?tab=files) or [GitHub](https://github.com/BFrizzleFoShizzle/RE_Kenshi/releases).

## Install Kenshi Extension Plugin

Download from either [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3638161797), [Nexus Mods](https://www.nexusmods.com/kenshi/mods/1641?tab=files), or [GitHub](https://github.com/Lucius64/KenshiExtensionPlugin/releases).

### For Steam Workshop

Installation is complete simply by subscribing.

### For Nexus Mods or GitHub

1. Extract the downloaded ZIP file.

   The folders and files are as follows:
   <pre>
   KenshiExtensionPlugin
   ├── plugin
   │   ├── locale
   │   └── KenshiExtensionPlugin.dll
   ├── _KenshiExtensionPlugin.img
   ├── _KenshiExtensionPlugin.info
   ├── fcs.def
   ├── KenshiExtensionPlugin.mod
   └── RE_Kenshi.json
   </pre>

1. Open mods folder located in the Kenshi installation folder using File Explorer or similar software.

   #### How to locate the installation folder

   - GOG
   
     ![](./images/KEP_show_install_folder_gog.png)

   - Steam

     ![](./images/KEP_show_install_folder_steam1.png)
     ![](./images/KEP_show_install_folder_steam2.png)

1. Place the extracted KenshiExtensionPlugin folder into the mods folder.

   ![](./images/KEP_install1.png)

## Launch Kenshi

Please launch it from RE_Kenshi.exe. When executed as expected, the Kenshi version will be 1.0.65.

Just like any other Kenshi mod, locate the KenshiExtensionPlugin in the Mods tab and check the box.

![](./images/KEP_install2.png)

# How to upgrade

If you have Kenshi Extension Plugin version 0.8 or earlier installed, you must uninstall it first.

Uninstall using the following steps
1. [Disable Plugin_KenshiExtension](#disable-plugin_kenshiextension)
1. [Delete Plugin_KenshiExtension folder](#delete-plugin_kenshiextension-folder)

Once the uninstallation is complete, please install RE_Kenshi and Kenshi Extension Plugin by referring to the steps above.

## Disable Plugin_KenshiExtension

1. Open Plugins_x64.cfg file located in the Kenshi installation folder using an application such as Notepad.

   [How to locate the installation folder is here.](#how-to-locate-the-installation-folder)

   ![](./images/KEP_upgrade1.png)
   ![](./images/KEP_upgrade2.png)

1. Delete Plugin=Plugin_KenshiExtension/Plugin_KenshiExtension from Plugins_x64.cfg.

   ![](./images/KEP_upgrade3.png)

## Delete Plugin_KenshiExtension folder

Delete Plugin_KenshiExtension folder located in the Kenshi installation directory.

![](./images/KEP_upgrade4.png)
