# Observation
Après avoir démarré tous mes services sans problème apparent, je teste le ping vers le DNS de Google (8.8.8.8), et cela fonctionne correctement. Ensuite, je ping **[www.google.com](http://www.google.com/)**, et cela fonctionne également. Alors je tente de pinguer **woodytoys.lab** mais j'obtiens l'erreur **"Name or service not known"**.
![image](https://github.com/user-attachments/assets/93be2224-e6ae-4cd7-b91f-68283a29dcc9)
# Recherche de la source du problèmes en utilisant Wireshrak
Je reping **woodytoys.lab** en lancant une capture Wireshark. L'erreur network m'indique que le problème se situe entre le résolveur et le soa ou alors dans le soa lui-même.

![image](https://github.com/user-attachments/assets/17d4cb41-996b-43f8-a55c-f0bdf9762e51)
![image](https://github.com/user-attachments/assets/fa09ddb1-a02a-44be-9924-0b02aab07c9a)

Suite à cela je vais inspecter les logs du soa et je remarque des erreurs de type "network unreachable resolving 'www.woodytoys.lab'".
![image](https://github.com/user-attachments/assets/69217efc-9437-430d-9002-d947fb73d66e)
# Problème
Je vais donc faire un named -checkconf sur le résolveur et une nouvelle erreur s'affiche.
![image](https://github.com/user-attachments/assets/6298e301-0d83-4ff4-b674-c4f9160faadc)
Il me suffit d'ajouter des forward only dans le fichier de config.

![image](https://github.com/user-attachments/assets/da64975a-ee6b-4e65-9921-92180fab3567)

Je vérifie à nouveau sur le résolveur et plus d'erreur et idem sur le soa.

![image](https://github.com/user-attachments/assets/1aa15fcf-0dbe-448f-9316-b05d4406fe97)

Je vais donc dans voir le fichier config du soa et utilise netsat. Je remarque que le soa écoute seulement son adresse de loopback, ce n'est pas suffisant. 

![image](https://github.com/user-attachments/assets/63acaa4f-1f34-4d42-ba5e-2630b9b1e486)

On peut aussi le remarquer dans sa config: 

![image](https://github.com/user-attachments/assets/5b906c3c-8c25-4c1d-87be-fa1bd3ed6bc2)

# Résolution 
Je modifie donc la ligne du listen-on en modifiant l'adresse de loopback par "any".
![image](https://github.com/user-attachments/assets/2c9576ec-4099-4d95-aa41-39dff683d02d)

Et on peut remarquer que maintenant les pings fonctionne. 

![image](https://github.com/user-attachments/assets/d4b5a65b-3920-41a9-a4d0-ed7f0286fac6)

