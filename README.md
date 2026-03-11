# Audit de Sécurité Informatique - Botium Toys

**Rapport d'audit de sécurité informatique complet avec analyse des contrôles et recommandations de conformité**

---

## 📋 Description du Projet

Ce projet est un **audit de sécurité informatique complet** réalisé pour **Botium Toys**, une petite entreprise américaine spécialisée dans le développement et la vente de jouets. L'entreprise, confrontée à une croissance rapide et une expansion internationale significative, notamment en ligne, a sollicité un audit interne pour structurer sa sécurité informatique.

### 🎯 Objectifs de l'Audit

- **Identifier et atténuer** les risques, menaces et vulnérabilités potentiels pour les actifs critiques
- **Assurer la conformité** avec les réglementations relatives aux paiements en ligne (PCI DSS, GDPR)
- **Évaluer la posture de sécurité** actuelle en regard de sa croissance et expansion
- **Fournir un plan d'action priorisé** pour réduire les risques à un niveau acceptable

---

## 📊 Synthèse Exécutive

### Score de Risque Global : 8/10 (ÉLEVÉ) ⚠️

**Constat Critique :** Bien que Botium Toys dispose de certaines mesures de sécurité physique solides et de protections de base (pare-feu, antivirus), l'audit a révélé des lacunes significatives :

- ❌ **Gestion des accès** : Absence du principe de moindre privilège
- ❌ **Protection des données** : Pas de chiffrement (données clients/bancaires exposées)
- ❌ **Résilience** : Absence total de plan de reprise après sinistre (DRP)
- ❌ **Conformité** : Non-conformité aux standards internationaux (GDPR, PCI DSS)

---

## 🔍 Méthodologie d'Audit

### Framework Utilisé : NIST Cybersecurity Framework (NIST CSF)

L'audit s'appuie sur les 5 fonctions piliers du NIST CSF :

1. **Identify (Identifier)** : Compréhension du contexte, des actifs et des risques
2. **Protect (Protéger)** : Mise en oeuvre de garanties pour la prestation des services critiques
3. **Detect (Détecter)** : Définition d'activités pour identifier les événements de cybersécurité
4. **Respond (Répondre)** : Mesures face aux incidents détectés
5. **Recover (Récupérer)** : Plans de résilience et restauration post-incident

### Catégories de Contrôles Évaluées

- **Contrôles Administratifs/Managériaux** : Politiques, procédures et règles définissant le comportement humain
- **Contrôles Techniques** : Solutions logicielles ou matérielles de protection
- **Contrôles Physiques/Opérationnels** : Mesures tangibles de limitation d'accès

### Types de Contrôles

- **Préventif** : Empêche un incident
- **Détectif** : Identifie un incident
- **Correctif** : Restaure un actif après incident
- **Dissuasif** : Décourage les attaquants

---

## 📈 Inventaire des Actifs Analysés

✓ Matériel sur site (équipements de bureau, serveurs locaux)
✓ Équipements employés (PC/Laptops, smartphones, accès distants)
✓ Produits (stock en magasin et entrepôt)
✓ Logiciels & Services (comptabilité, base de données, e-commerce)
✓ Réseau (accès Internet, réseau interne, stockage des données)
✓ Systèmes Legacy (en fin de vie nécessitant surveillance humaine)

---

## ⚡ Principaux Risques Identifiés

### Confidentialité : RISQUE ÉLEVÉ 🔴

- Exposition des données clients (PII/SPII) et données bancaires
- Tous les employés ont accès aux données internes
- Absence total de chiffrement

### Intégrité : RISQUE MODÉRÉ 🟠

- Intégrité partiellement assurée
- Absence de séparation des tâches augmente le risque d'erreur/malveillance

### Disponibilité : RISQUE CRITIQUE 🔴

- Gravement menacée en cas d'incident majeur
- Absence total de plan de reprise après sinistre

---

## 📋 Évaluation des Contrôles

### Contrôles Identifiés comme NON CONFORMES ❌

