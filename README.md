# 🔐 Rapport d'Analyse Statique — FireInTheHole

---

## Informations Générales

| Champ | Détail |
|---|---|
| **Date d'analyse** | 29 avril 2026 |
| **Analyste** | Etienne DANSOU |
| **APK analysé** | `FireInTheHole.apk` |
| **SHA-256** | `7EF29FE545103A3862EE8CA0906DE030C0CF8C12B1007ECAEFA380839756A5D8` |
| **Version** | Non spécifiée |
| **Outil utilisé** | MobSF v4.5.0 (environnement Mobexler) |
| **Score de sécurité MobSF** | ⚠️ **50 / 100** |

---

## Résumé Exécutif

L'analyse statique de l'application **FireInTheHole** révèle un **niveau de risque élevé**.

Plusieurs vulnérabilités critiques ont été identifiées, notamment :

- L'exposition publique de la base de données Firebase sans authentification
- Une validation SSL incorrecte exposant l'application aux attaques MITM
- L'utilisation de mécanismes cryptographiques faibles (AES/CBC, SHA-1)
- Des risques d'injection SQL par concaténation de chaînes

Ces failles peuvent permettre **l'interception, la modification ou la fuite de données sensibles**. Une correction prioritaire est fortement recommandée.

---

## Tableau de Synthèse des Vulnérabilités

| # | Vulnérabilité | Sévérité | Catégorie MASVS | Statut |
|---|---|---|---|---|
| 1 | Firebase Database Exposed | 🔴 Critique | MSTG-NETWORK-1 | À corriger en priorité |
| 2 | Insecure SSL Implementation | 🟠 Élevée | MSTG-NETWORK-2 | À corriger en priorité |
| 3 | Weak Cryptography (AES/CBC) | 🟠 Élevée | MSTG-CRYPTO-3 | À corriger en priorité |
| 4 | SQL Injection Risk | 🟡 Moyenne | MSTG-PLATFORM-1 | À planifier |
| 5 | Weak Hash Algorithm (SHA-1) | 🟡 Moyenne | MSTG-CRYPTO-1 | À planifier |

---

## Détail des Vulnérabilités

### 🔴 1. Firebase Database Exposed — *Critique*

**Catégorie MASVS :** MSTG-NETWORK-1

**Description :**
La base de données Firebase est accessible publiquement **sans aucune authentification**, permettant à n'importe qui d'en lire ou modifier le contenu.

**Preuve :**
```
URL accessible publiquement :
https://fire-in-the-hole-92c34-default-rtdb.firebaseio.com/.json
```

**Impact :**
- Accès non autorisé à l'ensemble des données
- Fuite complète d'informations sensibles
- Possible modification ou suppression des données

**Remédiation :**
- Configurer des **règles de sécurité Firebase** strictes
- Exiger une **authentification** pour tout accès en lecture/écriture
- Exemple de règle minimale :
```json
{
  "rules": {
    ".read": "auth != null",
    ".write": "auth != null"
  }
}
```

---

### 🟠 2. Insecure SSL Implementation — *Élevée*

**Catégorie MASVS :** MSTG-NETWORK-2

**Description :**
L'application ne valide pas correctement les **certificats SSL**, rendant les communications réseau vulnérables à l'interception.

**Preuve :**
```
Implémentation SSL non sécurisée détectée dans : c.java
```

**Impact :**
- Attaque **Man-In-The-Middle (MITM)**
- Interception et modification des données en transit
- Compromission des identifiants et tokens

**Remédiation :**
- Implémenter une **validation stricte des certificats SSL**
- Activer le **Certificate Pinning**
- Configurer une `network_security_config.xml` explicite

---

### 🟠 3. Weak Cryptography (AES/CBC) — *Élevée*

**Catégorie MASVS :** MSTG-CRYPTO-3

**Description :**
L'application utilise **AES en mode CBC avec PKCS5Padding** sans mécanisme d'intégrité, ce qui expose les données chiffrées à des attaques connues.

**Preuve :**
```
Classe : Decrypter.java
Mode détecté : AES/CBC/PKCS5Padding
```

**Impact :**
- Attaque de type **Padding Oracle**
- Déchiffrement possible des données protégées
- Compromission de la confidentialité des communications

**Remédiation :**
- Remplacer par **AES-GCM** (chiffrement authentifié)
- Exemple :
```java
Cipher cipher = Cipher.getInstance("AES/GCM/NoPadding");
```

---

### 🟡 4. SQL Injection Risk — *Moyenne*

**Catégorie MASVS :** MSTG-PLATFORM-1

**Description :**
Certaines requêtes SQLite sont construites par **concaténation de chaînes**, sans utilisation de requêtes paramétrées.

