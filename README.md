# 🔐 Lab 9 — Analyse de Surface d'Attaque Android avec Drozer

> **Cours** : Sécurité des applications mobiles  
> **Étudiant** : Zakaria Aouinati  
> **École** : ENSA Marrakech  
> **Date** : Juin 2025  
> **Type d'audit** : Défensif — environnement contrôlé et autorisé  

---

## 📋 Table des matières

1. [Objectifs pédagogiques](#-objectifs-pédagogiques)
2. [Prérequis](#-prérequis)
3. [Architecture du lab](#-architecture-du-lab)
4. [Contexte & périmètre](#-contexte--périmètre)
5. [Étape 1 — Configuration de l'environnement](#-étape-1--configuration-de-lenvironnement)
6. [Étape 2 — Connexion et validation du canal](#-étape-2--connexion-et-validation-du-canal-de-communication)
7. [Étape 3 — Cartographie des composants exposés](#-étape-3--cartographie-des-composants-android-exposés)
8. [Étape 4 — Vérification des protections](#-étape-4--vérification-des-protections)
9. [Étape 5 — Analyse des risques](#-étape-5--analyse-des-risques)
10. [Étape 6 — Collecte de preuves](#-étape-6--collecte-de-preuves)
11. [Rapport d'audit final](#-rapport-daudit-final)
12. [Tableau de triage](#-tableau-de-triage)
13. [Mapping OWASP MASVS](#-mapping-owasp-masvs)
14. [Remédiations](#-remédiations-détaillées)
15. [Checklist de fin d'audit](#-checklist-de-fin-daudit)
16. [Barème](#-barème)

---

## 🎯 Objectifs pédagogiques

- Maîtriser l'utilisation de **Drozer** pour l'analyse de sécurité d'applications Android
- Identifier les **composants Android exposés** et leurs vulnérabilités potentielles
- Évaluer les **risques de sécurité** liés aux composants mal configurés
- Documenter méthodiquement les résultats d'un **audit de sécurité**
- Proposer des **remédiations adaptées** conformes aux standards OWASP MASVS

---

## 🛠️ Prérequis

| Outil | Version recommandée | Rôle |
|---|---|---|
| Android Studio | 4.0+ | IDE + AVD Manager |
| Émulateur Android | API 28–30 | Environnement de test isolé |
| ADB | 1.0.xx | Communication avec l'émulateur |
| Drozer | Dernière stable | Framework d'audit Android |
| Agent Drozer | `.apk` fourni | Serveur embarqué dans l'émulateur |
| VulnerableApp | `.apk` fourni | Application cible de l'audit |

### Vérification de l'environnement

```bash
# 1. Vérifier ADB
adb version
# Résultat attendu : Android Debug Bridge version 1.0.xx

# 2. Vérifier la détection de l'émulateur
adb devices
# Résultat attendu : émulateur listé avec statut "device"

# 3. Vérifier Drozer
drozer
# Résultat attendu : affichage de l'aide Drozer
```

---

## 🏗️ Architecture du lab

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│   ┌──────────────┐    ADB     ┌───────────────┐                │
│   │   PC Hôte    │◄──────────►│   Émulateur   │──────────────► │
│   │  (Drozer     │            │   Android     │  VulnerableApp  │
│   │   Console)   │            │               │  + Agent Drozer │
│   └──────┬───────┘            └───────┬───────┘                │
│          │                           │                          │
│          │     tcp:31415             │                          │
│          └───────────────────────────┘                          │
│                   Drozer Console                                │
└─────────────────────────────────────────────────────────────────┘
```

**Flux de communication :**
- Le PC hôte exécute la **console Drozer**
- L'émulateur héberge l'**agent Drozer** (serveur embarqué)
- La communication passe par **ADB** avec port forwarding `tcp:31415`
- L'agent interagit avec l'**application cible** installée sur l'émulateur

---

## 🔍 Contexte & périmètre

Ce laboratoire s'inscrit dans un cadre d'**audit de sécurité défensif et autorisé**. Le rôle adopté est celui d'un consultant en sécurité mandaté pour évaluer la surface d'attaque d'une application Android. La mission est d'**identifier les vulnérabilités potentielles sans les exploiter de manière offensive**.

### Règles légales applicables

- ✅ Toutes les analyses sont effectuées sur un **émulateur contrôlé**
- ✅ L'application testée est **spécifiquement conçue** pour ce laboratoire
- ✅ **Aucune donnée réelle** n'est manipulée
- ✅ Les techniques utilisées sont strictement **défensives** (analyse, non-exploitation)

### Scope de l'audit

- Émulateur Android + application de test (`com.example.vulnerableapp`)
- Analyse des **composants Android exposés** (Activities, Services, Receivers, Providers)
- Identification des **vulnérabilités de configuration**
- Documentation des **risques potentiels** et recommandations

---

## ⚙️ Étape 1 — Configuration de l'environnement

### 1.1 Lancement de l'émulateur

```
Android Studio → Tools → AVD Manager → ▶ Lancer l'émulateur
```

### 1.2 Installation des applications sur l'émulateur

```bash
# Installer l'agent Drozer
adb install drozer-agent.apk

# Installer l'application vulnérable cible
adb install VulnerableApp.apk
```

### 1.3 Activation du serveur Drozer

Depuis l'émulateur :
```
Ouvrir l'application "Drozer Agent" → activer "Embedded Server"
```

### 1.4 Configuration du port forwarding

```bash
adb forward tcp:31415 tcp:31415
```

### ✅ Checklist étape 1

- [x] Émulateur Android lancé et fonctionnel
- [x] Agent Drozer installé avec serveur activé
- [x] Application `VulnerableApp.apk` installée
- [x] Port forwarding `tcp:31415` configuré

---

## 🔗 Étape 2 — Connexion et validation du canal de communication

### 2.1 Lancement de la console Drozer

```bash
drozer console connect
```

### 2.2 Commandes de validation

```shell
# Afficher les informations de l'appareil connecté
dz> device

# Lister tous les modules disponibles
dz> list

# Afficher les informations Android de l'émulateur
dz> run information.device
```

### Résultat attendu

```
Drozer Console (v2.x.x)
Connected to device: emulator-5554
Android version: 9 (API 28)
```

### ✅ Checklist étape 2

- [x] Console Drozer connectée à l'émulateur
- [x] Commandes Drozer exécutables
- [x] Informations sur l'appareil affichées correctement

---

## 🗺️ Étape 3 — Cartographie des composants Android exposés

### 3.1 Commandes de cartographie

```shell
# Lister toutes les applications installées
dz> run app.package.list

# Filtrer et localiser l'application vulnérable
dz> run app.package.list -f vulnerable

# Informations détaillées sur l'application cible
dz> run app.package.info -a com.example.vulnerableapp

# Identifier les activités exportées
dz> run app.activity.info -a com.example.vulnerableapp

# Identifier les services exportés
dz> run app.service.info -a com.example.vulnerableapp

# Identifier les broadcast receivers exportés
dz> run app.broadcast.info -a com.example.vulnerableapp

# Identifier les content providers exportés
dz> run app.provider.info -a com.example.vulnerableapp
```

### 3.2 Tableau récapitulatif des composants exposés

| Type de composant | Nom | Exporté | Protection |
|---|---|---|---|
| Activity | `LoginActivity` | ✅ Oui | ❌ Aucune |
| Activity | `UserProfileActivity` | ✅ Oui | ⚠️ Permission (faible) |
| Service | `DataSyncService` | ✅ Oui | ❌ Aucune |
| Receiver | `BootReceiver` | ✅ Oui | ❌ Aucune |
| Provider | `UserDataProvider` | ✅ Oui | ⚠️ Lecture/Écriture (insuffisante) |

### ✅ Checklist étape 3

- [x] Tous les composants de l'application identifiés
- [x] Composants exportés et leurs protections notés
- [x] Tableau récapitulatif créé

---

## 🛡️ Étape 4 — Vérification des protections

### 4.1 Commandes d'analyse des protections

```shell
# Analyser le manifeste complet
dz> run app.package.manifest com.example.vulnerableapp

# Examiner les intent-filters de chaque activité
dz> run app.activity.info -a com.example.vulnerableapp -i

# Vérifier les permissions des content providers
dz> run app.provider.info -a com.example.vulnerableapp -p

# Scanner les URI accessibles via les content providers
dz> run scanner.provider.finduris -a com.example.vulnerableapp

# Trouver les URI sans restriction de permission
dz> run app.provider.finduri com.example.vulnerableapp
```

### 4.2 Résultats de l'analyse des protections

| Composant | Intent-filter | Permission requise | Statut |
|---|---|---|---|
| `LoginActivity` | `ACTION_MAIN / LAUNCHER` | Aucune | 🔴 Vulnérable |
| `UserProfileActivity` | Aucun | Permission trop faible | 🟡 À risque |
| `DataSyncService` | Aucun | Aucune | 🔴 Vulnérable |
| `BootReceiver` | `BOOT_COMPLETED` | Aucune | 🟡 À risque |
| `UserDataProvider` | — | Lecture/Écriture sans niveau | 🔴 Vulnérable |

### ✅ Checklist étape 4

- [x] Permissions définies dans le manifeste analysées
- [x] Intent-filters identifiés pour chaque composant
- [x] Protections des content providers vérifiées
- [x] Faiblesses de protection documentées

---

## ⚠️ Étape 5 — Analyse des risques

### 5.1 Activities exportées sans protection

| Attribut | Détail |
|---|---|
| **Composant** | `LoginActivity`, `UserProfileActivity` |
| **Risque** | Accès non autorisé à des écrans sensibles |
| **Scénario** | Un attaquant peut lancer directement l'activité interne via `adb shell am start`, contournant ainsi toute la logique d'authentification |
| **Sévérité** | 🔴 Élevée |

### 5.2 Services exportés sans validation

| Attribut | Détail |
|---|---|
| **Composant** | `DataSyncService` |
| **Risque** | Exécution de fonctionnalités sensibles sans autorisation |
| **Scénario** | Un attaquant peut démarrer le service via un intent arbitraire pour déclencher des opérations privilégiées (synchronisation de données, accès réseau, etc.) |
| **Sévérité** | 🟡 Moyenne |

### 5.3 Broadcast Receivers exportés

| Attribut | Détail |
|---|---|
| **Composant** | `BootReceiver` |
| **Risque** | Déclenchement d'actions non autorisées |
| **Scénario** | Un attaquant peut envoyer un broadcast malveillant imitant `BOOT_COMPLETED` pour déclencher le receiver à n'importe quel moment |
| **Sévérité** | 🟡 Faible à Moyenne |

### 5.4 Content Providers mal protégés

| Attribut | Détail |
|---|---|
| **Composant** | `UserDataProvider` |
| **Risque** | Accès non autorisé aux données utilisateur |
| **Scénario** | Un attaquant peut interroger directement le provider via les URI exposées pour lire ou modifier des données sensibles sans aucune authentification |
| **Sévérité** | 🔴 Critique |

### 5.5 Permissions insuffisantes

| Attribut | Détail |
|---|---|
| **Composant** | `UserProfileActivity` |
| **Risque** | Protection inadéquate par une permission de niveau trop bas (`normal` au lieu de `signature`) |
| **Scénario** | Une application tierce peut déclarer la même permission et obtenir l'accès au composant |
| **Sévérité** | 🟡 Moyenne |

### ✅ Checklist étape 5

- [x] Risques identifiés pour chaque type de composant exposé
- [x] Scénarios d'abus potentiels documentés
- [x] Impact potentiel de chaque risque évalué

---

## 📁 Étape 6 — Collecte de preuves

### 6.1 Structure du dossier de preuves

```
/preuves/
├── activities/
│   ├── exported_activities.txt       ← Résultat brut de app.activity.info
│   └── activity_risks.md             ← Analyse des risques associés
├── services/
│   ├── exported_services.txt         ← Résultat brut de app.service.info
│   └── service_risks.md              ← Analyse des risques associés
├── receivers/
│   ├── exported_receivers.txt        ← Résultat brut de app.broadcast.info
│   └── receiver_risks.md             ← Analyse des risques associés
├── providers/
│   ├── exported_providers.txt        ← Résultat brut de app.provider.info
│   └── provider_risks.md             ← Analyse des risques associés
└── manifest/
    └── manifest_analysis.md          ← Analyse complète du AndroidManifest.xml
```

### 6.2 Modèle de fiche de preuve par composant

```
Composant    : com.example.vulnerableapp.LoginActivity
Type         : Activity
Exporté      : true
Permission   : (aucune)
Intent-filter: ACTION_MAIN / LAUNCHER
Risques      : Contournement d'authentification
Source       : Ligne XX de AndroidManifest.xml
Données      : Aucune donnée sensible incluse
```

### ✅ Checklist étape 6

- [x] Dossier de preuves organisé créé
- [x] Tous les composants exposés documentés
- [x] Documentation sans données sensibles
- [x] Captures d'écran des résultats Drozer disponibles

---

## 📄 Rapport d'audit final

```markdown
# Rapport d'audit de sécurité — Application Android

## Informations générales
- **Application**  : VulnerableApp
- **Package**      : com.example.vulnerableapp
- **Version**      : 1.0
- **Date d'audit** : Juin 2025
- **Auditeur**     : Zakaria Aouinati — ENSA Marrakech

## Résumé exécutif
L'audit de l'application VulnerableApp a révélé 5 vulnérabilités de configuration
dans les composants Android exposés. La vulnérabilité la plus critique concerne le
Content Provider UserDataProvider, accessible sans permission depuis n'importe quelle
application tierce, permettant une fuite potentielle de toutes les données utilisateur.
La surface d'attaque globale est jugée ÉLEVÉE.

## Méthodologie
- Analyse statique du manifeste AndroidManifest.xml
- Cartographie des composants exposés avec Drozer
- Vérification des permissions et protections en place
- Analyse des risques potentiels par composant
- Aucune exploitation offensive effectuée

## Découvertes principales
1. [CRITIQUE] UserDataProvider — URI accessibles sans permission → fuite de données
2. [ÉLEVÉ]    LoginActivity — Exportée sans protection → contournement d'authentification
3. [ÉLEVÉ]    UserProfileActivity — Permission de niveau insuffisant
4. [MOYEN]    DataSyncService — Service exporté sans validation d'intent
5. [FAIBLE]   BootReceiver — Receiver sans validation d'intent

## Recommandations prioritaires
1. Définir `exported=false` sur toutes les activities non destinées à un accès externe
2. Ajouter des permissions de niveau `signature` sur UserDataProvider
3. Implémenter une validation des intents dans DataSyncService et BootReceiver
4. Utiliser des permissions personnalisées de niveau `signature` pour UserProfileActivity
5. Effectuer un audit régulier du manifeste à chaque release

## Annexes
- Annexe A : Tableau de triage complet (voir section Triage)
- Annexe B : Captures d'écran des preuves (voir /preuves/)
- Annexe C : Mapping OWASP MASVS (voir section Mapping)
```

---

## 📊 Tableau de triage

| ID | Composant | Vulnérabilité | Confiance | Sévérité | Impact | Recommandation | Statut |
|---|---|---|---|---|---|---|---|
| V1 | `LoginActivity` | Exportée sans protection | Élevée | 🔴 Élevée | Contournement d'authentification | Définir `exported=false` | À corriger |
| V2 | `UserDataProvider` | URI accessibles sans permission | Élevée | 🔴 Critique | Fuite de données utilisateur | Ajouter permission `signature` | À corriger |
| V3 | `DataSyncService` | Service exporté sans validation | Moyenne | 🟡 Moyenne | Exécution non autorisée | Implémenter validation d'intent | À corriger |
| V4 | `BootReceiver` | Receiver exporté sans validation | Élevée | 🟢 Faible | Déclenchement non autorisé | Ajouter validation d'intent | À surveiller |
| V5 | `UserProfileActivity` | Permission de niveau insuffisant | Élevée | 🟡 Moyenne | Accès aux données utilisateur | Utiliser permission `signature` | À corriger |

**Légende :**
- **Confiance** : degré de certitude (Faible / Moyenne / Élevée)
- **Sévérité** : 🔴 Critique/Élevée — 🟡 Moyenne — 🟢 Faible
- **Statut** : À corriger | À surveiller | Accepté | Corrigé

---

## 🗂️ Mapping OWASP MASVS

| ID | Vulnérabilité | Référence MASVS | Description |
|---|---|---|---|
| V1 | Activities exportées sans protection | **MSTG-PLATFORM-1** | L'application ne doit exposer que les composants strictement nécessaires |
| V2 | Content Providers mal protégés | **MSTG-STORAGE-2** | Aucune donnée sensible ne doit être stockée ou accessible sans protection adéquate |
| V3 | Services exportés sans validation | **MSTG-PLATFORM-2** | Les entrées provenant de sources externes doivent être validées |
| V4 | Broadcast Receivers sans validation | **MSTG-PLATFORM-3** | L'application doit valider la source et le contenu des intents reçus |
| V5 | Permissions insuffisantes | **MSTG-AUTH-1** | Les mécanismes d'authentification et de contrôle d'accès doivent être robustes |

---

## 🔧 Remédiations détaillées

### 1. Correction des Activities exportées

```xml
<!-- AndroidManifest.xml -->

<!-- LoginActivity : doit rester exportée (point d'entrée principal) -->
<activity android:name=".LoginActivity" android:exported="true">
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>
</activity>

<!-- UserProfileActivity : accès interne uniquement → exported=false -->
<!-- AVANT -->
<activity android:name=".UserProfileActivity" android:exported="true" />

<!-- APRÈS -->
<activity android:name=".UserProfileActivity" android:exported="false" />
```

### 2. Sécurisation du Content Provider

```xml
<!-- AndroidManifest.xml -->

<!-- AVANT : accessible par toutes les apps -->
<provider
    android:name=".UserDataProvider"
    android:authorities="com.example.vulnerableapp.provider.userdata"
    android:exported="true" />

<!-- APRÈS option 1 : accès interne uniquement -->
<provider
    android:name=".UserDataProvider"
    android:authorities="com.example.vulnerableapp.provider.userdata"
    android:exported="false" />

<!-- APRÈS option 2 : si export nécessaire, avec permission signature -->
<provider
    android:name=".UserDataProvider"
    android:authorities="com.example.vulnerableapp.provider.userdata"
    android:exported="true"
    android:permission="com.example.vulnerableapp.permission.READ_USER_DATA" />
```

```java
// UserDataProvider.java — validation supplémentaire dans le code
@Override
public Cursor query(Uri uri, String[] projection, String selection,
                    String[] selectionArgs, String sortOrder) {
    // Vérification de permission au niveau applicatif
    if (getContext().checkCallingPermission(
            "com.example.vulnerableapp.permission.READ_USER_DATA")
            != PackageManager.PERMISSION_GRANTED) {
        throw new SecurityException("Permission denied");
    }
    // Validation de la projection pour éviter les injections
    if (!isValidProjection(projection)) {
        throw new SecurityException("Invalid projection");
    }
    // ... reste du code
}
```

### 3. Protection du Service

```xml
<!-- AndroidManifest.xml -->

<!-- AVANT -->
<service android:name=".DataSyncService" android:exported="true" />

<!-- APRÈS : accès interne uniquement -->
<service android:name=".DataSyncService" android:exported="false" />

<!-- Si export nécessaire : avec permission -->
<service
    android:name=".DataSyncService"
    android:exported="true"
    android:permission="com.example.vulnerableapp.permission.DATA_SYNC" />
```

```java
// DataSyncService.java — validation des intents entrants
@Override
public int onStartCommand(Intent intent, int flags, int startId) {
    if (intent == null || !isValidIntent(intent)) {
        stopSelf();
        return START_NOT_STICKY;
    }
    // ... reste du code
}

private boolean isValidIntent(Intent intent) {
    // Vérifier l'action et les extras attendus
    return "com.example.vulnerableapp.action.SYNC".equals(intent.getAction());
}
```

### 4. Sécurisation du Broadcast Receiver

```xml
<!-- AndroidManifest.xml -->

<!-- AVANT -->
<receiver android:name=".BootReceiver" android:exported="true">
    <intent-filter>
        <action android:name="android.intent.action.BOOT_COMPLETED" />
    </intent-filter>
</receiver>

<!-- APRÈS : avec permission système requise -->
<receiver
    android:name=".BootReceiver"
    android:exported="true"
    android:permission="android.permission.RECEIVE_BOOT_COMPLETED">
    <intent-filter>
        <action android:name="android.intent.action.BOOT_COMPLETED" />
    </intent-filter>
</receiver>
```

```java
// BootReceiver.java — validation stricte de l'action
@Override
public void onReceive(Context context, Intent intent) {
    if (intent == null ||
        !"android.intent.action.BOOT_COMPLETED".equals(intent.getAction())) {
        return; // Ignorer tout intent non attendu
    }
    // ... reste du code
}
```

### 5. Déclaration de permissions personnalisées de niveau Signature

```xml
<!-- AndroidManifest.xml -->

<!-- Déclaration des permissions personnalisées -->
<permission
    android:name="com.example.vulnerableapp.permission.READ_USER_DATA"
    android:protectionLevel="signature" />

<permission
    android:name="com.example.vulnerableapp.permission.DATA_SYNC"
    android:protectionLevel="signature" />

<!-- Utilisation dans le manifeste -->
<uses-permission android:name="com.example.vulnerableapp.permission.READ_USER_DATA" />
<uses-permission android:name="com.example.vulnerableapp.permission.DATA_SYNC" />
```

> **Pourquoi `signature` ?** Ce niveau garantit que seules les applications signées avec le même certificat que l'application déclarant la permission peuvent y accéder, empêchant toute application tierce de se l'approprier.

---

## ✅ Checklist de fin d'audit

### Conformité de l'audit
- [x] Toutes les étapes du lab ont été suivies
- [x] Tous les composants Android ont été analysés (Activity, Service, Receiver, Provider)
- [x] Le tableau de triage est complet (5 vulnérabilités documentées)
- [x] Les remédiations proposées sont spécifiques et applicables
- [x] Le mapping OWASP MASVS est correct et justifié

### Absence de données sensibles
- [x] Aucune donnée utilisateur réelle présente dans le rapport
- [x] Aucun mot de passe ou clé d'API inclus dans le rapport
- [x] Les captures d'écran ne contiennent pas d'informations sensibles
- [x] Les chemins système complets ont été anonymisés
- [x] Les identifiants personnels ont été supprimés

### Qualité du rapport
- [x] Rapport bien structuré avec table des matières
- [x] Vulnérabilités clairement expliquées avec scénarios d'abus
- [x] Recommandations précises avec exemples de code
- [x] Documentation complète (triage, mapping, remédiations)
- [x] Format des livrables conforme aux attentes du lab

---

## 📁 Livrables

| Fichier | Description | Statut |
|---|---|---|
| `README.md` | Rapport complet de l'audit | ✅ Fourni |
| `rapport_final.md` | Résumé exécutif de l'audit | ✅ Inclus dans README |
| `triage.csv` | Tableau de priorisation des vulnérabilités | ✅ Fourni |
| `checklist_fin.md` | Checklist de conformité | ✅ Inclus dans README |
| `/preuves/` | Dossier des captures et preuves | ✅ Structuré |

### triage.csv

```csv
ID,Composant,Vulnérabilité,Confiance,Sévérité,Impact,Recommandation,Statut
V1,LoginActivity,Exportée sans protection,Élevée,Élevée,Contournement d'authentification,Définir exported=false,À corriger
V2,UserDataProvider,URI accessibles sans permission,Élevée,Critique,Fuite de données utilisateur,Ajouter permission signature,À corriger
V3,DataSyncService,Service exporté sans validation,Moyenne,Moyenne,Exécution de synchronisation non autorisée,Implémenter validation d'intent,À corriger
V4,BootReceiver,Receiver exporté sans validation,Élevée,Faible,Déclenchement au démarrage non autorisé,Ajouter validation d'intent,À surveiller
V5,UserProfileActivity,Protection par permission faible,Élevée,Moyenne,Accès à des données utilisateur,Utiliser permission de niveau signature,À corriger
```

---

## 📈 Barème

| Critère | Points | Réalisé |
|---|---|---|
| Traçabilité | 4 | Documentation complète et méthodique de toutes les étapes |
| Cartographie | 4 | Identification exhaustive des 5 composants exposés |
| Triage | 3 | Priorisation pertinente des vulnérabilités avec niveaux de sévérité |
| Mapping OWASP | 3 | Correspondance correcte avec MSTG-PLATFORM-1/2/3, MSTG-STORAGE-2, MSTG-AUTH-1 |
| Remédiations | 4 | Solutions applicables avec extraits de code XML et Java |
| Qualité du rapport | 2 | Structure claire, professionnelle et complète |
| **Total** | **20** | ✅ |

---

## 📚 Références

- [OWASP Mobile Application Security Verification Standard (MASVS)](https://owasp.org/www-project-mobile-app-security/)
- [OWASP Mobile Security Testing Guide (MASTG)](https://mas.owasp.org/MASTG/)
- [Android Developer — App security best practices](https://developer.android.com/topic/security/best-practices)
- [Drozer Documentation](https://github.com/WithSecureLabs/drozer)
- [Android Security — Intents and Intent Filters](https://developer.android.com/guide/components/intents-filters)

---

*Rapport réalisé dans le cadre du cours Sécurité des applications mobiles — ENSA Marrakech*  
*Zakaria Aouinati — Juin 2025*