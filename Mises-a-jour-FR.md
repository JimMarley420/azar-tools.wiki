## Windows

Azar Remote recherche les mises à jour stables au démarrage. Utilisez **À propos → Rechercher des mises à jour** pour lancer une recherche manuelle. La confirmation indique la version, les notes de version et la politique de mise à jour. Après votre accord, l’application affiche la progression dans **À propos**, vérifie l’installateur, ouvre l’assistant habituel et se ferme. Suivez l’assistant puis rouvrez Azar Remote. Vous pouvez annuler le téléchargement avant le lancement de l’assistant.

L’application choisit l’installateur correspondant au processus en cours. Une application x86 sur Windows x64 reçoit la version x86, et une application x64 émulée sur ARM64 reçoit la version x64. Si les fichiers correspondants manquent, sont invalides ou ont expiré, l’application signale le problème et attend une mise à jour vérifiable. Elle ne télécharge pas une autre architecture à la place.

| Mise à jour stable | Options |
| --- | --- |
| Facultative | Installer, reporter ou ignorer cette version. Ignorer masque le rappel au démarrage pour cette version. |
| Recommandée | Installer ou demander un rappel après 24 heures. La recherche manuelle reste disponible. |
| Obligatoire | Si la version minimale stable enregistrée dépasse la version installée, la connexion aux sessions est bloquée jusqu’à la mise à jour. |

Activez les préversions dans **À propos** avant une recherche manuelle. La recherche inclut la préversion la plus récente si elle est plus récente que la version stable. Au démarrage, la recherche reste sur le canal stable. Revenir au canal stable conserve une préversion installée plus récente. Une préversion ne peut pas relever la version minimale stable sur votre appareil.

Pour une installation manuelle, choisissez [l’installateur correspondant](Installation-FR#invité-sur-windows) et comparez son SHA-256 au fichier `.sha256` associé :

```powershell
Get-FileHash -LiteralPath 'C:\Downloads\AzarRemote-VERSION-Setup_x86.exe' -Algorithm SHA256
```

Remplacez le chemin par celui du fichier téléchargé. La somme détecte une modification du fichier. L’application vérifie également la signature des métadonnées des mises à jour.

## Extension navigateur

Lorsqu’une mise à jour est proposée, terminez la session, sauvegardez le dossier existant et extrayez le nouveau [ZIP de l’extension](https://jimmarley420.github.io/azar-tools/fr/#downloads) dans ce dossier. Rechargez l’extension dans `chrome://extensions` ou `edge://extensions`. Conserver le dossier évite de recréer l’extension et ses réglages.

## Dépannage

| Problème | Vérification |
| --- | --- |
| Invitation refusée | Demandez une nouvelle invitation à l’hôte. |
| Commandes désactivées | Vérifiez les permissions, la pause et la connexion de l’hôte. |
| Relais inaccessible | Vérifiez l’adresse des deux clients et le chemin `/v2`. |
| Extension introuvable | Sélectionnez le dossier extrait qui contient `manifest.json`. |
| Téléchargement refusé ou interrompu | Vérifiez l’horloge et la connexion, puis relancez la recherche. Comparez le SHA-256 d’un fichier téléchargé manuellement. |
| Installation impossible | Vérifiez le type du système. Pour changer d’architecture, désinstallez la copie existante avant de réinstaller. Les préférences et l’historique des mises à jour sont conservés. |

[État du relais](https://relay-azar.jimmy-marley.space/healthz) · [Signaler un problème](https://github.com/JimMarley420/azar-tools/issues) · [English](Updates)
