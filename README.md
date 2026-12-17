# JARVIS Voice Control (Android starter project)

Projekt je početna, lokalna Android aplikacija na Kotlinu. Otvara se u Android Studio.

## Trenutne mogućnosti
- Aktivacija naredbe samo kad prepoznaje riječ „Jarvis” (ili varijantu iz koda).
- Hrvatsko prepoznavanje govora putem Android SpeechRecognizer.
- Otvaranje instaliranih aplikacija po nazivu.
- Globalna navigacija Natrag / Početni zaslon.
- Pomicanje gore/dolje na zaslonu putem Android Accessibility Service.
- Pojačavanje i smanjivanje glasnoće.
- Otvaranje sistemskih postavki Wi-Fi i Bluetootha.
- Govorni odgovori putem Android TextToSpeech.

## Postavljanje
1. Instaliraj Android Studio na računalo.
2. Otvori mapu `JarvisVoiceControl` kao postojeći projekt.
3. Pričekaj Gradle Sync i instaliraj aplikaciju na Android uređaj.
4. Otvori aplikaciju i dopusti mikrofon.
5. Uključi JARVIS u Postavke > Pristupačnost > Preuzete aplikacije/usluge.
6. Vrati se u JARVIS i pritisni „Pokreni JARVIS”.
7. Reci: „Jarvis, otvori YouTube”.

## Važna ograničenja
- Ovo je izvorni projekt koji se može graditi u Android Studiju; nije gotov APK.
- Android zahtijeva vidljivu obavijest za foreground servis koji koristi mikrofon. Novije verzije Androida ograničavaju pokretanje mikrofonskih servisa iz pozadine.
- `SpeechRecognizer` nije namijenjen neprekidnom slušanju kao profesionalni wake-word engine. Ovaj prototip ponovo pokreće prepoznavanje nakon svakog rezultata; pouzdanost i potrošnja baterije ovise o uređaju i Googleovoj usluzi govora.
- Za pouzdan „uvijek sluša” rad u produkciji treba dodati namjenski offline wake-word engine (npr. Porcupine ili vlastiti model), upravljanje audio fokusom, ponovno pokretanje nakon prekida i testiranje po verzijama Androida.
- Android ne dopušta aplikaciji proizvoljno mijenjanje svih sigurnosnih/sistemskih postavki. Neke radnje traže korisničku potvrdu ili otvaranje sistemskih postavki.
- Accessibility Service daje široke mogućnosti pristupa ekranu. Uključi ga samo ako razumiješ dozvolu i koristi ga samo na svom uređaju.
- Otvaranje aplikacija koristi QUERY_ALL_PACKAGES; za objavu na Google Playu ta je dozvola ograničena pravilima trgovine i treba opravdati uporabu.

## Primjeri
- „Jarvis, otvori YouTube”
- „Jarvis, natrag”
- „Jarvis, početni zaslon”
- „Jarvis, skrolaj dolje”
- „Jarvis, pojačaj glasnoću”
- „Jarvis, uključi Wi-Fi”

Ovo je MVP temelj, a ne potpuna zamjena za sistemski asistent. Prije korištenja na svakodnevnom uređaju potrebno je testiranje na konkretnom Android modelu.
