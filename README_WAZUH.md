# 🛡️ Wazuh + Suricata — Dashboard de sécurité sur Kali Linux

SIEM complet avec détection d'intrusion, alertes Discord et dashboard visuel.

---

## 📦 Ce que ça fait
- **Suricata** : détection d'intrusion en temps réel (IDS)
- **Wazuh Manager** : collecte et analyse les logs de sécurité
- **Wazuh Indexer** : base de données des alertes (OpenSearch)
- **Wazuh Dashboard** : interface visuelle accessible sur `https://localhost`
- **Alertes Discord** : chaque alerte Suricata envoyée sur Discord via webhook

---

## 1️⃣ Installation Suricata

```bash
# Installer
sudo apt-get install -y suricata

# Mettre à jour les règles
sudo suricata-update

# Trouver son interface réseau
ip a | grep -E "^[0-9]+:" | grep -v lo

# Lancer Suricata (remplacer wlan0 par ton interface)
sudo suricata -c /etc/suricata/suricata.yaml -i wlan0

# Voir les alertes en temps réel
sudo tail -f /var/log/suricata/fast.log
```

### Règles personnalisées

```bash
sudo nano /etc/suricata/rules/custom.rules
```

Coller :
```
alert tcp any any -> $HOME_NET any (msg:"SCAN Port Scan détecté"; flags:S; threshold: type both, track by_src, count 20, seconds 3; sid:1000001; rev:1;)
alert tcp any any -> $HOME_NET 22 (msg:"BRUTEFORCE SSH tentative suspecte"; threshold: type both, track by_src, count 5, seconds 60; sid:1000002; rev:1;)
alert icmp any any -> $HOME_NET any (msg:"ICMP Ping flood détecté"; threshold: type both, track by_src, count 10, seconds 2; sid:1000003; rev:1;)
alert tcp any any -> $HOME_NET 4444 (msg:"SUSPECT Connexion port 4444 Metasploit"; sid:1000004; rev:1;)
alert dns any any -> any any (msg:"DNS Requête suspecte"; dns.query; content:".ru"; sid:1000005; rev:1;)
```

Puis ajouter dans `/etc/suricata/suricata.yaml` sous `rule-files:` :
```yaml
rule-files:
  - suricata.rules
  - custom.rules
```

---

## 2️⃣ Alertes Discord pour Suricata

### Script — `suricata_discord.sh`

```bash
#!/bin/bash
WEBHOOK="METS_TON_WEBHOOK_ICI"
LOG="/var/log/suricata/fast.log"
LAST_FILE="/tmp/suricata_last_line"

[ ! -f "$LAST_FILE" ] && wc -l < "$LOG" > "$LAST_FILE"

LAST=$(cat "$LAST_FILE")
CURRENT=$(wc -l < "$LOG")

if [ "$CURRENT" -gt "$LAST" ]; then
    sed -n "$((LAST + 1)),${CURRENT}p" "$LOG" | while read -r line; do
        TIMESTAMP=$(echo "$line" | awk '{print $1, $2}')
        MSG=$(echo "$line" | grep -oP '\[.*?\].*' | head -1)
        SRC=$(echo "$line" | grep -oP '\d+\.\d+\.\d+\.\d+:\d+' | head -1)
        DST=$(echo "$line" | grep -oP '\d+\.\d+\.\d+\.\d+:\d+' | tail -1)

        curl -s -X POST "$WEBHOOK" \
          -H "Content-Type: application/json" \
          -d "{\"embeds\":[{\"title\":\"🚨 Suricata — Alerte !\",\"color\":15158332,\"fields\":[{\"name\":\"⏰ Heure\",\"value\":\"$TIMESTAMP\",\"inline\":true},{\"name\":\"🔍 Alerte\",\"value\":\"$MSG\",\"inline\":false},{\"name\":\"📡 Source\",\"value\":\"$SRC\",\"inline\":true},{\"name\":\"🎯 Destination\",\"value\":\"$DST\",\"inline\":true}]}]}"
    done
    echo "$CURRENT" > "$LAST_FILE"
fi
```

### Installation du timer (vérifie toutes les 30 secondes)

```bash
sudo chmod +x /usr/local/bin/suricata_discord.sh

sudo nano /etc/systemd/system/suricata-discord.service
```
Coller :
```
[Unit]
Description=Suricata alertes Discord

[Service]
Type=oneshot
ExecStart=/usr/local/bin/suricata_discord.sh
User=root
```
```bash
sudo nano /etc/systemd/system/suricata-discord.timer
```
Coller :
```
[Unit]
Description=Check alertes Suricata toutes les 30s

[Timer]
OnBootSec=30s
OnUnitActiveSec=30s

[Install]
WantedBy=timers.target
```
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now suricata-discord.timer
```

---

## 3️⃣ Installation Wazuh complet

### Ajouter le dépôt Wazuh

```bash
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | \
  gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg --import
chmod 644 /usr/share/keyrings/wazuh.gpg
echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" | \
  tee /etc/apt/sources.list.d/wazuh.list