**Preuve :**
```
Code vulnérable détecté dans : n.java
```

**Impact :**
- Accès non autorisé à la base de données locale
- Extraction ou modification de données sensibles

**Remédiation :**
- Utiliser systématiquement des **requêtes paramétrées** :
```java
// ❌ Vulnérable
db.rawQuery("SELECT * FROM users WHERE id = " + userId, null);

// ✅ Sécurisé
db.rawQuery("SELECT * FROM users WHERE id = ?", new String[]{userId});
```

---

### 🟡 5. Weak Hash Algorithm (SHA-1) — *Moyenne*

**Catégorie MASVS :** MSTG-CRYPTO-1

**Description :**
L'application utilise **SHA-1** pour le hachage, un algorithme considéré comme obsolète et vulnérable aux collisions.

**Preuve :**
```
Utilisation de SHA-1 détectée dans le code Java analysé
```

**Impact :**
- Risque de **collision de hachage**
- Possibilité de **falsification de données**

**Remédiation :**
- Remplacer SHA-1 par **SHA-256** ou **SHA-3**
```java
MessageDigest digest = MessageDigest.getInstance("SHA-256");
```

---

## Autres Observations

| Observation | Niveau | Commentaire |
|---|---|---|
| `java.util.Random` utilisé | ⚠️ Moyen | Utiliser `SecureRandom` à la place |
| Données hardcodées (119 éléments) | ℹ️ Faible | Majoritairement des faux positifs — à vérifier manuellement |
| Logs potentiellement sensibles | ⚠️ Moyen | Désactiver les logs en production |
| Absence de `network_security_config` | ⚠️ Moyen | Ajouter une configuration réseau explicite |
| Détection de root présente | ✅ Bon | Bonne pratique de sécurité |

---

## Recommandations Prioritaires

### 🚨 Urgentes (à traiter immédiatement)

1. **Sécuriser Firebase** — Ajouter des règles d'authentification et d'accès stricts
2. **Corriger la validation SSL** — Implémenter le Certificate Pinning pour prévenir les attaques MITM
3. **Remplacer AES/CBC par AES-GCM** — Utiliser un chiffrement authentifié

### ⚠️ À planifier

4. **Éliminer les injections SQL** — Adopter les requêtes paramétrées partout
5. **Migrer vers SHA-256** — Abandonner SHA-1 pour tous les hachages
6. **Remplacer `Random` par `SecureRandom`** — Pour toute génération de valeurs aléatoires critiques
7. **Supprimer ou sécuriser les logs** — Aucun log sensible en production

---

## Annexes

### Permissions déclarées

```
INTERNET
ACCESS_NETWORK_STATE
```

### Endpoints identifiés

| Endpoint | Usage |
|---|---|
| `https://fire-in-the-hole-92c34-default-rtdb.firebaseio.com` | Base de données Firebase (exposée) |
| `https://accounts.google.com` | Authentification Google |
| `https://console.firebase.google.com` | Console Firebase |

### Ressources sensibles

- **Fichier `one.txt`** — Utilisé pour le déchiffrement
- **Clé et IV** — Récupérés depuis Firebase (à sécuriser absolument)

---

## Conclusion

L'application **FireInTheHole** présente plusieurs vulnérabilités critiques qui compromettent sérieusement sa sécurité globale, en particulier :

- 🔴 La **base de données Firebase exposée** sans authentification est la faille la plus grave et doit être corrigée immédiatement
- 🟠 Les failles SSL et cryptographiques exposent les utilisateurs à des attaques réseau ciblées

Bien que certaines **bonnes pratiques soient présentes** (détection de root), elles ne compensent pas les vulnérabilités identifiées.

> **Recommandation finale :** Traiter en priorité les 3 vulnérabilités critiques/élevées avant toute mise en production ou distribution de l'application.

---
<img width="1440" height="900" alt="E1 2 3 4" src="https://github.com/user-attachments/assets/3927e57b-74e6-440b-9cb1-6146bd1acfce" />
<img width="1434" height="450" alt="resources arsc" src="https://github.com/user-attachments/assets/774e6089-6b69-4b0f-af55-12eb64132e5d" /><img width="1434" height="219" alt="-(kali@kali)- ~DesktopSEC MOBILE" src="https://github.com/user-attachments/assets/e95ed7fb-f8d3-4e36-bd64-708a48a8ddc5" />
<img width="936" height="622" alt="Capture d’écran 2026-05-02 à 05 01 00" src="https://github.com/user-attachments/assets/8da0a307-11fe-47fe-b9b7-8543708a9f34" />
<img width="1440" height="900" alt="012340-06" src="https://github.com/user-attachments/assets/f0f82b0e-8bfa-4f04-81da-55a20361023e" />


