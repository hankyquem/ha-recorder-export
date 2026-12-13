
# Home Assistant Recorder Data Export

## Présentation

Recorder Data Export est une application personnelle
d'acquisition de données énergétiques et environnementales
fonctionnant avec Home Assistant.

## Fonctionnalités

- Extraction horaire des historiques Home Assistant.
- Enregistrement des mesures au format CSV.
- Transfert automatique vers Google Drive.
- Analyse des consommations énergétiques et d'eau.
- Conservation locale temporaire en cas de perte de connexion.

## Utilisation de Google Drive

L'application utilise rclone et l'API Google Drive
pour transférer les fichiers d'acquisition.

Les autorisations sont limitées aux fichiers accessibles
via le périmètre OAuth drive.file.

## Confidentialité

Consulter notre [politique de confidentialité](privacy.html).

Cette application est destinée à un usage personnel.
Elle ne constitue pas un service commercial.
