# Observation
Cette fois-ci, les pings sur le dns de google(8.8.8.8) et sur www.google.com focntionne sans problèmes mais c'est encore un fois le ping sur www.woodytoys.lag qui nous revoie une erreur: "Name or service not know".
![image](https://github.com/user-attachments/assets/9fd334a7-cd7e-4276-b225-d0256c733dea)

# Recherche de la source problème via Wireshark.
Je commence par ping à nouveau www.woodytoys.lab en lançant une capture et je retrouve la même erreur, "No such name". L'erreur network unreachable nous indique que le problème se situe surement entre le résolveur et le soa ou alors dans le soa lui-même.

![image](https://github.com/user-attachments/assets/74c471f2-3c1b-4818-811c-fe6a417189c6)
 
Afin de verifier si le problème vient du soa, j'utilise un dig avec l'@ et ça fonctionne donc le problème ne vient pas du soa.
![image](https://github.com/user-attachments/assets/12338eae-15a2-4e1f-bad1-9ce3000a4545)
# Problème
Le problème vient donc du résolveur et potentiellement du forward entre le résolveur et le soa, ce qui peut se vérifier dans le fichier de config. Et on peut en effet voir que que les zones ne sont pas configurées.
![image](https://github.com/user-attachments/assets/0c89c285-a026-40ca-9f31-789bae694b0e)
# Résolution
Je n'ai qu' à configurer les zones.

![image](https://github.com/user-attachments/assets/aff82678-f159-406d-aab0-422d67ba9bb6)

Et on peut observer que tout fonctionne maintenant.

![image](https://github.com/user-attachments/assets/ad77e13a-3ac2-4f41-a247-4baabcb1b8ca)
