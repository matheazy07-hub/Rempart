# Rempart Antivirus

Antivirus pour Windows 10/11 (64 bits), interface en français.

## Télécharger

**[Rempart-Antivirus-1.2.0.zip](https://github.com/matheazy07-hub/Rempart/releases/download/v1.2.0/Rempart-Antivirus-1.2.0.zip)** (71 Mo), dans la page [Releases](https://github.com/matheazy07-hub/Rempart/releases).

Le ZIP contient l'installateur (`.msi`, sans droits administrateur), son empreinte SHA-256 et le mode d'emploi `LISEZMOI.txt`.

## Fonctionnalités

- Analyse rapide, complète ou personnalisée.
- Détection par signatures SHA-256 (MalwareBazaar, abuse.ch) et par heuristique.
- Protection en temps réel : dossiers surveillés, processus, programmes au démarrage, comportement de type rançongiciel.
- Quarantaine chiffrée avec vérification d'intégrité et restauration.
- Anti-arnaque : analyse des liens, SMS, e-mails et résumés d'appels douteux ; vérification automatique des liens copiés ; avis de l'IA (Claude) en option.
- Réseau : alerte Wi-Fi non chiffré, état du pare-feu Windows, détection des appareils inconnus.
- Identité : coffre de mots de passe chiffré, alerte si un mot de passe ou une adresse e-mail apparaît dans une fuite.
- Anti-rançongiciel : dossiers protégés de Windows et sauvegarde automatique des documents.
- Optimisation : nettoyage des fichiers inutiles et gestion des programmes au démarrage.
- Historique, tableau de bord et test de débit Internet.

## Important

- L'installateur n'est pas signé : Windows SmartScreen affiche un avertissement (« Informations complémentaires » → « Exécuter quand même »).
- Les signatures nécessitent une clé gratuite abuse.ch : https://auth.abuse.ch/
- Rempart fonctionne en complément de Windows Defender, qui doit rester activé.
- Analyse en mode utilisateur (pas de pilote noyau) : les fichiers sont analysés après leur écriture.
- L'analyse antivirus est locale : aucun fichier personnel n'est envoyé. Les services en ligne (fuites, surveillance des e-mails, IA, test de débit) ne servent que si vous utilisez ces fonctions ; le détail est dans `LISEZMOI.txt`.
