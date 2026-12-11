J'aime bien avoir un resolver DNS local, avec les protections qui vont avec :
- Cache local efficace, réduit les appels de résolution inutiles
- On ne passe pas par le DNS décidé par le FAI
- Les requêtes DNS sont chiffrée, très difficile de voir quels sites je consulte

Voici les étapes, les confs et les gotchas pour me faciliter la vie.

Sources principales : 
- https://how2.sh/posts/how-to-setup-dns-over-https-with-unbound/
- https://discussion.fedoraproject.org/t/changing-dns-server/94776
# Setup

## Installation

```sh
# Install
sudo dnf install -y unbound
# Verifier installation
sudo unbound -V

# Backup de la conf par défaut
sudo cp /etc/unbound/unbound.conf /etc/unbound/unbound.conf.bak
```
## Configuration

### Unbound
1. Écrire le fichier de conf `/etc/unbound/unbound.conf`.
	Max de sécurité (TLS, validation) et des DNS qui bloquent les malware.
2. Valider la conf `sudo unbound-checkconf`
#### Conf file
```conf
server: 
    # Network settings
    interface: 127.0.0.1
    port: 53
    do-ip4: yes
    do-ip6: yes
    do-udp: yes
    do-tcp: yes

    # Access control - only local queries
    access-control: 127.0.0.0/8 allow
    access-control: ::1/128 allow
    access-control: 0.0.0.0/0 refuse
    access-control: ::/0 refuse

    # Privacy and security
    hide-identity: yes
    hide-version: yes
    harden-glue: yes
    harden-dnssec-stripped: yes
    harden-referral-path: yes
    use-caps-for-id: yes
    qname-minimisation: yes

    # DNSSEC validation
    auto-trust-anchor-file: "/var/lib/unbound/root.key"
    # Fix trust anchor file not found
    chroot: ""

    # Performance tuning
    num-threads: 2
    msg-cache-slabs: 4
    rrset-cache-slabs: 4
    infra-cache-slabs: 4
    key-cache-slabs: 4
    msg-cache-size: 64m
    rrset-cache-size: 128m
    cache-min-ttl: 300
    cache-max-ttl: 86400
    prefetch: yes
    prefetch-key: yes
    serve-expired: yes
    serve-expired-ttl: 86400

    # TLS settings for outgoing connections
    tls-cert-bundle: "/etc/ssl/certs/ca-certificates.crt"

    # Logging (set verbosity to 0 for production)
    verbosity: 1
    log-queries: no
    logfile: ""
    use-syslog: yes

# Forward all queries over TLS
forward-zone:
    name: "."
    forward-tls-upstream: yes

    # Quad9 DNS (primary)
    forward-addr: 9.9.9.9@853#dns.quad9.net
    forward-addr: 149.112.112.112@853#dns.quad9.net
    forward-addr: 2620:fe::fe@853#dns.quad9.net
    forward-addr: 2620:fe::9@853#dns.quad9.net

    # Cloudflare DNS (fallback)
    forward-addr: 1.1.1.2@853#cloudflare-dns.com
    forward-addr: 1.0.0.2@853#cloudflare-dns.com
    forward-addr: 2606:4700:4700::1112@853#cloudflare-dns.com
    forward-addr: 2606:4700:4700::1002@853#cloudflare-dns.com
    
    # Google DNS (fallback)
    # forward-addr: 8.8.8.8@853#dns.google
    # forward-addr: 8.8.4.4@853#dns.google

# Allow unbound-control sats & stats_noreset commands
remote-control:
    control-enable: yes
```
### Systemd-resolved

Forcer le resolver système systemd-resolved à utiliser unbound, sinon il le bypass et ça sert à rien ! La conf `/etc/resolv.conf` est gérée par le système et se reset, la modifier ne fonctionne pas, il faut la surcharger avec un drop-in dans `/etc/systemd/resolved.conf.d`.
1. Créer un ficher `/etc/systemd/resolved.conf.d/local-dns.conf` (le nom importe peu, tant qu'il est à ce chemin)
2. Indiquer les namespace DNS, avec celle d'unbound en premier (`127.0.0.1`)
```conf
# Unbound local
DNS=127.0.0.1
# Fallback to Quad9 & Cloudflare
FallbackDNS=9.9.9.9 149.112.112.112 1.1.1.2 1.0.0.2
```
3.  Restart le service
```shell
sudo systemctl restart systemd-resolved
```
4. Vérifier avec `resolvectl status` que le resolver redirige bien vers le DNS local
# Finalisation

#### Démarrer et vérifier Unbound.
```shell
# Check config syntax
sudo unbound-checkconf
# Expected: unbound-checkconf: no errors in /etc/unbound/unbound.conf

# Fetch root trust anchor for DNSSEC
sudo unbound-anchor -a /var/lib/unbound/root.key || true

# Start Unbound
sudo systemctl enable --now unbound

# Verify it is running
sudo systemctl status unbound

# Test DNS resolution (explicit unbound)
dig @127.0.0.1 example.com
# Test DNS resolution (default)
dig example.com

# Test DNSSEC validation (explicit unbound)
dig @127.0.0.1 example.com +dnssec
# Test DNSSEC validation (default)
dig example.com +dnssec
# Should show RRSIG records

# Test a known DNSSEC failure (explicit unbound)
dig @127.0.0.1 dnssec-failed.org
# Test a known DNSSEC failure (default)
dig dnssec-failed.org
# Should return SERVFAIL (validation failure = working DNSSEC)

# Check cache statistics (only if control-enable: yes in Unbound conf)
sudo unbound-control stats_noreset | grep -E "total.num|cache.count"
```

#### Vérifier le chiffrage.
```shell
# Terminal 1: Watch for plaintext DNS
sudo tcpdump -i any port 53 and not host 127.0.0.1 -c 5

# Terminal 2: Make a DNS query
dig google.com

# If DoT is working, tcpdump should show NO packets
# All DNS traffic goes over port 853 (TLS)

# Verify upstream connection is TLS
sudo tcpdump -i any port 853 -c 5
# Should show TCP connections to 1.1.1.1:853 and 1.0.0.1:853
```

# Troubleshooting

## Bloquage SELinux

Security-Enhanced Linux (SELinux) est un système de sécurité qui peut empêcher l'accès à certains fichiers par le service Unbound et l'empêcher de faire son job.
Si c'est le cas, [passer en mode permissif](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/8/html/using_selinux/changing-selinux-states-and-modes_using-selinux) pour laisser passer les opération (avec warning quand même).
- Ajouter `SELINUX=permissive` dans la conf `/etc/selinux/config`
- Reboot
## Hierarchie DNS avec systemd-resolved

systemd-resolved query tous les DNS listés dans sa conf en parallèle, si on en met plusieurs, on va laisser filtrer des requêtes qui ne passent pas par Unbound...
En plus le FallbackDNS ne fonctionne pas vraiment comme on l'imagine, si les DNS normaux ne marchent pas, systemd-resolved ne les utilise pas. C'est là au cas où aucun DNS classique n'est trouvé dans la conf.
Donc si Unbound est off, on retourne sur le DNS de base, soit celui du FAI.

Le seul moyen d'avoir un vrai contrôle dessus serait de ne pas utiliser systemd-resolved tout court. A voir un de ces jours si besoin de plus de sécurité / problèmes avec Unbound.