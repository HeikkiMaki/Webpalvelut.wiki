# Sähköinen asiointipalvelu
Yritys myy ja markkinoi säihköisä palkkatieotpalveluita. Niitä tuotetaan useilla eri tekniikoilla. Yhteistä niillä on se, että asiakas käyttää niitä selaimen avulla. Palveluihin yrityksen web-sivustolta. Palveluita tuottavat palvelimet halutaan suojata suoralta käytöltä. Asiakkaat eivät koskaan pääse niihin internetistä käsiin. Liikenne sallitaan ainostaan edustapalvelimena toimivalla **NGINX**-web-palvelimelle.'

## NGINX-palvelin
Palvelin luodaan **Hyper-V**-virtuaalikoneelle, jonka käyttöjärjestelmä on **Debian 12**.

```
Name: Test1
Generation: Generation 2
Memory: 4096 MB
Network: Default Switch
Hard Disk: D:\Hyper-V\Test1\Test1\Virtual Hard Disks\Test1.vhdx (VHDX, dynamically expanding)
Operating System: Will be installed from M:\lnx\Debian\debian-12.9.0-amd64-netinst.iso
```

Koneelle määriteltiin kiinteä IP-osoite `172.23.209.186`. Muut asetukset ilmenevät seuraavasti taulukosta:

| Asetus | Arvo |
|---|---|
Reititin |
DNS-palvelin 1 | 10.66.0.2
DNS-palvelin 2 | 10.66.0.3
konenimi | debian
verkko (network) |  spatial.intra
pääkäyttäjän salasana | Q2werty
ensimmäinen käyttäjä | user
enismmäisen käyttäjän salasana | Q2werty

Koneen palveluihin lisättiin **SSH**-palvelin. Muutoin asennus tehtiin oletusasetuksin.

Koneen asennuksen jälkeen lisättiin ensimmäinen käyttäjä sudoers-ryhmään: 

```shell
su -
adduser user sudo
getent group sudo
```

Lisäyksen voit thedä debian 12 versioon useilla eri tavoilla ks. https://itslinuxguide.com/add-users-sudoers-file-debian/

### NGINX-palvelun asennus
Web-palvelu asennetaan seuraavia komentoja käyttämällä
```shell
apt uptade
apt install nginx
systemctl enable nginx
```

Viimeinen komento tekee web-palvelimesta automaattisesti käynnistyvän. `systemctl`-komenolla käynnistetään jaa sammutettaan palveluita:

* `systemctl status nginx` näyttää palvelimen tilan ja sen käyttämät resurssit
* `systemctl stop nginx` pysäyttää palvelimen
* `systemctl start nginx` käynnistää palvelimen
* `systemctl restart ngix` käynnistää uudelleen palvelimen. Käytetään päivitysten yhteydessä. 

### Webmin-hallinta
sivujen päivittämistä ja tiedostojen siirtoa helpottamaan asennettiin **webmin**-sovellus:

```shell
apt install curl
curl -o setup-repos.sh https://raw.githubusercontent.com/webmin/webmin/master/setup-repos.sh
bash setup-repos.sh
apt update
apt install webmin --install-recommends -y
systemctl enable webmin
systemctl start webmin
systemctl status webmin
```
Webmin-palveluun päästään todellisen koneen selaimella osoitteessa `http://172.23.219.179:10000`. Palveluun voi kirjatua pääkäyttötunnuksella `root`. Työkalun avulla voidaan suorittaa palvelimen pääkäyttöön liittyvät tehtävät graafisesta käyttöliitymästä käsin. Web-sivujen päivitykseen voidaan käyttää ohjelman `Tools`-ryhmästä löytyvöö `File Manager`-työkalua. NGINX-palvelimen sivut sijaitsevat hakemistossa `var/www/html`. Alkuperäisen `inder.nginx-debian.html`-teidoston voi nimetä uudelleen esim `old.index-debian.html`, jolloin sitä ei enää käsitellä aloitussivuna. Tämän jälkeen kansioon tuodaan uusi aloitussivu `index.html` ja kansio `assets`, jossa on mm.sivuston kuvat. Lataus tehdään `File`-alasvetovalikon toiminolla `Upload`. Kansioiden latauksessa on rastitettava valintaruutu `Directory Upload`.
