# 👑 K1NGSEC — Académie de hacking éthique

Site 100% statique (HTML/CSS/JS pur, aucun serveur, aucune dépendance, aucune pub) pour apprendre le hacking éthique en français, style Root-Me / TryHackMe, du rang débutant jusqu'au niveau pro.

## Contenu

- 🗺️ **Parcours** : 15 cours sur 5 rangs (cadre légal, Linux, réseaux, web, hash, cryptographie, SQLi, XSS, CSRF, OSINT, privesc, forensics, méthodologie, certifications, métier)
- 💻 **Terminal** : 12 challenges interactifs à flags (format K1NG{...}) : Base64, César, mot de passe, hash, injection SQL simulée, XSS, analyse de logs, nmap, JWT, phishing, Wi-Fi, rapport de pentest
- 🏆 **Arène** : CTF Express chronométré (8 questions, 60 s) contre un classement
- 🤖 **JARVIS** : assistant local qui génère des scripts d'entraînement éthiques (nmap, base64, mots de passe, analyse de logs, rapport de pentest...) dans le navigateur, sans envoyer de données
- 🎯 **Quiz** de 10 questions, 📖 **dictionnaire** de 36 termes
- ⚡ XP, 6 rangs et progression sauvegardée localement (localStorage)

## ⚠️ Manifeste

Challenges 100% simulés. Les techniques ne doivent être utilisées QUE sur des environnements autorisés (labs, VMs, bug bounty). L'accès frauduleux à un système informatique est un délit (art. 323-1 du Code pénal français).

## Déploiement

GitHub Pages via le workflow `.github/workflows/deploy-pages.yml` : chaque push sur la branche principale est déployé automatiquement.