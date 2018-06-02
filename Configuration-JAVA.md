Cordova fonctionne avec le JDK 8 uniquement.

* Installer openjdk : `sudo apt install openjdk-8-jdk`
* Lister les versions de java disponibles : `update-java-alternatives --list`
* Voir la version actuelle : `java -version`
* Changer la version : `sudo update-alternatives --config java` et `sudo update-alternatives --config javac`
* Trouver le dossier de travail de java : `readlink -f $(which java)`
* Changer le dossier de travail de java : `export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64/jre/` (ne pas inclure bin/java à la fin)
* ajouter JAVA_HOME au PATH (si ce n'est pas déjà fait) : `export PATH=$PATH:$JAVA_HOME`
* ajouter les deux dernières lignes (export) au .bashrc
