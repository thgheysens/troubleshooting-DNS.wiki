# Observation
Après avoir démarré tous mes services sans problème apparent, j'ai effectué deux pings. Le premier, vers le DNS de Google(8.8.8.8), et le second vers www.google.com. Le premier a fonctionné sans problème mais le second n' a pas marché et m'a renvoyé cette erreur : **"Temporary failure in name resolution"**.
![image](https://github.com/user-attachments/assets/ae3d03fb-7def-4313-8ce6-c69d051e055b)
# Recherche de la source du problèmes en utilisant Wireshark
Afin de trouver l'erreur je reping WWW.google.com et je lance une capture entre le switch et le dns. Je vois que mes requêtes sont refusées.

![image](https://github.com/user-attachments/assets/8689fcb4-a596-410e-b0ac-7e663007bd08)
![image](https://github.com/user-attachments/assets/0a3e2527-7cce-4790-900a-5e179e90f523)

Suite à cela je vais inspecter les logs du résolveur via named -g et je remarque cette erreur :"alloow-query- cache did not match"
![image](https://github.com/user-attachments/assets/708ade9d-7c18-453c-943a-a02a1d214ac4)

# Problème
L'erreur semble venir du fichier de confi du résolveur. Je le vérifie avec **named-checkconf**, mais aucun problème. Donc j'ouvre le fichier de configuration, je constate que la plage d'adresses IP est mal configurée, elle utilise les adresses **192.168.1.0**, alors que le réseau correct est **192.168.0.0**.

![image](https://github.com/user-attachments/assets/09e50961-841b-4eb7-a6b5-9e3f9330a0ab)


# Résolution
Je remplace donc 192.168.1.0 par 192.168.0.0 dans la section allow-recursion du fichier de config du résolveur.
Et je peux constater que maintenant tout fonctionne.
![image](https://github.com/user-attachments/assets/23fc77cf-9a04-4018-a8aa-97cfd2a9d2d5)









