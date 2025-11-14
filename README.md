ProjectSecureFile est une application Java Client-Serveur qui permet de transférer des fichiers de façon sécurisée via TCP.

- Le projet assure :
    Confidentialité : les fichiers sont chiffrés avec AES avant d’être envoyés.
    Intégrité : chaque fichier reçu est vérifié grâce au SHA-256 pour s’assurer qu’il n’a pas été modifié.
    Authentification : le serveur contrôle que seul un utilisateur autorisé peut envoyer des fichiers.
    La communication se fait en trois étapes : authentification, négociation, puis transfert.
- Technologies utilisées
    Java SE 8+
    javax.crypto pour le chiffrement AES
    java.security.MessageDigest pour le SHA-256
    Eclipse IDE
  
- Comment utiliser
 *   Côté Serveur  *
Ouvrir SecureFileServer dans Eclipse.
Ajouter ou modifier les utilisateurs si nécessaire 
Lancer SecureFileServer.java.
Le serveur écoute sur le port que vous avez défini (ex. 5000 ou 5050).

 *   Côté Client   *
Ouvrir SecureFileClient dans Eclipse.
Lancer SecureFileClient.java.
Remplir les informations demandées :
IP du serveur : par exemple 172.20.10.5
 - Port : par exemple 5050
 - Login / mot de passe : par exemple Boutaina / 0000
 - Chemin complet du fichier à envoyer : par exemple C:\Users\lenovo\OneDrive\Bureau\test.txt
Vérification
 - Le serveur crée le fichier reçu avec le préfixe received_.
 - Si le transfert se passe correctement, le client affiche :TRANSFER_SUCCESS
Sécurité
 - Chiffrement AES/ECB/PKCS5Padding pour protéger le contenu.
 - Hachage SHA-256 pour vérifier l’intégrité.
 - Authentification simple via une Map côté serveur.
Structure du projet
   ProjectSecureFile/
├─ SecureFileServer.java
├─ SecureFileClient.java
├─ CryptoUtils.java
└─ README.md
    
Realiser par: Ayoub Boutaina
              Laassal Asmaa
              Wardy Zakia
