# Rempart Antivirus

Antivirus pour Windows 10/11 (64 bits), interface en français.

## Télécharger

**[Rempart-Antivirus-1.1.0.zip](https://github.com/matheazy07-hub/Rempart/releases/download/v1.1.0/Rempart-Antivirus-1.1.0.zip)** (67 Mo), dans la page [Releases](https://github.com/matheazy07-hub/Rempart/releases).

Le ZIP contient l'installateur (`.msi`, sans droits administrateur), son empreinte SHA-256 et le mode d'emploi `LISEZMOI.txt`.

## Fonctionnalités

- Analyse rapide, complète ou personnalisée.
- Détection par signatures SHA-256 (MalwareBazaar, abuse.ch) et par heuristique.
- Protection en temps réel : dossiers surveillés, processus, programmes au démarrage, comportement de type rançongiciel.
- Quarantaine chiffrée avec vérification d'intégrité et restauration.
- Historique et tableau de bord.
- Test de débit Internet (latence, téléchargement, envoi), uniquement à votre demande.

## Important

- L'installateur n'est pas signé : Windows SmartScreen affiche un avertissement (« Informations complémentaires » → « Exécuter quand même »).
- Les signatures nécessitent une clé gratuite abuse.ch : https://auth.abuse.ch/
- Rempart fonctionne en complément de Windows Defender, qui doit rester activé.
- Analyse en mode utilisateur (pas de pilote noyau) : les fichiers sont analysés après leur écriture.
- Toute l'analyse est locale : aucun fichier personnel n'est envoyé.