apt-get update
```

### Installer les composants

```bash
sudo apt-get install -y wazuh-manager wazuh-indexer wazuh-dashboard
```

### Générer les certificats (chaîne CA complète)

```bash
# Dossier wazuh-indexer
sudo mkdir -p /etc/wazuh-indexer/certs

# CA racine
sudo openssl genrsa -out /etc/wazuh-indexer/certs/root-ca-key.pem 2048
sudo openssl req -new -x509 -sha256 \
  -key /etc/wazuh-indexer/certs/root-ca-key.pem \
  -out /etc/wazuh-indexer/certs/root-ca.pem \
  -days 365 -subj "/CN=root-ca/O=wazuh"

# Certificat indexer signé par la CA
sudo openssl genrsa -out /etc/wazuh-indexer/certs/indexer-key.pem 2048
sudo openssl req -new -key /etc/wazuh-indexer/certs/indexer-key.pem \
  -out /etc/wazuh-indexer/certs/indexer.csr -subj "/CN=localhost/O=wazuh"
sudo openssl x509 -req -sha256 -days 365 \
  -in /etc/wazuh-indexer/certs/indexer.csr \
  -CA /etc/wazuh-indexer/certs/root-ca.pem \
  -CAkey /etc/wazuh-indexer/certs/root-ca-key.pem -CAcreateserial \
  -out /etc/wazuh-indexer/certs/indexer.pem

# Certificat admin signé par la CA
sudo openssl genrsa -out /etc/wazuh-indexer/certs/admin-key.pem 2048
sudo openssl req -new -key /etc/wazuh-indexer/certs/admin-key.pem \
  -out /etc/wazuh-indexer/certs/admin.csr -subj "/CN=admin/O=wazuh"
sudo openssl x509 -req -sha256 -days 365 \
  -in /etc/wazuh-indexer/certs/admin.csr \
  -CA /etc/wazuh-indexer/certs/root-ca.pem \
  -CAkey /etc/wazuh-indexer/certs/root-ca-key.pem -CAcreateserial \
  -out /etc/wazuh-indexer/certs/admin.pem

sudo chown -R wazuh-indexer:wazuh-indexer /etc/wazuh-indexer/certs/
sudo chmod 640 /etc/wazuh-indexer/certs/*.pem

# Dossier wazuh-dashboard
sudo mkdir -p /etc/wazuh-dashboard/certs
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/wazuh-dashboard/certs/dashboard-key.pem \
  -out /etc/wazuh-dashboard/certs/dashboard.pem -subj "/CN=localhost"
sudo cp /etc/wazuh-indexer/certs/root-ca.pem /etc/wazuh-dashboard/certs/root-ca.pem
sudo chown -R wazuh-dashboard:wazuh-dashboard /etc/wazuh-dashboard/certs/
sudo chmod 640 /etc/wazuh-dashboard/certs/*.pem
```

### Configurer admin_dn

```bash
sudo nano /etc/wazuh-indexer/opensearch.yml
```

Ajouter / modifier :
```yaml
plugins.security.authcz.admin_dn:
  - "CN=admin,O=wazuh"
  - "O=wazuh,CN=admin"
```

### Démarrer les services

```bash
sudo systemctl enable --now wazuh-manager
sudo systemctl enable --now wazuh-indexer
sleep 20

# Initialiser la sécurité OpenSearch
sudo /usr/share/wazuh-indexer/plugins/opensearch-security/tools/securityadmin.sh \
  -cd /etc/wazuh-indexer/opensearch-security/ \
  -icl -nhnv \
  -cacert /etc/wazuh-indexer/certs/root-ca.pem \
  -cert /etc/wazuh-indexer/certs/admin.pem \
  -key /etc/wazuh-indexer/certs/admin-key.pem \
  -h 127.0.0.1 -p 9200

# Démarrer le dashboard
sudo systemctl enable --now wazuh-dashboard
sleep 60

# Redémarrer le manager pour activer l'API
sudo /var/ossec/bin/wazuh-control restart
```

---

## 4️⃣ Accès au dashboard

Ouvrir dans le navigateur :
```
https://localhost
```

- **Login :** `admin`
- **Mot de passe :** `admin`

Puis aller dans **Dashboard Management → Server APIs** et configurer :

| Champ | Valeur |
|-------|--------|
| Host | `https://localhost` |
| Port | `55000` |
| Username | `wazuh-wui` |
| Password | `wazuh-wui` |

---

## 🛠️ Commandes utiles

```bash
# Démarrer Wazuh
sudo /var/ossec/bin/wazuh-control start

# Arrêter Wazuh
sudo /var/ossec/bin/wazuh-control stop

# Voir alertes Wazuh en temps réel
sudo tail -f /var/ossec/logs/alerts/alerts.log

# Voir alertes Suricata en temps réel
sudo tail -f /var/log/suricata/fast.log

# Vérifier les services
sudo systemctl status wazuh-manager
sudo systemctl status wazuh-indexer
sudo systemctl status wazuh-dashboard

# Logs dashboard
journalctl -u wazuh-dashboard -n 30
```

---

## ⚠️ Avertissement

Ces outils sont conçus pour surveiller **ton propre réseau et système uniquement**. Ne les utilise jamais sur des réseaux ou systèmes qui ne t'appartiennent pas.
