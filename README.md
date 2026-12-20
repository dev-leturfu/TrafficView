# TrafficView

© 2026 [LeTurfu](https://www.leturfu.com/)

Voir en direct ce que chaque application de Windows envoie et reçoit sur Internet, y compris le contenu des requêtes HTTPS.

## Nouveautés 1.4.2

- **Bouton Copier dans le détail d'une requête** : un bouton Copier, à côté de la recherche, copie tout le texte de l'onglet affiché — Requête envoyée, Réponse reçue, Hexadécimal ou Jetons.
- **Sélection à la souris limitée à la case** : en sélectionnant du texte dans le détail puis en glissant jusqu'en bas, la sélection reste dans l'onglet et n'attrape plus la liste des requêtes derrière.

## Nouveautés 1.4.1

- **Requêtes BlueStacks qui ne s'effacent plus** : lors d'une capture sur une instance Android (très bavarde en connexions), les requêtes déjà déchiffrées pouvaient disparaître de l'écran au bout d'environ une minute. C'est corrigé : l'élagage automatique ne borne plus que la liste des connexions et conserve les requêtes capturées.

## Nouveautés 1.4.0

- **Catalogue de services et détection de malwares** : la petite liste de ports codée en dur est remplacée par la base officielle IANA (plus de 6000 services), avec des noms clairs pour les ports courants (RDP, PostgreSQL, Redis, SSH…). Surtout, les **ports par défaut de chevaux de Troie et de portes dérobées connus** sont repérés : un badge ⚠ apparaît sur la connexion, et le filtre `is:malware` les isole d'un coup.
- **Thèmes personnalisés** : en plus des 4 thèmes et de la couleur d'accent, vous choisissez maintenant une **couleur de fond** (sur base sombre ou claire) et toute l'interface s'y accorde — les gris se teintent, tandis que le vert, l'orange et le rouge des alertes restent lisibles.
- **Anglais en choix de langue** : un sélecteur Français / English dans Outils → Apparence. Toute l'interface est traduite — menus, onglets, bandeaux, réglages, infobulles et les tutoriels d'aide. Le français reste par défaut, le basculement est instantané.

## Nouveautés 1.3.7

- **Installation des mises à jour fiable** : le remplacement de l'exécutable échouait parfois (« fichier utilisé par un autre processus »). L'installation attend maintenant la fermeture de l'app avant de remplacer l'exe.
- **Firefox** : consignes plus claires après « Déchiffrer Firefox » (il suffit de rouvrir Firefox ; « Déchiffrer HTTPS » est dans la fenêtre principale).

## Nouveautés 1.3.6

- **Firefox : le réglage ne « saute » plus** : le bouton « Déchiffrer Firefox » écrivait le réglage de façon malformée, et Firefox le perdait au redémarrage. C'est corrigé, le réglage tient dans la durée.
- **Consignes plus claires** : après « Déchiffrer Firefox », pensez à fermer complètement Firefox puis à le rouvrir (il ne lit le réglage qu'au démarrage).

## Nouveautés 1.3.5

- **Firefox : les sites refusés sont réessayés** : « Déchiffrer Firefox » efface la liste « ne pas déchiffrer », donc un site refusé avant que Firefox soit prêt est de nouveau déchiffré.

## Nouveautés 1.3.4

- **Déchiffrement de Firefox plus fiable** : le réglage de Firefox n'est plus perdu s'il était ouvert au moment de l'activation, et le bouton « Firefox ✓ » reflète maintenant le vrai état.

## Nouveautés 1.3.3

- **Assistant BlueStacks plus lisible** : la fenêtre est plus large et les boutons d'action de chaque instance tiennent sur une seule ligne.
- **Firefox mieux expliqué** : messages guidés après « Installer / Déchiffrer Firefox » et nouvel article d'aide dédié.

## Nouveautés 1.3.2

- **Déchiffrer Firefox dans BlueStacks** : TrafficView peut maintenant lire le trafic HTTPS de **Firefox** sur une instance Android. Les navigateurs vérifient le certificat dans leur propre moteur ; Firefox est le seul à pouvoir y faire confiance de façon **durable**. L'assistant l'explique (seul Firefox, pas Chrome), propose de **télécharger et installer Firefox** si besoin, puis un bouton **« Déchiffrer Firefox »** fait le reste — ensuite le proxy Android classique suffit.
- **Fiabilité** : plus de risque de laisser Windows sans Internet à la fermeture, vraie version dans l'export HAR, interception Frida plus robuste.

## Nouveautés 1.3.1

- **Sessions** : une session rouverte garde les requêtes **épinglées ★** et leurs notes.
- **Accents** : les sites plus anciens (ISO-8859-1 / Windows-1252) s'affichent correctement au lieu de « caf� », et les adresses encodées (`nom=d%C3%A9mo`) sont décodées à l'écran.
- **Clavier** : la touche Tab reste dans la fenêtre ouverte, le panneau de détail fermé ne capte plus le focus.
- **BlueStacks / Frida** : interception plus fiable et journal lisible.
- **Corrections** : téléchargement d'une mise à jour annulée, axe du graphique vide, « Modifier et renvoyer » avec un accent, détail d'un WebSocket, restauration du proxy Windows à la fermeture.

## Nouveautés 1.3.0

- **Nouvelles sources** : import d'un fichier **PCAP / PCAPNG**, réception des flux **IPFIX / NetFlow** d'un routeur, et choix de la **carte réseau** à écouter.
- **Réseau local** : nouvel onglet qui repère les appareils du réseau (nom, fabricant, adresse).
- **Favoris ☆** sur les applications et les hôtes, **listes noires d'IP ⛔** avec alerte, et plusieurs **thèmes** de couleurs.
- **Vue par destination** dans Applications, **PID copiables**, et **version du protocole** de chaque connexion (TLS 1.3, HTTP/2, QUIC…).
- **Nouveaux filtres** : réseau IP (`ip:192.168.1.0/24`), port local (`lport:`), port distant (`rport:`), protocole (`proto:`), PID (`pid:`), version (`ver:`). Un terme mal écrit est maintenant signalé sous la barre de filtre.
- **Plus rapide** : l'écran se rafraîchit 16 fois plus vite, même avec des milliers de requêtes.
- **Plus pratique** : tout le texte des listes se sélectionne à la souris, sans déborder sur les lignes voisines ; flèches ↑ ↓ pour passer d'une requête à l'autre ; onglet Connexions à côté d'Applications.
- **Corrections** : le bouton Outils, le dépliage des programmes, le marquage des requêtes, les serveurs injoignables (maintenant affichés avec leur cause) et les préférences de l'interface, désormais retenues.

## Nouveautés 1.2.0

- **Moins de connexions « Inconnu »** : les connexions très courtes (quelques millisecondes) sont maintenant rattachées au bon programme, grâce au journal réseau de Windows. Celles qui restent inconnues sont réessayées pendant 30 secondes.
- **Trafic local (127.0.0.1)** : les échanges entre programmes du même PC (serveurs de développement, API locales, adb, BlueStacks…) sont capturés eux aussi, sous l'appli qui ouvre la connexion. Filtre `ip:127.0.0.1` pour ne voir qu'eux ; réglage dans **Outils → Réseau**.
- **Icône de mise à jour** dans l'en-tête, avec la version installée : un clic ouvre un panneau qui recherche la dernière version, montre ses nouveautés et l'installe (téléchargement vérifié, progression, annulation possible). Une pastille verte signale une nouvelle version.
- **Correction** : TrafficView pouvait se figer (« ne répond pas ») peu après le lancement, notamment en cliquant sur la recherche de mise à jour.

## Nouveautés 1.1.2

- **Démarrage rapide** : un guide de première utilisation en 3 étapes (démarrer la capture → déchiffrer le HTTPS → brancher une appli), ouvert au premier lancement et disponible à tout moment via **Fichier → 🚀 Démarrage rapide**.
- **Assistants ✨ partout** : plus besoin de connaître la syntaxe.
  - *Assistant de condition* pour composer un filtre (champ → opérateur → valeur, ET/OU, aperçu en direct) — dans la barre de recherche, les règles et les points d'arrêt.
  - *Assistant d'en-têtes* et *assistant de corps* (JSON ou formulaire, avec Content-Type réglé automatiquement) dans « Modifier et renvoyer », plus un bouton pour **composer** et **copier** une commande cURL.
  - *Modèles de règles* prêts à l'emploi : bloquer les trackers courants, forcer un User-Agent, ajouter une autorisation, rediriger une API vers localhost, désactiver le cache, autoriser CORS.
- **Brancher un téléphone / appareil** : un assistant dédié (bouton jaune dans ⚙ Proxy) qui active l'accès réseau en un clic, affiche l'adresse et le port à saisir, et montre un **QR code** pour installer le certificat sur le téléphone.
- **BlueStacks** : badge d'état de capture par instance, bandeau de diagnostic (déchiffrement / QUIC / certificat / captures), indicateur des composants Frida, bouton pour reprendre le dernier mode, et étiquette du package en mode transparent.
- **Analyses arrêtées** regroupées dans un panneau repliable (résumé sur une ligne, liste défilante avec recherche, bouton « Tout reprendre »).
- **Bouton « Tout arrêter »** : quand le déchiffrement est actif, le bouton en haut arrête la capture **et** le déchiffrement, et détache BlueStacks (retour au réseau normal).
- Divers ajustements d'interface : barre de filtre repositionnée, en-tête rééquilibré, libellés et icônes plus clairs.

## Captures d'écran

![Écran principal — trafic en direct, applications et connexions](docs/screenshots/main.png)

![Toutes les requêtes HTTPS déchiffrées](docs/screenshots/requests.png)

![Assistant BlueStacks — certificat, root et modes de capture](docs/screenshots/bluestacks.png)

![Mise à jour en un clic depuis l'en-tête — nouveautés, installer et redémarrer](docs/screenshots/update.png)

![Catalogue de services et détection de malwares — noms IANA (RDP, PostgreSQL, Redis…) et badge ⚠ sur un port de cheval de Troie connu](docs/screenshots/services.png)

![Apparence — thèmes, couleur de fond personnalisée, et choix de la langue (Français / English)](docs/screenshots/appearance.png)

![L'interface en anglais](docs/screenshots/english.png)

## Installer et lancer

Téléchargez **`TrafficView.exe`** depuis la [dernière release](https://github.com/dev-leturfu/TrafficView/releases/latest) et lancez-le : Windows demande l'autorisation administrateur (obligatoire pour capturer les paquets).

Prérequis : Windows 10/11 64 bits et WebView2 Runtime (déjà présent sur Windows 11). Rien d'autre à installer : `TrafficView.exe` est un exe unique et autonome (.NET 10 est inclus dedans).

**Mises à jour** : TrafficView vérifie tout seul les nouvelles versions (10 s après le lancement, puis une fois par jour). Vous pouvez aussi la demander d'un clic sur le numéro de version en bas de la fenêtre, ou via le menu de l'icône dans la zone de notification. La mise à jour est téléchargée, vérifiée (SHA-256) puis installée automatiquement, après votre accord.

## Aide intégrée (bulle « ? » ou F1)

La bulle **?** en bas à droite (ou la touche **F1**) ouvre le **centre d'aide** : 56 tutos complets rangés en
10 rubriques (Bien démarrer, Voir le contenu HTTPS, BlueStacks et téléphones, Trouver une requête, Lire une requête,
Réduire le bruit, Modifier et tester, Enregistrer et exporter, Réglages, Problèmes fréquents). Chaque tuto suit le même
plan : **où** se trouve l'option, **à quoi ça sert**, **avant de commencer**, **comment faire** étape par étape, un
exemple, **vérifier que ça marche**, **si ça ne marche pas** (symptôme → solution), **revenir comme avant**, **bon à
savoir**, un bouton qui ouvre directement l'option et des liens « Voir aussi ». BlueStacks a un guide en 3 parties :
installer le certificat système, capturer les applis Android, dépannage. La barre de recherche accepte une question en langage courant (« bloquer la pub », « pourquoi non
déchiffré », « réseau lent ») ; Entrée ouvre le premier résultat. Dans chaque fenêtre (Proxy, Outils, Réseau simulé,
Décodeur…), le bouton **❔ Aide** ou F1 ouvre directement le tuto de cette fenêtre.

## Ce que montre l'écran

- **Barre d'état** (« ⚙ 3 % · 180 Mo · 4 req/s », à côté de l'état de la capture) : la charge de TrafficView lui-même,
  processeur, mémoire et requêtes par seconde. Elle passe en orange puis en rouge si TrafficView travaille beaucoup
  ou si sa fenêtre ne répond plus. Au survol : le détail (mémoire des corps gardés, retard de la fenêtre et de la
  page) et les **pics des 30 dernières minutes avec leur heure**. Si la souris ou le PC se fige, comparez l'heure du
  gel à ces pics : un blocage de TrafficView fige sa fenêtre, pas la souris de Windows.
- **Cartes** : total reçu / envoyé, débit actuel, nombre d'applications et de connexions.
- **Trafic en direct** : les 2 dernières minutes. Reçu au-dessus, envoyé en dessous. Le menu à droite du titre
  affiche une seule appli (son débit à elle, sans tenir compte du filtre).
- **Hôtes les plus contactés** : bouton *Domaines* pour regrouper `www.google.com`, `apis.google.com`… sous
  `google.com` (les suffixes comme `co.uk` ou `cloudfront.net` sont reconnus).
- **Applications** : cliquer une appli → ses connexions (IPv4 et IPv6) → leur contenu :
  - connexion **🔓 HTTPS déchiffré** : la liste des requêtes (méthode, adresse, **IP du serveur**, code de réponse, type, taille, durée ; colonne IP triable, et filtre `ip:`).
    Cliquer une requête ouvre **Requête envoyée** (en-têtes + corps) et **Réponse reçue** (en-têtes + corps décompressé,
    JSON indenté, images affichées) ;
  - autre connexion : les échanges bruts ↑ ENVOI / ↓ REÇU avec un résumé (DNS, serveur TLS demandé…).
  - **toutes les requêtes d'une appli** : cliquer « N requêtes en clair → » sous son nom ouvre l'onglet *Toutes
    les requêtes* filtré sur elle (`app:=nom`). **Clic droit** sur une appli : voir ses requêtes, filtrer partout
    dessus, ses statistiques, son débit dans le graphique, copier son nom, afficher le programme, effacer son historique.
  - **⏸ Arrêter l'analyse de ses requêtes** (clic droit sur l'appli, ou sur une de ses requêtes) : pour une appli qui
    fait trop de bruit. Ses requêtes disparaissent de *Toutes les requêtes* et ses **nouvelles** connexions passent par
    le proxy telles quelles, sans déchiffrement ni enregistrement (elle continue de marcher normalement). Ses connexions
    restent visibles dans *Applications*, où sa ligne est grisée. Un bandeau « Analyse arrêtée pour : … » liste ces applis
    avec un bouton **▶ Reprendre**. Le choix est gardé d'une ouverture à l'autre. Une connexion déjà ouverte reste
    analysée jusqu'à sa fermeture.
  - **🐢 Réseau simulé…** (clic droit sur l'appli) : latence ajoutée (ms), débit maximal (Ko/s, partagé par toutes ses
    connexions) ou **réseau coupé**, avec des préréglages (4G, Wi-Fi faible, 3G lent, très mauvais, coupé). Pour voir
    comment l'appli réagit à un mauvais réseau. La coupure refuse les nouvelles connexions et coupe celles qui sont
    ouvertes ; les connexions refusées apparaissent en erreur dans la liste. Ne touche que le trafic qui passe par le
    proxy TrafficView. Le réglage s'affiche sur la ligne de l'appli et dans le bandeau (bouton *✕ Normal*), et n'est
    **pas enregistré** : tout redevient normal au prochain démarrage.
  - **Tri des connexions** d'une appli dépliée : cliquer un en-tête (Destination, Ouverte, ↓ Reçu…) ; un 2e clic
    inverse l'ordre (A→Z / Z→A, plus récentes / plus anciennes d'abord).
  - **▶ Relancer à travers TrafficView** (clic droit sur l'appli) : pour une appli qui ignore le proxy Windows. Elle est
    fermée (avec ses sous-processus) puis relancée avec la même ligne de commande et les mêmes droits, avec
    `HTTP_PROXY` / `HTTPS_PROXY` = le proxy TrafficView et un fichier de certificats (ceux de Windows + celui de
    TrafficView) dans `SSL_CERT_FILE`, `REQUESTS_CA_BUNDLE`, `CURL_CA_BUNDLE` et `NODE_EXTRA_CA_CERTS`. Marche avec la
    plupart des applis Python, Go, Node, curl et .NET. **Ne marche pas** pour une appli qui ouvre ses connexions
    elle-même sans proxy (relais, tunnel, socket brut) ni pour une appli qui épingle son certificat.
- **Filtre** (barre du haut, bouton **?** pour l'aide) : il s'applique partout (applications, requêtes, statistiques,
  export PCAP). Voir « Filtres avancés » ci-dessous.
- **📊 Statistiques** : requêtes, taux d'erreurs, latence médiane / p95 / p99, top hôtes (requêtes, erreurs,
  latences, volume), erreurs par appli (4xx, 5xx, échecs réseau, connexions non déchiffrées), distribution des
  latences, requêtes les plus lentes, codes de statut, méthodes et types, requêtes par minute. Tout est calculé sur
  les requêtes qui correspondent au filtre ; cliquer une ligne filtre la liste des requêtes dessus.

## Filtres avancés

Termes séparés par un espace (tous doivent correspondre), `!terme` ou `-terme` pour exclure, `OR` (ou `|`) entre
deux groupes, `"guillemets"` pour les espaces, plusieurs valeurs séparées par des virgules :

| Terme | Exemples |
|---|---|
| texte libre | `google` (appli, hôte, URL, IP, port…) |
| `app:` `host:` `url:` `path:` `type:` | `app:chrome` · `host:*.google.com` (joker, inclut google.com) · `host:=api.x.com` (égal) · `url:/\/v[12]\//` (regex) |
| `method:` | `method:POST,PUT` |
| `status:` | `404` · `4xx` · `>=400` · `500-599` · `err` (échec réseau) |
| `size:` `reqsize:` | `size:>100k` · `size:<2mo` · `size:1m-5m` |
| `dur:` | `dur:>500` (ms) · `dur:>1s` · `dur:200ms-2s` |
| `ip:` `port:` `proto:` | `ip:142.250` · `ip:192.168.1.0/24` (réseau) · `port:>1024` · `proto:udp` · `proto:dns` |
| `lport:` `rport:` `pid:` | `lport:50014` (port local) · `rport:443` (port distant) · `pid:8412` (n° de processus) |
| `ver:` | `ver:h2` · `ver:"TLS 1.3"` · `ver:quic` (version du protocole) |
| `country:` `asn:` | `country:US` (pays du serveur, code ISO) · `asn:google` · `asn:15169` · `asn:AS15169` (hébergeur / n° de système autonome) |
| `body:` | `body:token` · `body:"user_id"` : cherche dans les corps (requête et réponse, décompressés) et les messages WebSocket |
| `is:` | `error` · `ok` · `pending` · `tunnel` · `decrypted` · `active` · `closed` · `ipv6` · `h2` · `ws` · `replay` · `modified` (touchée par une règle) · `paused` · `fav` (favori ★) · `lan` (réseau local) · `blacklisted` (liste noire ⛔) · `malware` (port d'un malware connu ⚠) · `pcap` · `ipfix` |

Exemple : `app:chrome host:*.google.com status:>=400 method:POST`. Les raccourcis mitmproxy (`~d`, `~m`, `~c`, `~t`,
`~a`, `~u`) restent acceptés. Dans l'onglet Applications, un terme de requête (`status:`, `method:`…) garde les
connexions dont au moins une requête correspond.

## Menu « 📁 Fichier »

- **Enregistrer la session…** : tout ce qui est affiché (connexions, échanges, requêtes déchiffrées avec leurs corps,
  noms DNS, compteurs, icônes) dans un fichier `.tvsession` (JSON compressé).
- **Ouvrir une session…** : remplace l'affichage par la session (sur n'importe quel PC) ; la capture s'arrête. Tout
  marche comme en direct : filtres, détail, recherche, statistiques, exports. ▶ Démarrer ajoute le trafic en direct
  à la session ; si le déchiffrement est actif, les nouvelles requêtes du proxy s'y ajoutent aussi.
- **Exporter pour Wireshark (PCAP)** : les connexions affichées (filtre appliqué) en `.pcapng`, plus leurs requêtes
  déchiffrées rejouées en HTTP clair. Une fois le fichier écrit : « Ouvrir dans Wireshark » / « Afficher dans le dossier ».
- **Exporter les requêtes en PCAP** (aussi bouton *PCAP* de l'onglet Toutes les requêtes) : seulement les requêtes
  déchiffrées qui correspondent au filtre.
- **Exporter les requêtes (HAR)** (aussi bouton *Exporter (HAR)* de l'onglet Toutes les requêtes) : toutes les
  requêtes qui correspondent au filtre, avec tout ce que TrafficView en a gardé :
  - URL, paramètres, **tous les en-têtes**, cookies envoyés et reçus (avec leurs attributs), statut, heure, durée,
    adresse IP du serveur ;
  - corps envoyé et reçu, décompressés ; les corps binaires en base64 (intacts), les formulaires champ par champ ;
  - **messages WebSocket** au format des DevTools Chrome (`_webSocketMessages`) ;
  - requêtes en attente, en erreur et connexions non déchiffrées (en `CONNECT`, avec une note) ;
  - extensions `_app`, `_replayOf`, `_rules`, `_error` et une note (`comment`) quand c'est utile.
  Un corps **tronqué** (plus long que la limite gardée) ou effacé de la mémoire est signalé (`_truncated` + note).
- **🕘 Rouvrir la dernière sauvegarde automatique** : voir « Enregistrement automatique » plus bas.

À savoir sur le PCAP : TrafficView ne garde pas chaque paquet, il garde le début de chaque échange (4 Ko) et sa
taille. Les paquets sont donc **reconstruits** : poignée de main TCP, données gardées, le reste déclaré « non
capturé » (comme une capture tronquée, avec un commentaire), fermeture. Les requêtes déchiffrées sont placées sur le
port 80 pour que Wireshark décode le HTTP (gzip/brotli compris) ; le vrai port et l'URL `https://` sont dans le
commentaire du paquet. Chaque connexion porte le nom de son appli : filtre Wireshark
`frame.comment contains "chrome"`.

## Déchiffrer le HTTPS (bouton « 🔒 Déchiffrer HTTPS »)

Le HTTPS est chiffré de bout en bout : impossible de le lire en écoutant le réseau. TrafficView fait donc comme
Fiddler ou mitmproxy :

1. il crée un certificat racine **TrafficView Root CA** et l'ajoute aux certificats de confiance de votre compte
   Windows : **Windows affiche un avertissement de sécurité, répondez Oui** ;
2. il démarre un proxy local (127.0.0.1:8899) et l'active dans les paramètres proxy de Windows ;
3. chaque connexion HTTPS passe par lui : il la déchiffre, enregistre la requête et la réponse, et rechiffre vers le
   vrai serveur (dont le certificat est vérifié normalement).

Arrêter le déchiffrement (ou fermer TrafficView) remet le proxy Windows comme avant. Si TrafficView a planté, c'est
fait au démarrage suivant. Le bouton « Retirer le certificat TrafficView de Windows » (⚙ Proxy) supprime le certificat.

**Ce qui n'est pas déchiffré :**
- les applis qui ignorent le proxy Windows (certains jeux, services système, applis en Java ou Go…) ;
- les applis qui « épinglent » leur certificat (banques, Dropbox, certaines applis Microsoft…) : TrafficView le détecte
  et laisse alors passer cet hôte sans déchiffrement, pour ne rien casser ;
- Firefox, s'il n'utilise pas le magasin de certificats de Windows (option `security.enterprise_roots.enabled`).

**HTTP/2** : si l'appli et le serveur le proposent tous les deux, le proxy garde HTTP/2 (plusieurs requêtes en
parallèle sur une connexion, comme sans proxy). Les requêtes HTTP/2 portent l'étiquette `h2` ; à l'export PCAP elles
sont réécrites en HTTP/1.1 pour que Wireshark les lise. Les règles et points d'arrêt ne s'appliquent qu'en HTTP/1.1 :
pour les utiliser sur un site HTTP/2, décochez HTTP/2 dans **🧰 Outils → Réseau et mémoire**.

**QUIC / HTTP/3** passe par UDP 443 et ne traverse aucun proxy : Chrome, Edge, YouTube… restaient donc illisibles.
Pendant le déchiffrement, TrafficView ajoute une règle au pare-feu Windows (« TrafficView - bloque QUIC (UDP 443)
pendant le déchiffrement ») : les navigateurs repassent aussitôt en HTTPS classique, que le proxy lit. La règle est
retirée à l'arrêt du déchiffrement, à la fermeture, ou au démarrage suivant si TrafficView a planté. Option
désactivable dans **🧰 Outils → Réseau et mémoire**.

> ⚠️ Tant que le certificat est installé, quiconque mettrait la main sur sa clé privée (stockée et protégée dans votre
> profil Windows) pourrait se faire passer pour n'importe quel site auprès de votre PC. Retirez-le quand vous n'en avez
> plus besoin.

## Bouton « ⚙ Proxy »

Le proxy TrafficView tourne dès le lancement sur `127.0.0.1:8899` par défaut (HTTP **et** SOCKS5 sur le même
port ; port modifiable).

- **Brancher une appli à la main** : pour une appli qui ignore le proxy Windows, mettez `127.0.0.1:8899` dans ses
  réglages proxy (HTTP ou SOCKS5). Elle apparaît sous son nom, déchiffrée si « Déchiffrer HTTPS » est actif.
  - *Appareils du réseau* : cochez l'option, réglez le proxy Wi-Fi du téléphone sur `IP-du-PC:8899`, puis ouvrez
    `http://IP-du-PC:8899/cert` sur le téléphone pour installer le certificat.
  - *Proxy système* : décochez pour ne déchiffrer que les applis branchées à la main, sans toucher au proxy Windows.
  - *Exporter le certificat (.cer)* : pour Firefox, un émulateur, une autre machine.
- **Proxy en amont** : tout ce qui passe par TrafficView ressort par un autre proxy, HTTP (CONNECT) ou SOCKS5, avec
  identifiant facultatif (le mot de passe est chiffré par Windows). Le proxy déjà enregistré dans Windows est proposé
  en un clic. « Tester la connexion » vérifie qu'il joint example.com:443.

Réglages enregistrés dans `%LOCALAPPDATA%\TrafficView\settings.json`.

## Remplacer mitmweb (BlueStacks, téléphone…)

Équivalent de `mitmweb --listen-port 8080` :

1. Fermez mitmweb (sinon le port 8080 est pris : TrafficView le signale et écoute sur un autre port).
2. **⚙ Proxy** → *Port d'écoute* `8080`, cochez **appareils du réseau**, *Certificat* = **mitmproxy**
   (réutilise `~/.mitmproxy/mitmproxy-ca.pem` : BlueStacks qui fait déjà confiance à mitmproxy n'a rien à réinstaller).
   Décochez *Proxy système* si seul l'émulateur vous intéresse.
3. **🔒 Déchiffrer HTTPS**. Le proxy de BlueStacks reste `IP-du-PC:8080`.

Onglet **Toutes les requêtes** (comme la liste de mitmweb) : toutes les requêtes de toutes les sources, les plus
récentes en haut (bouton *⇅* pour inverser, « Suivre les nouvelles »), avec les **filtres avancés** ci-dessus (les
`~d ~m ~c ~t ~a ~u` de mitmproxy marchent aussi). La liste reste fluide même avec des dizaines de milliers de
requêtes : seules les lignes visibles sont dessinées.
**📊 Cascade** (en haut de la liste) : chaque requête devient une barre sur un axe du temps, de son départ à sa fin
(les 400 dernières de la liste filtrée). On voit d'un coup d'œil ce qui est lent, ce qui part en parallèle et ce qui
attend. Couleur : vert = 2xx, bleu = 3xx, jaune = 4xx, rouge = 5xx ou échec, hachuré = en cours, gris = non déchiffré.
Cliquer une barre ouvre la requête ; **☰ Liste** revient à la liste.
Détail d'une requête : copier en **cURL**, **Python** (`requests`) ou **PowerShell** (`Invoke-WebRequest`),
*Copier l'URL*, *Copier la réponse*, et une **recherche** (Ctrl+F, Entrée /
Maj+Entrée ou F3 pour naviguer, « Aa » pour les majuscules) ; chaque onglet affiche son nombre d'occurrences. Dans
l'onglet Hexadécimal, on peut chercher du texte ou des octets (`48 65 6c`), même à cheval sur deux lignes.
- **🔑 Jetons** (onglet qui apparaît quand il y en a) : les **JWT** trouvés dans les en-têtes, l'URL ou les corps
  (`Authorization: Bearer …`, cookies, réponses de connexion), décodés : en-tête, contenu, et dates en clair
  (**expiration** avec « expiré depuis… » / « encore valide… », émission, début de validité). Aussi
  `Authorization: Basic …` en clair. La signature n'est pas vérifiée.
- **🔓 Décoder…** : collez (ou sélectionnez avant de cliquer) un JWT, du Base64 / Base64URL, du `%XX` ou de
  l'hexadécimal : le type est reconnu tout seul. Tout se fait dans TrafficView.
- **Protobuf / gRPC** : les corps `application/grpc`, `grpc-web`, `grpc-web-text`, `x-protobuf`… sont décodés
  sans fichier `.proto` (fréquent dans les applis Android de BlueStacks). On voit les **numéros de champs** et leurs
  valeurs : nombres (avec la version signée et une date quand ça y ressemble), textes, sous-messages indentés,
  `double` / `float`. Pour gRPC : chaque message séparément, décompressé (gzip) si besoin, et les trailers
  (`grpc-status`). Un binaire sans type précis (`application/octet-stream`) est essayé aussi, et n'est affiché comme
  Protobuf que s'il se décode sans aucune anomalie.
**Exporter (HAR)** enregistre la liste filtrée (lisible par les DevTools Chrome, Charles, Fiddler…), **PCAP** la
même liste pour Wireshark.
**🗑 Effacer les requêtes** vide cet historique ; dans l'onglet Applications, **🗑 Effacer l'historique** vide tout, et
chaque appli dépliée a son propre lien « effacer l'historique de cette appli ».

Les scripts Python de mitmproxy (`-s script.py`) ne sont pas exécutés par TrafficView.

### Assistant BlueStacks (⚙ Proxy → 📱 Assistant BlueStacks…)

- **Compatible** : BlueStacks 5 (y compris l'édition chinoise) et **MSI App Player** (un BlueStacks 5 renommé,
  dossier `BlueStacks_msi5`). Si les deux sont installés, l'assistant prend celui qui est démarré. **Non pris en
  charge** : BlueStacks 4 et plus ancien, BlueStacks X / cloud.
- **Versions prises en charge : jusqu'à la 5.22.290.1031** (vérifié), avec une instance **Android 9 (Pie 64 bits)**
  conseillée. À partir de 5.22.150, BlueStacks vérifie l'intégrité du disque système (« illegally tampered ») ; TrafficView
  applique alors **automatiquement** son correctif d'intégrité (voir « Rooter BlueStacks récent ») lors de l'installation
  du certificat — pas besoin de downgrader. L'assistant affiche la version et, si elle est plus récente que le dernier
  build vérifié, prévient simplement que le correctif n'a pas été testé dessus. Android 14+ rangerait les certificats
  système ailleurs (Conscrypt) et n'est pas couvert.
- Liste les instances BlueStacks 5 et indique, pour chaque version d'Android, si le certificat est dans les
  certificats **système** (vérifié par ADB sur une instance démarrée). Les instances d'une même version partagent le
  même disque système : une installation suffit pour toutes.
- **Installer le certificat** (BlueStacks fermé) : sauvegarde `bluestacks.conf` et le `.bstk` dans
  `%LOCALAPPDATA%\TrafficView\bluestacks-backup\`, active root **et ADB**, rend le disque système modifiable, démarre
  l'instance principale, copie `<empreinte>.0` dans `/system/etc/security/cacerts`, ferme l'instance et remet les
  réglages (ADB reste activé, nécessaire au proxy). Une **barre de progression** et un message toutes les ~9 s suivent
  l'avancement (l'étape de démarrage peut dépasser 2 min au 1er lancement).
- **Tableau des instances** : état, **Root** (On/Off), **R/W** (disque système modifiable / lecture seule), certificat
  (**✅ Actif** sur une instance démarrée et vérifiée en direct, **✅ oui** pour une instance arrêtée dont le disque système partagé a déjà
  le certificat), proxy Android, les boutons **▶ Démarrer** / **⟳ Redémarrer**, puis — par instance démarrée — les trois
  modes de capture ci-dessous. Root et R/W se changent BlueStacks fermé (fermeture automatique si besoin).
- **🔧 Rooter BlueStacks récent** (correctif intégré) : pour un BlueStacks plus récent que 5.22.130.1019. À partir de
  5.22.150, BlueStacks ferme une instance au disque système modifié (« illegally tampered »). TrafficView applique
  lui-même un correctif par signature d'octets sur `HD-Player.exe` (vérification d'intégrité désactivée + mode
  développeur) et `HD-MultiInstanceManager.exe` (root non remis à zéro), réversible via les copies `.prepatch.bak`
  (bouton *Annuler le correctif*). Ensuite « Installer le certificat » fonctionne. Cette logique est une réécriture en
  C# de **BlueStacks Root GUI** (RobThePCGuy, GPL-3.0) : voir « Composants tiers » et la licence de TrafficView.
- **Trois façons de capturer une instance démarrée** (boutons sur sa ligne) :
  - **Proxy → TrafficView** : règle le proxy Android de l'instance (`settings put global http_proxy IP:port`), sans
    AndProxy ; « Retirer le proxy » l'enlève. **Aucun root nécessaire.** Le plus simple et compatible, mais une appli
    qui ignore le proxy système d'Android reste invisible.
  - **⚡ Transparent** (iptables, root requis) : redirige le trafic au niveau réseau (DNAT `:80`/`:443` vers le proxy),
    donc capte **même les applis qui ignorent le proxy**. Au choix : **🎯 Cette appli** (seulement l'appli choisie, par
    son UID — zéro bruit, pas de risque hors-ligne) ou **🌐 Toute l'instance** (tout passe, Play Services et test de
    connectivité inclus). La destination est retrouvée par le SNI (TLS) ou l'en-tête Host (HTTP), puisque le DNAT efface
    l'adresse d'origine. **⏹ Transparent** rétablit le mode classique ; les règles sont retirées à l'arrêt et les règles
    orphelines (plantage, redémarrage d'instance) sont nettoyées automatiquement.
  - **🎯 Intercepter** (Frida, root requis) : lance une appli avec un script d'**anti-épinglage SSL** (SSL unpinning),
    pour lire une appli qui refuse tout certificat autre que le sien. Au **premier usage**, TrafficView télécharge tout
    seul les composants Frida (serveur Android + module Python, version 16.7.19) — aucune manipulation. Changer de version
    nettoie l'ancienne (cache du PC + binaires de l'instance). **⏹ Arrêter** stoppe l'interception.

    > Limite : une appli protégée par **Play Integrity / attestation serveur** ne peut pas être lue (c'est l'émulateur
    > lui-même qui échoue l'attestation côté serveur), et une appli qui **détecte le root** et refuse de démarrer entre en
    > conflit avec Frida, qui exige le root. Sans épinglage, on peut alors couper le root et utiliser le Proxy classique
    > (le certificat reste sur le disque système). Voir le tuto d'aide « L'appli se ferme dès que le root est activé ».
- **Encadré « tâches en cours »** : les actions longues (démarrage/redémarrage d'instance, changement root/R-W, réglage
  du proxy, bascule de mode, interception Frida, lecture de la liste des applis) affichent dans la barre de progression
  le libellé de la tâche en cours, retiré une fois la tâche réellement terminée.

## Rejouer, modifier, intercepter (menu « 🧰 Outils » et clic droit)

Clic droit sur une requête (ou boutons du panneau de détail) :

- **↻ Rejouer** : renvoie la même requête au serveur. La réponse arrive comme une nouvelle requête de la même appli,
  étiquetée `↻ n°` (filtre `is:replay`).
- **✎ Modifier et renvoyer…** : méthode, URL, en-têtes et corps modifiables avant l'envoi (Host et Content-Length
  sont recalculés). Passe par le même proxy en amont que le reste.
- **⇆ Comparer avec…** : choisissez une requête, puis une autre → les deux côte à côte (requêtes ou réponses), lignes
  différentes surlignées.
- **⛔ Bloquer cet hôte**, **⏸ Point d'arrêt sur cet hôte**, filtrer sur l'hôte ou l'appli, copier l'URL, ou la
  requête en cURL, Python ou PowerShell.
- **🚫 Ne plus analyser \*.domaine** (ou seulement cet hôte) : pour la pub et la télémétrie qui viennent de plusieurs
  applis (`*.doubleclick.net` couvre `doubleclick.net` et tous ses sous-domaines). Comme pour une appli : ses requêtes
  sont masquées, ses nouvelles connexions passent sans déchiffrement ni enregistrement. Le bandeau « Analyse arrêtée
  pour » liste les applis 💻 et les hôtes 🌐, chacun avec **▶ Reprendre**. Le choix est gardé.
- **↪ Rediriger cet hôte vers…** : crée une règle *Rediriger* (voir ci-dessous).

**🧰 Outils** (le badge rouge compte les alertes non lues) :

- **Règles** : appliquées par le proxy aux requêtes déchiffrées. La condition est un filtre (même syntaxe que la barre
  du haut, ex. `host:*.doubleclick.net`, `url:/api/login method:POST`). Actions :
  - *Bloquer* : réponse 403 sans contacter le serveur (une connexion non déchiffrée qui correspond est coupée) ;
  - *Fichier local* : répond avec le contenu d'un fichier du PC (type deviné d'après l'extension) ;
  - *En-tête de la requête* / *de la réponse* : ajoute ou remplace un en-tête (valeur vide = le supprimer) ;
  - *Remplacer du texte* dans la réponse (corps décompressé, longueur recalculée) ;
  - *Rediriger vers un autre serveur* : `http://localhost:3000`, `https://api.staging.com`, `10.0.0.5:8443`…
    Les connexions vers l'hôte de la condition partent vers cette cible, pour tester une appli contre son propre
    serveur. La redirection se décide à l'ouverture de la connexion, donc seules les conditions sur l'**hôte**, le
    **port** et l'**appli** comptent (`host:api.prod.com`, `app:monappli`). Sans schéma, la cible garde celui
    d'origine. L'en-tête `Host` prend le nom de la cible (sauf vers une adresse IP, où il reste celui d'origine).
    Une connexion HTTPS déchiffrée peut être envoyée vers un serveur en HTTP simple (`http://localhost:3000`) ; le
    certificat d'un serveur de dev local (`localhost`, `*.localhost`, `*.test`, `127.0.0.1`) est accepté même
    auto-signé. Les requêtes redirigées portent `redirigée → cible`. Sans déchiffrement, la connexion est relayée
    telle quelle vers la cible, qui doit alors accepter le nom d'origine.
  Les requêtes modifiées portent l'étiquette `✎ règle` (filtre `is:modified`).
- **Points d'arrêt** : les requêtes qui correspondent au filtre sont **mises en pause** avant d'être envoyées au
  serveur et/ou avant que la réponse reparte vers l'appli. Une fenêtre s'ouvre : modifiez la ligne de départ, les
  en-têtes ou le corps, puis *Continuer*, *Abandonner* (l'appli reçoit une erreur 502) ou *Plus tard*. Un bandeau
  rouge liste ce qui est en pause ; sans réponse, la requête repart telle quelle au bout de 10 minutes. Désactiver
  les points d'arrêt relâche tout.
- **Alertes** : nouveau domaine contacté par une appli (après ses 2 premières minutes), débit d'une appli au-dessus
  d'un seuil (Mo/s), trop d'erreurs par minute. Notification Windows en option ; cliquer une alerte filtre dessus.
- **Enregistrement auto** : la session est enregistrée toutes les N minutes et à la fermeture dans
  `%LOCALAPPDATA%\TrafficView\autosave\` (les N derniers fichiers sont gardés). **📁 Fichier → 🕘 Rouvrir la
  dernière sauvegarde automatique** la recharge, par exemple après un plantage.
- **Réseau et mémoire** : QUIC et HTTP/2 (voir « Déchiffrer le HTTPS »), et la **taille gardée de chaque corps**
  (256 Ko par défaut, jusqu'à 64 Mo) et la **mémoire totale des corps** (300 Mo par défaut, jusqu'à 8 Go ; au-delà,
  les corps des plus anciennes requêtes sont oubliés). L'appli reçoit toujours le corps complet : la limite ne
  concerne que ce que TrafficView garde pour l'affichage, la recherche, les sessions et les exports.

**WebSocket** : les connexions WebSocket déchiffrées (étiquette `⇄ n`, filtre `is:ws`) ont un onglet **Messages
WebSocket** : sens, heure, texte ou hexadécimal (64 Ko gardés par message, 2000 messages par connexion). La
compression WebSocket est désactivée à la négociation pour que les messages restent lisibles.

## Fonctionnement

- Capture : socket *raw* Windows en mode `SIO_RCVALL` (IPv4 et IPv6), sans pilote.
- Attribution aux applications : tables de connexions de Windows (`GetExtendedTcpTable` / `GetExtendedUdpTable`).
- Déchiffrement : `Https/` (autorité de certification, proxy, HTTP/2 avec décodeur HPACK, WebSocket, règles et
  points d'arrêt, rejeu, mise en forme des corps).
- Interface : HTML dans WebView2 (`ui.html`, intégré à l'exe).

## Limites

- Le trafic local 127.0.0.1 n'est pas capturé (il ne passe par aucune carte réseau).
- Une connexion très courte peut se fermer avant qu'on trouve son processus : elle apparaît sous « Inconnu ».
- Si **aucun paquet entrant** n'apparaît, c'est le pare-feu Windows qui filtre. Autoriser l'exe (PowerShell admin) :

  ```
  New-NetFirewallRule -DisplayName "TrafficView" -Direction Inbound -Program "<chemin>\TrafficView.exe" -Action Allow
  ```

## Licence

TrafficView est distribué sous **GNU General Public License version 3** (fichier `LICENSE`, et `NOTICE.md`).

Ce choix vient de l'intégration : la fonction « Rooter BlueStacks récent » (`Https/BlueStacksPatch.cs`) est une
réécriture en C# de la logique de **BlueStacks Root GUI** (RobThePCGuy, GPL-3.0). En tant qu'œuvre dérivée d'un
programme sous GPL-3.0, l'ensemble de TrafficView est donc sous GPL-3.0.

## Composants tiers

- **BlueStacks Root GUI** v3.12.1, © 2026 Rob Adams Jr (RobThePCGuy), <https://github.com/RobThePCGuy/BlueStacks-Root-GUI>,
  sous licence **GNU GPL version 3**. Sa logique de rootage (correctif d'intégrité `integrity_patch.py` et de persistance
  `root_persistence.py`) est réécrite en C# dans `Https/BlueStacksPatch.cs`. Le code source d'origine et la licence sont
  conservés dans `tools/rootgui/` et accessibles depuis l'appli (⚙ Proxy → 📱 Assistant BlueStacks → *Licence et code
  source*). Les parties non reprises : Magisk, la réécriture du `su` invité (ext4/vhdx), le blocage pub/télémétrie, macOS.
- **Frida** (`frida-server` Android + module Python `frida`), **téléchargé au premier usage** depuis les releases
  officielles du projet Frida (<https://github.com/frida/frida>), version **16.7.19** (épinglée). Utilisé par
  « 🎯 Intercepter » pour l'anti-épinglage SSL ; **non embarqué** dans l'exe, mis en cache sous
  `%LOCALAPPDATA%\TrafficView\frida\`. Voir sa licence sur le dépôt officiel.
- **Bases IP → pays et hébergeur** : *IP Geolocation by DB-IP* (<https://db-ip.com>), fichiers *DB-IP Lite* (pays + ASN)
  sous licence **Creative Commons Attribution 4.0 (CC BY 4.0)**. Embarquées (`tools/geoip/*.mmdb`) et lues via
  `Https/GeoIp.cs` ; elles alimentent le drapeau/pays et l'hébergeur affichés par connexion, et les filtres
  `country:` / `asn:`. L'attribution est rappelée dans le pied de page de l'appli.
- **Drapeaux des pays** : police *Twemoji Country Flags* (sous-ensemble drapeaux de **Twemoji**, © Twitter, licence
  **CC BY 4.0**), embarquée en `@font-face` dans `ui.html`. Nécessaire car Windows n'a pas de glyphes de drapeaux dans
  sa police emoji (il afficherait les deux lettres du code pays, ex. « US », au lieu de 🇺🇸).
