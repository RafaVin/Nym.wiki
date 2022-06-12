![image](https://user-images.githubusercontent.com/106813665/173248694-7a905de3-fcf2-453d-8ee8-8bf1a740fbb6.png)

_Le réseau mixnet est fait pour être utilisé, donc cet article va montrer comment mettre en place les éléments pour le tester._

La démonstration se fait sur un OS GNU/Linux et en ligne de commande

Il faut plusieurs éléments pour pouvoir se connecter:

Un nym-socks5-client téléchargeable ici: https://github.com/nymtech/nym/releases/download/nym-binaries-1.0.1/nym-socks5-client
Un service provider, vous pouvez utiliser celui donné dans ce tutoriel
Dans le cas où vous ne voulez pas utiliser votre nym-socks5-client, rendez-vous directement à la section “Configuration du Navigateur (Brave)”

Téléchargement du nym-socks5-client
Cette étape va permettre de télécharger le programme pour communiquer avec le mixnet et envoyer/recevoir des paquets

`cd ~/Downloads`

`# Download the client`
`wget https://github.com/nymtech/nym/releases/download/nym-binaries-1.0.1/nym-socks5-client`

`# Set execution permission`
`chmod +x nym-socks5-client`

Initialisation et lancement du nym-socks5-client

Il faut initialiser le client avec un “Service Provider”, par exemple 4auj7CMPkzLfM77NcFWFqY2fqbm65gFKLj9wbJRLxQV4.2ju5QkPtiUYUhXRWvsxTjS7kqd5ZVgrVEsM5k9S7DBMK@EBT8jTD8o4tKng2NXrrcrzVhJiBnKpT1bJy5CMeArt2w

`cd ~/Downloads`

`# Init the client`
`./nym-socks5-client init --id network-client --provider 4auj7CMPkzLfM77NcFWFqY2fqbm65gFKLj9wbJRLxQV4.2ju5QkPtiUYUhXRWvsxTjS7kqd5ZVgrVEsM5k9S7DBMK@EBT8jTD8o4tKng2NXrrcrzVhJiBnKpT1bJy5CMeArt2w`

`# Run the client`
`./nym-socks5-client run --id network-client`

Il ne faut pas fermer la fenêtre du terminal, sinon la connexion sera coupée

Le “Service Provider” donné en exmple est mis en place par No Trust Verify et pour éviter de perdre le contrôle une liste d’URL sont autorisées. Pour rajouter vos URL, connectez-vous avec nous sur https://t.me/notrustverify

`nymtech.net`
`ifconfig.me`
`iplocation.net`
`rgbfaq.com`
`notrustverify.cn`
`nym.notrustverify.ch`
`mempool.space`
`duckduckgo.com`
`telegram.com`
`2001:b28:f23d:f001:0:0:0:a`
`149.154.175.54`
`149.154.167.41`
`149.154.167.91`
`2001:67c:4e8:f004:0:0:0:a`
`149.154.165.111`
`91.108.56.128`
`bam.eu01.nr-data.net`
`nr-data.net`
`149.154.167.151`
`014.fr`
`speedtest.net`
`ooklaserver.net`
`swisscenter.com`
`149.154.175.100`
`2606:4700:440e:0:0:0:6812:2fe1`
`2606:4700:440e:0:0:0:ac40:9c1f`
`librespeed.org`
`nixnet.services`
`2001:67c:4e8:f004:0:0:0:a`
`195.201.160.168`
`[2001:67c:4e8:f002:0:0:0:a]`
`basspistol.org`
`basspistol.com`
`liberapay.com`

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

Ce tuto vous est proposé par [No Trust Verify](https://nym.notrustverify.ch/)
Identity Key : APxUbCmGp4K9qDzvwVADJFNu8S3JV1AJBw7q6bS5KN9E

Source : https://medium.com/notrustverify/utiliser-le-réseau-mixnet-de-nym-e5338266f3ab

⚠️ No Trust Verify n'est pas associé à Nym Technologies. Ce tuto est strictement communautaire et non proposé par Nym Technologies ⚠️