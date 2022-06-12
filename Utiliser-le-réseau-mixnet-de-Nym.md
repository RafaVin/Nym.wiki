Utiliser le réseau mixnet de Nym

Le réseau mixnet est fait pour être utilisé, donc cet article va montrer comment mettre en place les éléments pour le tester.

![image](https://user-images.githubusercontent.com/106813665/173248694-7a905de3-fcf2-453d-8ee8-8bf1a740fbb6.png)

La démonstration se fait sur un OS GNU/Linux et en ligne de commande

Il faut plusieurs éléments pour pouvoir se connecter:

Un nym-socks5-client téléchargeable ici: https://github.com/nymtech/nym/releases/download/nym-binaries-1.0.1/nym-socks5-client
Un service provider, vous pouvez utiliser celui donné dans ce tutoriel
Dans le cas où vous ne voulez pas utiliser votre nym-socks5-client, rendez-vous directement à la section “Configuration du Navigateur (Brave)”

Téléchargement du nym-socks5-client
Cette étape va permettre de télécharger le programme pour communiquer avec le mixnet et envoyer/recevoir des paquets

<script src="https://gist.github.com/sven-hash/554215b41b299344bf87b6d4bd05a3b4.js"></script>

Initialisation et lancement du nym-socks5-client

Il faut initialiser le client avec un “Service Provider”, par exemple 4auj7CMPkzLfM77NcFWFqY2fqbm65gFKLj9wbJRLxQV4.2ju5QkPtiUYUhXRWvsxTjS7kqd5ZVgrVEsM5k9S7DBMK@EBT8jTD8o4tKng2NXrrcrzVhJiBnKpT1bJy5CMeArt2w

https://gist.github.com/sven-hash/c4b1e46a84cc72555ad139edc5a439f7#file-start-sh

Il ne faut pas fermer la fenêtre du terminal, sinon la connexion sera coupée

Le “Service Provider” donné en exmple est mis en place par No Trust Verify et pour éviter de perdre le contrôle une liste d’URL sont autorisées. Pour rajouter vos URL, connectez-vous avec nous sur https://t.me/notrustverify

https://gist.github.com/sven-hash/60e04f5467180a7f07d8b13773acdfb2#file-allowed-list

Configuration du Navigateur (Brave)
Pour connecter le proxy Socks5 il faut une extension, https://chrome.google.com/webstore/detail/proxy-switchyomega/padekgcemlokbadohgkifijomclgjgif fait bien l’affaire.

💡 Dans le cas où vous n’avez pas configuré votre nym-socks5-client, un proxy est disponible, dans les explications suivantes il suffit de remplacer localhost par proxy.notrustverify.ch. ️ Avec cette configuration le temps de réponse peut-être très long ⚠️ ATTENTION avec cette configuration le trafic est en clair sur le serveur notrustverify.ch donc nous pouvons voir ce que vous faites.

Avant de commencer rendez-vous sur https://ifconfig.me/, ce site permet de connaître son adresse IP publique

Après l’installation une fenêtre s’ouvre et appuyez sur “Skip guide”

![image](https://user-images.githubusercontent.com/106813665/173248661-a758d7be-0383-404a-8c05-9146b09ca9d9.png)

Ensuite il faut dans les profils cliquer sur “proxy”

![image](https://user-images.githubusercontent.com/106813665/173248652-b4fa7034-0fc8-411c-95cd-20ba0fbf178a.png)

Le profil doit être modifié de la sorte et ensuite “Apply changes” pour appliquer la configuration

Protocol: SOCKS5
Server: localhost
Port: 1080

![image](https://user-images.githubusercontent.com/106813665/173248624-e6b14fe5-839b-4f94-92ad-529632dec2aa.png)

Il suffit ensuite de sélectionner les extensions et de cliquer sur “Proxy SwitchyOmega”

![image](https://user-images.githubusercontent.com/106813665/173248608-bf77dd56-7703-4e39-be5e-452267b591d4.png)

Pour terminer, il faut sélectioner “proxy” pour activer la configuration mise en place

![image](https://user-images.githubusercontent.com/106813665/173248602-9f73be79-35b3-451e-8f17-ae69336254d9.png)

Pour tester que la configuration du proxy est correctement, rendez-vous à nouveau sur https://ifconfig.me/ et normalement votre IP publique devrait avoir changée et ressemble à l’image ci-dessous

![image](https://user-images.githubusercontent.com/106813665/173248582-b429031c-06fa-4cd5-8acf-7952c7ba4282.png)

Vous naviguez maintenant via le réseau mixnet de Nym

A propos de No Trust Verify
Nous sommes membres de la #VerifyValley. Nous soutenons et contribuons au réseau Nym Technologies depuis le testnet et sommes heureux de renforcer le réseau mixnet avec notre mixnode “No Trust Verify” ainsi que notre gateway.

✅ Hébergé en Suisse
✅ Commission garantie : 6%.
✅ Bande passante : 10GBit/s

Identity key: APxUbCmGp4K9qDzvwVADJFNu8S3JV1AJBw7q6bS5KN9E

Mixnode explorer :

https://mixnet.explorers.guru/mixnode/APxUbCmGp4K9qDzvwVADJFNu8S3JV1AJBw7q6bS5KN9E

N’hésitez pas à nous contacter :

Site: https://nym.notrustverify.ch/

Groupe Telegram : https://t.me/notrustverify

Ce tuto vous est proposé par @cgi_bin et notrustverify

Source : https://medium.com/notrustverify/utiliser-le-réseau-mixnet-de-nym-e5338266f3ab