# Fiche d'accès — serveur maison d'Hamza

*À l'intention de toute IA ou personne qui aide Hamza avec son serveur. État vérifié le 3 décembre 2026. Aucun mot de passe ne figure dans cette fiche — ils appartiennent à Hamza et ne se demandent pas en clair.*

## La machine

- **Quoi** : ancien MacBook (2020, puce T2) converti en serveur maison, installé le 20 novembre 2026
- **Système** : Ubuntu Server 26.04.1 LTS (console texte, aucun bureau graphique), noyau T2 `7.3.5-1-t2-resolute`
- **Nom d'hôte** : `serveur`
- **Processeur / mémoire / disque** : Intel Core i5-1030NG7 (8 fils), ~8 Go de RAM, SSD 228 Go (189 Go libres au 3 déc. 2026)
- **Utilisateur** : `volcan` (administrateur par `sudo` — le mot de passe sudo est celui d'Hamza, il n'est pas dans cette fiche)
- Le groupe `docker` est accessible à `volcan` sans sudo — l'accès Docker équivaut à un accès complet à la machine.

## Réseau

- **Wi-Fi maison** : « Mizller Home » (routeur Nokia WiFi Beacon 3.1 fourni par EBOX ; administration à `http://192.168.18.1`, utilisateur `admin`, mot de passe sur l'étiquette du routeur)
- **Adresse locale (LAN)** : `192.168.18.9` (interface `wlp115s0f0`)
- **Tailscale** : `100.81.244.61` (nom d'appareil : `serveur`, dans le tailnet d'Hamza) — c'est la voie d'accès normale depuis l'extérieur de la maison.

## Se connecter (SSH, port 22)

Depuis le Mac d'Hamza (sa clé y est déjà autorisée) :

```
ssh volcan@100.81.244.61        # via Tailscale, de partout
ssh volcan@192.168.18.9         # depuis la maison seulement
```

- Authentification par clé uniquement pour les clés ci-dessous ; sinon, mot de passe de `volcan` (Hamza seulement).
- **Ne jamais ouvrir le port 22 sur Internet** : l'accès passe par Tailscale, point.

## Clés SSH autorisées (au 3 déc. 2026)

| Étiquette | Empreinte SHA256 | À qui |
|---|---|---|
| `macbook-mizzler` | `NvPj1gU33wvvxnQ81Hl3EflaW5U3TygPwvRD+erbiQI` | Le Mac d'Hamza |
| `hatch` | `YxYvtLI7SxNstSQ3OlaOpes4djB31HqMBmkK6sYdYcU` | Cosmo (l'assistant Muse d'Hamza), accès vérifié le 3 déc. 2026 |

**Ajouter la clé d'une nouvelle IA** (une clé distincte par IA, jamais une clé partagée) — depuis le Mac d'Hamza, en remplaçant la clé publique et l'étiquette :

```
ssh volcan@100.81.244.61 "mkdir -p ~/.ssh && chmod 700 ~/.ssh && echo 'CLE_PUBLIQUE etiquette' >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

**Révoquer un accès** : sur le serveur, retirer la ligne correspondante de `~/.ssh/authorized_keys` — les autres accès ne sont pas affectés.

## Ce qui roule sur le serveur (au 3 déc. 2026)

Conteneurs Docker :

- `adguardhome` — AdGuard Home (bloqueur de pubs par DNS) ; le port DNS 53 écoute sur la machine. Il est installé et en marche (vérifié le 3 déc. 2026 : un domaine de pub est bloqué, un domaine normal répond) ; ce qui reste à faire pour bloquer sur tout le réseau, c'est pointer le DNS des appareils vers `192.168.18.9`. Sur le routeur Nokia Beacon 3.1, ce réglage existe dans l'appli Nokia WiFi : Réglages → Avancé → DNS → Personnalisé, DNS principal = `192.168.18.9` (DNS secondaire : le laisser vide — un secondaire public contournerait le filtrage quand il est utilisé).
- `iptv-catalogue` — service du projet IPTV d'Hamza, port 8443
- `iptv-tunnel` — tunnel Cloudflare (cloudflared) pour le projet IPTV
- `iptv-dev` — environnement de développement IPTV

Autres ports en écoute : 22 (SSH), 53 (DNS AdGuard), 8080, 8443 (iptv-catalogue), 631 (impression CUPS, local).

## Règles pour toute IA qui intervient

1. Une clé SSH par IA ; ne jamais réutiliser la clé d'une autre IA ni celle du Mac d'Hamza.
2. Ne pas demander le mot de passe de `volcan` à Hamza dans un clavardage — les opérations `sudo` se font avec lui ou pas du tout.
3. Accès par Tailscale seulement ; ne pas exposer de port sur Internet (sauf les tunnels déjà en place pour le projet IPTV).
4. Avant une modification importante : dire à Hamza ce qui va changer ; les changements doivent rester réversibles.
