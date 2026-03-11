# tp2-Subnetting
Objectif :
Diviser le réseau 192.168.1.0/24 en plusieurs sous-réseaux pour séparer les services d'une entreprise.

On part du réseau 192.168.1.0 avec le masque /24 (255.255.255.0).

Besoins :

RH : environ 50 machines
IT : environ 25 machines
WIFI : environ 10 machines

Sous-réseaux utilisés :

RH
Réseau : 192.168.1.0 /26
Plage : 192.168.1.1 à 192.168.1.62
Broadcast : 192.168.1.63

IT
Réseau : 192.168.1.64 /27
Plage : 192.168.1.65 à 192.168.1.94
Broadcast : 192.168.1.95

WIFI
Réseau : 192.168.1.96 /28
Plage : 192.168.1.97 à 192.168.1.110
Broadcast : 192.168.1.111

Exemple d'adresses configurées dans Packet Tracer :

PC RH : 192.168.1.10 /26
PC RH : 192.168.1.20 /26

PC IT : 192.168.1.70 /27

PC WIFI : 192.168.1.100 /28

Test :

ping 192.168.1.20

Les machines du même sous-réseau communiquent entre elles.
Les machines de réseaux différents ne communiquent pas sans routeur.

