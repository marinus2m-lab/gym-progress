Gym Progress 4.5.0

Gebouwd op de bestaande 4.4.0 bronbestanden.

Wijzigingen:
- Derde workout Training C toegevoegd; start leeg en is zelf samen te stellen via de oefeningenbibliotheek of door nieuwe oefeningen toe te voegen.
- Training A en B, hun oefeningen en alle bestaande sessies blijven behouden.
- A, B en C zijn afzonderlijk te beheren; oefeningen toevoegen, bewerken, verwijderen en herschikken per training.
- Trainingshistorie kan per training worden gefilterd; bestaande sessies behouden hun oorspronkelijke planletter.
- Alle reguliere sets worden bij een nieuwe sessie vooraf gevuld met gewicht én reps van de laatst daadwerkelijk afgeronde reguliere set van dezelfde oefening en hetzelfde apparaat. Warming-up blijft apart.
- Gewichten blijven als decimale waarden behouden tot drie decimalen, waaronder stappen van 0,125 kg.
- Compactere dashboardkaarten zonder losse A/B/C-letterbadge en zonder het extra GYM PROGRESS-label boven de dashboardkop.
- Navigatiebalk blijft vast aan de onderkant, met iPhone safe-area en extra ruimte zodat inhoud niet achter de navigatie valt.
- Bestaande check-in/evaluatievrije trainingsstart en directe opslag blijven behouden.
- Supabase payload behoudt A/B en voegt C toe; oude cloudback-ups zonder C blijven leesbaar.

Installatie:
- Publiceer alle bestanden samen op dezelfde locatie/origin.
- Service worker cacheversie is verhoogd naar 4.5.0.
- Maak vooraf een JSON-back-up.
- Na eerste openen op het apparaat: controleer dat bestaande A/B-schema's, historie en Supabase-synchronisatie aanwezig zijn.
