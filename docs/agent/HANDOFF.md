# HANDOFF — CipherLab

Dernière mise à jour : 01/12/2026.

## Où on en est

- `stg` = `master` + `AGENTS.md` + le scan de sécurité commun (pilote du 01/12/2026, accord du propriétaire « Oui, choix
  recommandés ») : `.github/workflows/security.yml` (kit `ApollonASM8977/security-kit`) et `.github/dependabot.yml`
  (pip `backend/`, npm `frontend/`, actions ; PR mensuelles vers `stg`). Rien ne se déploie.
- Réglages GitHub : alertes Dependabot et CodeQL (« default setup ») activés le 01/12/2026.
- Rapport de sécurité : `docs/agent/SECURITY_REPORT.md` (dépôt public : compteurs seulement).

## Suite

- Le passage du lundi, Dependabot et CodeQL analysent la branche par défaut `master` : ils verront le travail de `stg`
  après une fusion `stg` → `master`, à faire avec l'accord du propriétaire.
- Corriger ce que le premier rapport signale (voir le rapport).
