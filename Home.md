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

Koneelle määriteltiin kiinteä IP-osoite `172.23.209.186`.