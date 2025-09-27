# Création d’attribut utilisateur dans Active Directory (ADDS)


Ce projet documente la procédure pour ajouter un attribut personnalisé au schéma Active Directory.


## 🛠 Objectif
Ajouter un attribut personnalisé au schéma Active Directory pour les objets utilisateur.

## ⚙️ Étapes détaillées

### 1. Enregistrement du module schéma
```cmd
regsvr32 schmmgmt.dll

### 2. Lancement de la console MMC
    - Démarrer > Rechercher > mmc.exe
    - Fichier > Ajouter/Supprimer un composant logiciel enfichable
    - Ajouter Schéma Active Directory
    
### 3. Création de l'attribut
    - Clic droit sur Attribut > Créer
⚠️ Attention: une fois créée, l'attribut ne pourra plus être supprimé, seulement désactivé

### 4. Génération de l'ID X500 unique
    - utiliser un script pour générer un identifiant X500
    - Syntaxe: chaîne unicode
    
### 5. Liaison à la classe user
    - Aller dans Classes > user > Propriétés
    - Onglet Attributs > Ajouter le nouvel attribut (ex: sanlogIT_ID)
        
### 6. Vérification
    - Redemarrer le service Services de Domaine Active Directory
    - Créer un nouvel utilisateur
    - Activer l'affichage avancé de ADDS
    - Vérifier que l'attribut apparaît "Non défini"
    
### 7. Configuration de l'attribut 
    - Longueur minimale: 11 caractères (prévu lors de la création du code X500)
    - Longueur maximale: 16 caractères ( Idem, prévu ...)
    -Exemple d'identifiant : 270920251969 (Date + Année de naissance user)
    
### 8. Commande PowerShell de vérification

    Get-ADUser -Identity Asan -Properties “SanlogIT_ID”
    
## 📁 Fichier source

Ce document est issu du fichier : creation_attribut_utilisateur.docx
