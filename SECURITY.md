# Sécurité — Mon PCC

*English below.*

## Signaler une faille

Si vous pensez avoir trouvé une faille de sécurité ou un risque pour la confidentialité des données, **ne l'exposez pas dans une issue publique**. Utilisez le bouton **« Report a vulnerability »** de l'onglet **Security** du dépôt : votre signalement reste privé.

Merci de décrire le problème, la façon de le reproduire (navigateur, téléphone) et son effet possible. Mon PCC est un projet bénévole : la réponse peut prendre quelques jours.

## Ce que Mon PCC protège

- Aucune donnée ne quitte l'appareil sans action de la personne : pas de compte, de serveur, de cookie ni de mesure d'audience.
- Le plan et les fichiers de la boîte à outils peuvent être chiffrés par un code personnel (PBKDF2 + AES-GCM).
- Une politique de sécurité du contenu (CSP) stricte limite les scripts et les contenus externes.
- Les sauvegardes importées sont nettoyées (liens http(s) et fichiers photo, vidéo ou son uniquement).

## Hors périmètre

La sécurité du téléphone lui-même (verrouillage, logiciels installés) et des canaux choisis pour envoyer le plan (messagerie, e-mail) dépend de la personne et de son appareil.

---

## Reporting a vulnerability

If you believe you have found a security or privacy issue, **please do not open a public issue**. Use the **"Report a vulnerability"** button in the repository's **Security** tab so your report stays private. Please include steps to reproduce (browser, phone) and the possible impact. Mon PCC is a volunteer project, so a reply may take a few days.