| Contrôle | Type | Statut | Impact |
|----------|------|--------|--------|
| Least Privilege (Moindre Privilège) | Préventif | ❌ NON | Accès excessif à la données sensibles |
| Disaster Recovery Plans | Correctif | ❌ NON | Continuité des opérations gravement menacée |
| Password Policies | Préventif | ❌ NON | Sécurité des identifiants compromises |
| Encryption (Chiffrement) | Technique | ❌ NON | Données exposées en transit et au repos |
| Access Control Lists | Administratif | ❌ NON | Absence de contrôle d'accès granulaire |

---

## 💡 Recommandations Prioritaires

### 🔴 Priorité Haute (Immédiat - 1 mois)

1. **Implémenter le chiffrement des données** (données au repos et en transit)
   - Chiffrer les bases de données client
   - Mettre en place HTTPS pour tous les services web
   - Chiffrer les communications sensibles de l'entrepôt

2. **Établir une politique de mots de passe robuste**
   - Longueur minimum : 12 caractères
   - Complexité requise (majuscules, minuscules, chiffres, caractères spéciaux)
   - Renouvellement périodique (90 jours)
   - Multi-factor authentication (MFA) pour accès critiques

3. **Mettre en place le principe de moindre privilège (PoLP)**
   - Audit des permissions actuelles
   - Création de rôles basés sur les responsabilités métier
   - Restriction des accès aux seules données nécessaires

### 🟠 Priorité Moyenne (1-3 mois)

1. **Développer un Plan de Reprise après Sinistre (DRP)**
   - Backup réguliers et testés
   - Procédures de récupération documentées
   - RTO/RPO définis

2. **Mettre en conformité GDPR/PCI-DSS**
   - Audit de conformité détaillé
   - Documentation des mesures prises
   - Mise à jour des processus

3. **Implémenter la séparation des tâches (SoD)**
   - Audit des rôles/permissions
   - Création de silos de responsabilités
   - Documentation des changements

### 🟡 Priorité Basse (3-5 mois)

1. **Amélioration continue de la sécurité**
   - Formation en cybersécurité pour les employés
   - Tests d'intrusion réguliers
   - Audit de sécurité annuels

---

## 📁 Livrables du Projet

### 1. **SN-RM-002-Brou-Yao-Jean-Yves.pdf** 📊
   - Rapport d'audit complet
   - Analyse détaillée de l'état de sécurité actuel
   - Évaluation complète des contrôles
   - Recommandations priorisées et justifiées

### 2. **Controls_and_compliance-result.pdf** ✓
   - Liste complète des contrôles évalués
   - Résultats de conformité
   - Justifications pour chaque contrôle

---

## 🏢 Contexte du Client

**Entreprise** : Botium Toys
- **Type** : Petite entreprise (PME) américaine
- **Secteur** : Développement et vente de jouets
- **Présence** : Site physique unique (bureau + magasin + entrepôt)
- **Expansion** : Croissance significative en ligne (États-Unis + international)
- **Enjeux** : Conformité, croissance non planifiée sur le plan sécuritaire

---

## 🛠️ Technologies et Standards Utilisés

- **Framework de Sécurité** : NIST Cybersecurity Framework (NIST CSF)
- **Standards de Conformité** : 
  - GDPR (Règlement Général sur la Protection des Données)
  - PCI DSS (Payment Card Industry Data Security Standard)
  - ISO 27001 (Gestion de la sécurité de l'information)

---

## 👤 Auteur

**Brou Yao Jean Yves**
- Analyste en Cybersécurité
- Réalisé le : 04/02/2026

---

## 📌 Notes Importantes

- Cet audit reflète l'état de sécurité à la date de réalisation
- Un ré-audit annuel est recommandé
- Les recommandations doivent être implémentées de manière progressive et planifiée
- Le score de risque global (8/10) doit être réduit à 4/10 maximum dans les 6 mois

---

## 📚 Ressources Références

- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [GDPR - Protection des Données](https://gdpr-info.eu/)
- [PCI DSS - Payment Security](https://www.pcisecuritystandards.org/)
- [ISO 27001 - Information Security Management](https://www.iso.org/isoiec-27001-information-security-management.html)

---

**License** : Projet académique - WeCode/Mini-Projet

*Document confidentiel destiné à Botium Toys*
