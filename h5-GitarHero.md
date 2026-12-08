# x) Lue ja tiivistä

## What is Git?
  - Hajautettu versionhallintajärjestelmä, jokaisella käyttäjällä on koko projektihistoria omalla koneella.
  - Suurin osa Gitin toiminnoista onnistuu paikallisesti, joten sitä voi käyttää ilman nettiyhteyttä.
  - Tiedostot ovat kolmessa tilassa: modified, staged ja committed.

## Gitin käyttö
  - git add: lisää valitun tiedoston muutokset valmistelualueelle seuraavaa tallennusta varten.
  - git commit: tallentaa valmistelualueen muutokset uutena versiona paikalliseen Git-historiaan. Commit viesti kertoo mitä on muutettu.
  - git push: lähettää paikalliset commitit etärepositorion.
  - git pull: hakee etärepositorion uusimmat muutokset. 

# a) Online
  <img width="1395" height="709" alt="image" src="https://github.com/user-attachments/assets/9203e634-cb60-43e6-a252-51ecc4c3d95e" />  

  Tässä vielä linkki sinne: https://github.com/angeldxstXO/sunshine

# b) Dolly

  Kopioin aluksi koneelle sunshine repon komennolla `git clone https://github.com/angeldxstXO/sunshine.git`. Sitten siirryin hakemistoon `cd sunshine`. Lisäsin sunshine hakemistoon tiedoston esimerkki.txt\
  <img width="349" height="61" alt="image" src="https://github.com/user-attachments/assets/ceaa8795-5d1a-40c3-9182-da05a518b5be" />  

  Seuraavaksi`git add .` ja `git commit` komennoilla eteenpäin. Jouduin tässä vaihtamaan sähköpostin, koska se oli automattisesti luotu Debain 13 koneen alkuasetusten perusteella. Käytin tässä `git config --global --edit` ja `git commit --amend --reset-author` korjaamaan asian. Git commit tekstiksi laitoin "Add esimerkki.txt". Sitten pusketaan ne palvelimelle `git push` komennolla.\

  <img width="1405" height="468" alt="image" src="https://github.com/user-attachments/assets/b41f6719-791b-40c1-b147-561fefed7474" />  
  Tässä näkyy, että push komento on mennyt läpi.

# c) Doh!

  Lisäsin aluksi sunshine hakemistoon tiedoston `touch ignore.txt`. Lisätään se `git add ignore.txt` ja katsotaan tilanne `git status` komennolla.  
  Poistetaan tämä muutos kokonaan käyttäen `git reset --hard` komentoa. ignore.txt on poistunut hakemistosta kokonaan.\
  <img width="526" height="427" alt="image" src="https://github.com/user-attachments/assets/a25478f8-24f6-400d-83fd-585ac882b9b7" />

# d) Tukki

  Logista voidaan nähdä tuo Add esimerkki.txt aikasemmasta tehtävästä.\
  <img width="505" height="136" alt="image" src="https://github.com/user-attachments/assets/e949a447-e9df-4359-8d14-4ccd98f0faed" />

  `git config --list` komenolla näkyy myös nimi ja email jonka vaihdoin aiemmin.\
  <img width="469" height="76" alt="image" src="https://github.com/user-attachments/assets/b7ea0d8c-f7bc-4e45-aa81-de7718397e9a" />

# e) Gitanbile

  Kopioin aluksi kotihakemistosta ansible hakemiston sunshine hakemistoon komennolla `cp -r ansible/ sunshine/`. Muutin roles/hello/tasks/main.yml tiedostoon teksin "Hello Sunshine" ja ajoin playbookin. Sitten vain `git add --all` ja `git commit`, sekä `git push` ja nyt ansible kansio näkyy GitHubissa: https://github.com/angeldxstXO/sunshine/tree/main/ansible


# References
  - Foster G. 2024. Git add, commit and push. Luettavissa: https://graphite.com/guides/git-add-commit-push. Luettu: 8/12/2026.\
  - GitLab Docs. Common Git commands. Luettavissa: https://docs.gitlab.com/topics/git/commands/. Luettu: 8/12/2026.\
  - Chacon and Staub. 2014. What is Git? Luettavissa: https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F. Luettu: 8/12/2026.\
