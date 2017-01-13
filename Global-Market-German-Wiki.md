Anleitung:
    1. FS17_GlobalMarket.zip und FS17_GlobalStorage in deinen LandwirtshcaftsSimulator17/mods Ordner kopieren
    2. Den Ordner "globalMarket"  in deinen LandwirtshcaftsSimulator17 Ordner kopieren. Achtung! Nicht in den mods Ordner sondern eine Ebene darüber also in der Form:
                LandwirtshcaftsSimulator17/globalMarket
    3. Schau in die config Datei globalMarket/economy_data.xml rein
        3.1: Den Nutzernamen kann man optional eintragen unter <username>
        3.2: Du kannst wählen zu welchen "hub" du dich verbinden möchtest.
             "global" ist der Standard Hub auf den jeder Zugriff haben sollte
             "dein_hub_name" kannst du dort auch eintragen, falls du einen privaten hub haben möchtest
        3.3: Falls du kein Geld für die Waren bezahlen/erhalten möchtest, setze eine 0 anstelle der 1 in <useMoney>. Beim "global" hub wird dies allerdings nicht beachtet und wird immer als 1 gewertet
        3.4: Falls du einen eigenen Server hast und nicht auf meinen Standard Server verbinden möchtest, trag unter <servername> die IP ein. Lokal wäre übrigens "127.0.0.1"
             Um einen lokalen Server zu starten starten, führe die server.exe im globalMarket Ordner aus
    4. Starte die client.exe im globalMarket Ordner. Der client muss immer laufen wenn du verbunden sein möchtest.
    5. Spiel starten und nicht vergessen beide Mods auszuwählen
    6. Einmal unter platzierbaren Gebäuden das "Global Storage" aufstellen. Spiel speichern und neustarten
    7. Ab jetzt sollte der Inhalt vom "Global Storage" gebäude mit dem gewählten hub auf dem gewählten Server synchronisisert sein

