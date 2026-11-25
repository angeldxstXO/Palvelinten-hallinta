# x) Lue ja tiivistä
- Size and Complexity of Some DSLs: Salt ja Puppet omaavat yhteensä yli 600 erilaista ominaisuutta. Salt 510 ja Puppet 113.
- Use of DSL Functions in Case Configuration: Eniten käytetyt komennot näistä kaikista ovat case, file, package, service ja exec.
- Dependencies Between Main Functions: Tärkeimmät rakennuspalikat palvelinten hallintaan ovat package, file, service, user, group, directory ja symlink. Näistä koostuu Daemon ja App setup, User management sekä File manipulation.

# a) Räpylä
  Päätin asentaa tätä tehtävää varten Caddyn. Aloitin lataamalla Caddyn komennolla `sudo apt install caddy`, sitten laitoin sen päälle ja katsoin statuksen `sudo systemctl enable caddy` ja `sudo systemctl status caddy`. Tässä vaiheessa huomasin, että Active status näyttää failed. Älysin tämän johtuneen siitä, että edellisissä tehtävissä Nginx oli jäänyt päälle bootissa. Laitoin Nginx pois päältä ja sitten Caddyn uudelleen päälle ja nyt se toimii.\
  <img width="870" height="58" alt="image" src="https://github.com/user-attachments/assets/6ec55785-e3fd-4596-8e65-e330444098d5" />

# b) Automaatti
  Ihan aluksi pitää poistaa Caddy komenolla `sudo apt remove --purge caddy`  
  Sitten luodaan taas uusi hakemisto `mkdir -p roles/caddy/tasks/` ja tehdään sinne uusi main.yml tiedosto microlla, johon tulee seuraava sisältö:\
  <img width="589" height="231" alt="image" src="https://github.com/user-attachments/assets/6572d0a5-0df2-4c99-ba88-7976e78592d7" />  

  Tämän jälkeen, muistetaan lisätä site.yml tiedostoon rooli Caddy. Site.yml on nyt päivitetty ja voimme ajaa komennon `ansible-playbook site.yml --ask-become-pass` sekä antaa salasanan. Lopputuloksena nähdään, että task caddy : Caddyn asennus on muuttunut. Caddyn status voidaan tarkistaa vielä komennolla `sudo systemctl status caddy`.\
  <img width="1179" height="352" alt="image" src="https://github.com/user-attachments/assets/ddbbbefe-095b-4078-b779-a275d89d7040" />

# c) Asetus
  Tehdään uuteen hakemisoon uusi tiedosto `roles/caddy/templates/Caddyfile.j2`. Kirjoitetaan sinne seuraavat asiat:\
  <img width="673" height="78" alt="image" src="https://github.com/user-attachments/assets/0599119a-7bfb-43f5-a9b9-2f7c7e3343b6" />  

  Tämän jälkeen lisätään `roles/caddy/tasks/main.yml` tiedostoon uusi tehtävä:\
  <img width="636" height="178" alt="image" src="https://github.com/user-attachments/assets/88eb2571-f839-4eb0-baf4-0e6f1bd726f3" />  

  Luodaan `roles/caddy/handlers/main.yml` johon laitamme:\
  <img width="631" height="91" alt="image" src="https://github.com/user-attachments/assets/7455e4d8-1d46-46ea-8f4d-f8cdd4abfdf2" />  

  Ajetaan ansible-playbook jonka jälkeen kokeillaan `curl http://127.0.0.1:8080/` joka tulostaa seuraavan:\
  <img width="598" height="42" alt="image" src="https://github.com/user-attachments/assets/d4498e51-a811-4dc1-8464-3b48c7071280" />  
  Eli asetukset ovat muuttuneet.

# d) Paikka remonttiin
  Tässä halusin kokeilla purge komentoa. Eli siis poistetaan ensin caddy kokonaan.\
  <img width="778" height="379" alt="image" src="https://github.com/user-attachments/assets/1a11cca1-4317-4970-8ad5-d1b674d89b68" />  
  Ajetaan ansible-playbook uudestaan ja voidaan todeta samalla `curl http://127.0.0.1:8080/` komennolla, että tämä korjasi tilanteen.\
  <img width="1213" height="331" alt="image" src="https://github.com/user-attachments/assets/32e3056b-6d1f-4a23-be03-a1f27614f0ab" />  

# e) Idempotentti

Jos nyt ajamme saman ansible-playbook komennon uudestaan voimme huomata, että mitään muutoksia ei tällä kertaa tule. Voidaan siis todeta, että tila on idempotentti.\
<img width="499" height="262" alt="image" src="https://github.com/user-attachments/assets/a1503b16-3e31-4ca6-b38e-dd210a16e2a3" />


# References
  - Karvinen T. 2024. Configuration Management of Distributed Systems over Unreliable and Hostile Networks. Luettavissa: https://westminsterresearch.westminster.ac.uk/item/w7vvz/configuration-management-of-distributed-systems-over-unreliable-and-hostile-networks. Luettu 25/11/2026.  
  - https://caddyserver.com/docs/ sivut  





