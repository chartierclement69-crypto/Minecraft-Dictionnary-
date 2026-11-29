# 👑 K1NGSEC — Académie de hacking éthique (v2)

Site 100% statique (HTML/CSS/JS pur, un seul fichier, zéro dépendance, zéro pub) : une académie de hacking éthique en français, dans l'esprit de TryHackMe et Root-Me, en mieux.

## Contenu

- 🖥️ **6 machines à piller** avec un vrai shell simulé dans la page : `help`, `ls`, `ls -a`, `cat`, `nmap`, `submit K1NG{flag}` — fichiers cachés, logs d'injection SQL, JWT à décoder, forensics, bastion final
- ⚡ **6 micro-challenges** : Base64, César/ROT13, identification de hash, analyse de logs, JWT, détection de phishing
- 🗺️ **Parcours** : 15 cours sur 5 rangs (légal, Linux, réseaux, web, hash, crypto, SQLi, XSS, CSRF, OSINT, privesc, forensics, rapport, certifications, métier)
- 🤖 **JARVIS** : assistant local (aucune donnée ne sort du navigateur) qui explique les notions et génère des scripts d'entraînement éthiques copiables en un clic
- 🏆 **Arène** : CTF Express chronométré contre un classement
- 🎯 **Quiz** de 10 questions, 📖 **dictionnaire** de 36 termes, **8 trophées** à débloquer
- ⚡ XP, 6 rangs (Script Kiddie → Roi/Pentester), progression en localStorage

## ⚠️ Manifeste

Machines 100% simulées. À n'utiliser QUE sur des environnements autorisés. L'accès frauduleux à un système est un délit (art. 323-1 du Code pénal français).

## Déploiement

GitHub Pages via `.github/workflows/deploy-pages.yml`, déploiement automatique à chaque push.