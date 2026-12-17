# [EasyURL] [23.4.0] - Affecter un QR code sous Dolibarr 24

Description : sous Dolibarr 24, le bouton « Affecter » de l'écran public d'un QR code ouvre de nouveau la fiche du lien.

## Améliorations & corrections

### QR codes

* Sur l'écran public d'affectation d'un QR code, le bouton « Affecter » était refusé par Dolibarr 24 (protection CSRF, erreur 403). Il ouvre de nouveau la fiche du lien à affecter.

## Testez les nouveautés maintenant

**Allez affecter un QR code sur la démo : [https://demodoli.digirisk.com/](https://demodoli.digirisk.com/)**

## Comparaison des versions [23.3.5](https://github.com/Eoxia/EasyURL/compare/23.3.5...23.4.0) et 23.4.0

* [#284] [CI] add: contrôle du jeton CSRF dans l'intégration continue [`ecef59cc`](https://github.com/Eoxia/EasyURL/commit/ecef59cc)
* [#282] [PublicShortener] fix: jeton CSRF sur le bouton d'affectation d'un QR code [`9468ffe5`](https://github.com/Eoxia/EasyURL/commit/9468ffe5)
