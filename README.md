ansible-vault
=============

Ce rôle Ansible démontre l'utilisation d'**Ansible Vault** pour gérer des secrets de manière sécurisée. Il crée un utilisateur applicatif avec un mot de passe chiffré via Vault, puis déploie un fichier de configuration contenant des secrets sur les hôtes cibles.

Fonctionnalités
---------------

- Vérification de la connectivité des hôtes
- Création d'un groupe et d'un utilisateur applicatif avec mot de passe chiffré (SHA-512)
- Création du répertoire de configuration avec les bonnes permissions
- Déploiement d'un fichier de configuration généré depuis un template Jinja2
- Vérification du contenu du fichier de configuration déployé

Prérequis
---------

- Ansible 2.9+
- `ansible-vault` disponible (inclus dans ansible-core)
- Un fichier de vault ou un mot de passe vault pour déchiffrer les secrets

Variables
---------

Les variables suivantes sont définies dans `defaults/main.yml` et peuvent être surchargées :

| Variable | Valeur par défaut | Description |
|---|---|---|
| `nom_application` | `MonAppSecurisee` | Nom de l'application |
| `environnement` | `production` | Environnement de déploiement |
| `mode_debug` | `false` | Activation du mode debug |
| `repertoire_config` | `/etc/monapp` | Chemin du répertoire de configuration |
| `nom_utilisateur_app` | `appuser` | Nom de l'utilisateur système créé |
| `nom_groupe_app` | `appgroup` | Nom du groupe système créé |
| `mot_de_passe_utilisateur` | *(chiffré Vault)* | Mot de passe de l'utilisateur (obligatoirement chiffré avec `ansible-vault`) |

Les variables suivantes sont attendues (définies dans `vars/main.yml` ou via Vault) :

| Variable | Description |
|---|---|
| `db_utilisateur` | Utilisateur base de données |
| `db_mot_de_passe` | Mot de passe base de données (Vault) |
| `api_key` | Clé d'API (Vault) |
| `auth_token` | Token d'authentification (Vault) |
| `admin_mot_de_passe` | Mot de passe administrateur (Vault) |

> **Important :** `mot_de_passe_utilisateur` doit être chiffré avec `ansible-vault encrypt_string`. Le filtre `| string` est nécessaire avant `password_hash` pour convertir le type `AnsibleVaultEncryptedUnicode`.

Chiffrer une variable avec Vault
---------------------------------

```bash
ansible-vault encrypt_string 'monmotdepasse' --name 'mot_de_passe_utilisateur'
```

Dépendances
-----------

Aucune dépendance sur d'autres rôles.

Exemple de playbook
--------------------

```yaml
- hosts: all
  become: true
  roles:
    - ansible-vault
```

Exécution avec mot de passe Vault
-----------------------------------

```bash
# Saisie interactive du mot de passe
ansible-playbook playbook.yaml --ask-vault-pass

# Utilisation d'un fichier contenant le mot de passe
ansible-playbook playbook.yaml --vault-password-file ~/.vault_pass
```

Licence
-------

BSD
