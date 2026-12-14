# Huoltovahti

Taloyhtiön kunnossapito- ja huoltotöiden seurantajärjestelmä, joka kokoaa kiinteistön huoltohistorian ja pitkän tähtäimen kunnossapitosuunnitelman (PTS) yhteen paikkaan.

**Live-demo:** [https://huoltovahti.onrender.com](https://huoltovahti.onrender.com) *(Ilmaispalvelimen käynnistyminen lepotilasta kestää n. 30–60 sekuntia)*

### Demotunnukset
* **Osakas (B-talo):** käyttäjätunnus `user` / salasana `user` *(voi selata koko yhtiön historiaa sekä kirjata ja muokata oman talon toteutuneita huoltotöitä)*
* **Hallituksen jäsen:** käyttäjätunnus `admin` / salasana `admin` *(hallinnoi kaikkia kiinteistön ja yhteisten alueiden töitä sekä tulevia kunnossapitosuunnitelmia)*

---

## Keskeiset ominaisuudet

* **Roolipohjainen käyttöoikeuksien hallinta:** Osakkaat näkevät koko yhtiön huoltohistorian, mutta voivat muokata vain oman talonsa toteutuneita töitä. Hallitus voi hallinnoida kaikkia huoltotöitä sekä kunnossapitosuunnitelmaa.
* **Vastuunjaon ja tekijätietojen kirjaus:** Jokaiselle työlle kirjataan vastuutaho (Osakas / Taloyhtiö), maksaja, tekijä (omatoiminen / urakoitsija Y-tunnuksineen) sekä kategoria.
* **Huoltotöiden suodatus:** Huoltotöitä voi suodattaa kategorian ja kohteen perusteella.
* **Moni-moneen-tietomalli:** Yksi kunnossapitotyö voi kohdistua yhteen tai useampaan rakennukseen tai yhteiseen alueeseen samanaikaisesti.

## Käytetyt teknologiat

* **Backend:** Java, Spring Boot, Spring Security, Spring Data JPA / Hibernate
* **Frontend:** Thymeleaf, HTML5, CSS3, Bootstrap
* **Tietokanta:** PostgreSQL (Demossa Neon.tech)
* **Julkaisu:** Docker, Render.com
