# Download
Standalone: .Net Core Framework wird mit geliefert 

[Preview](https://github.com/Rafael94/RcDiscordBot/actions/workflows/publish.yml)
[Stable](https://github.com/Rafael94/RcDiscordBot/releases)


# Installation

## Lavalink
[Lavalink](https://github.com/Frederikam/Lavalink) ist eine in Java geschriebene Anwendung für das Abspielen der Musik. Die Anwendung benötigt für die Ausführung Java, aktuell (07.04.2021) wird Java 13 empfohlen. Im [Lavalink Repository](https://github.com/Frederikam/Lavalink/releases) könnt ihr die aktuellen Lavalink Version herunterladen. Im gleichen Ordner wie `Lavalink.jar` muss sich die `application.xml` befindet. Eine Beispieldatei ist [hier](https://github.com/Frederikam/Lavalink/blob/master/LavalinkServer/application.yml.example) zu finden.

Im Anschluss kann die Anwendung mit `java -jar Lavalink.jar` gestartet werden.

## Bot
Bei der Standalone Variante ist das .Net Core enthalten, wodurch die Installation von .Net Core entfällt. Bei der portablen Version muss die .Net Core Runtime installiert werden. Diese kann [hier](https://dotnet.microsoft.com/download/dotnet/5.0/runtime) heruntergeladen werden.

Nachdem das Zip-Archiv entpackt worden ist, kann der Bot [konfiguriert](https://github.com/Rafael94/RcDiscordBot/wiki/Einstellungen) werden. Im Anschluss kann der Bot (`DiscordMusicBot.Service.exe`) gestartet werde. Falls erwünscht kann der Bot als Windows Dienst hinterlegt werden (sc.exe create RCDiscordBot binpath="c:\xxx\Rc.DiscordBot.exe").
