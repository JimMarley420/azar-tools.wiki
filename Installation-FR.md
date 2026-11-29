## Hôte sur Chrome ou Edge

1. Téléchargez le ZIP de l’extension depuis la [page de téléchargement](https://jimmarley420.github.io/azar-tools/fr/#downloads).
2. Décompressez-le dans un dossier permanent. Ouvrez `chrome://extensions` ou `edge://extensions`, activez le mode développeur et utilisez **Charger l’extension non empaquetée** pour sélectionner le dossier contenant `manifest.json`.
3. Ouvrez [Azar](https://azarlive.com/), puis l’extension, et choisissez **Ouvrir la session**. Gardez l’espace de session et l’onglet Azar sélectionné ouverts.

Le même ZIP convient quelle que soit l’architecture de Windows chez l’invité.

## Invité sur Windows

Vérifiez le **Type du système** dans **Paramètres → Système → Informations système**. Choisissez le fichier correspondant sur la [page de téléchargement](https://jimmarley420.github.io/azar-tools/fr/#downloads). Les préversions sont disponibles dans les [versions GitHub](https://github.com/JimMarley420/azar-tools/releases).

| Type de système Windows | Runtime .NET | Installateur |
| --- | --- | --- |
| Intel ou AMD 64 bits | `win-x64` | `AzarRemote-<version>-Setup.exe` |
| Windows 32 bits | `win-x86` | `AzarRemote-<version>-Setup_x86.exe` |
| Windows ARM64 | `win-arm64` | `AzarRemote-<version>-Setup_arm64.exe` |

L’installateur exige au minimum la build Windows 17763. Utilisez une version et une édition de Windows prises en charge par [.NET 10](https://learn.microsoft.com/fr-fr/dotnet/core/install/windows#supported-versions). Windows 11 existe [uniquement en 64 bits](https://support.microsoft.com/en-gb/windows/experience/compatibility/32-bit-and-64-bit-windows-frequently-asked-questions). Une application x86 peut s’exécuter via WOW64 sur Windows x64 et par émulation sur Windows ARM64. Windows 11 sur ARM émule aussi x64. Windows 10 sur ARM émule uniquement x86. Privilégiez l’installateur natif de votre système. [Guide Microsoft sur l’émulation](https://learn.microsoft.com/fr-fr/windows/arm/apps-on-arm-x86-emulation)

Le runtime .NET est inclus. Le site affiche les architectures disponibles dans la version stable actuelle. Certaines versions antérieures proposent uniquement x64.

Exécutez l’installateur, ouvrez Azar Remote et collez l’invitation de l’hôte. Une installation x64 existante se met à jour sur place. Pour changer d’architecture, désinstallez d’abord l’application depuis **Applications installées**, puis lancez l’autre installateur. Vos préférences et l’historique protégé des mises à jour sont conservés.

[Sessions](Sessions-FR) · [Mises à jour](Mises-a-jour-FR) · [English](Installation)
