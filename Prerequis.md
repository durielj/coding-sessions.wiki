# Prérequis : 
Vous avez la possibilité de suivre la vidéo pas à pas ci dessous pour préparer un environnement complet :
* [[Tutoriel Video] Installer VS Code, .Net Core, C# Support, Premier projet](https://channel9.msdn.com/Blogs/dotnet/Get-started-VSCode-Csharp-NET-Core-Windows)

Ou suivre les instructions ci-dessous qui décrivent ces mêmes étapes (avec les liens vers les versions à jour):
* Installer Visual Studio Code : https://code.visualstudio.com/ 
* Installer le dotnet-core-SDK : 
    * [[Github] DotNet Core v3.0.1](https://dotnetcli.blob.core.windows.net/dotnet/Sdk/release/3.0.1xx/dotnet-sdk-latest-win-x64.exe)
    * [[GitHub] DotNet Core - Accueil : si le lien au dessus ne fonctionne pas](https://github.com/dotnet/core-sdk)
* Installer le support C# dans VS Code :
    * [[Docs] Extension VS Code pour C# Support ](https://code.visualstudio.com/Docs/languages/csharp)
> L'installation se fait depuis VS Code en cherchant 'C#' dans la vue des extensions (Ctrl+Shift+X pour ouvrir la fenêtre depuis VS Code). Si vous ouvrez un projet C# sans cette extension installée, VS Code vous proposera de l'installer à l'ouverture du fichier C#.

Une fois l'environnement installé, il ne vous restera plus qu'à créer votre projet console C#: 

* Créer un dossier dans votre explorateur de fichier (Win + E) pour le programme puis ouvrir un invite de commande (cmd) depuis ce dossier : Windows + R > cmd (entrée)
Commande Windows - Ouvrir le dossier créé
`cd <Chemin créé pour l'exercice>`
Commande Windows - Créer le projet C#
`dotnet new console -o HowMuch`

Une fois fait, il ne reste plus qu'à ouvrir le projet en faisant 'clic droit' sur le dossier, puis "Ouvrir avec VS Code".

Voilà, vous êtes prêts à commencer à coder :)

*Important pour le jeu : *
1. Fermer VS Code
2. Télécharger le dossier [.VSCode]() et remplacer celui présent dans le dossier que vous avez créé. Cette opération vous permettra de fournir des données d'entrée au jeu depuis la console de debugging.