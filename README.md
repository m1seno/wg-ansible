# WireGuard Remote Service Access – Ansible

Ansiblella automatisoitu WireGuard-etähuoltoratkaisu kameravalvontajärjestelmien ja verkkotallentimien (NVR) etähallintaan.

Projektin tavoitteena on mahdollistaa suojattu huoltoyhteys asiakaskohteeseen ilman asiakaskohteen julkista IP-osoitetta tai saapuvan liikenteen porttiohjauksia. Julkisella IP-osoitteella varustettu Debian VPS toimii WireGuard-yhteyksien keskuspisteenä (hub).

Projekti on toteutettu palvelinten hallinnan kurssin lopputyönä.

## Arkkitehtuuri

```text
Fedora Client                 Debian VPS                 Keenetic Hero 5G
10.77.0.2/32                 10.77.0.1/24                10.77.0.3/24
     |                            |                            |
     +------- WireGuard ----------+--------- WireGuard --------+
                                                               |
                                                        Asiakkaan LAN
                                                        192.168.1.0/24
                                                               |
                                                             NVR
                                                        192.168.1.100
                                                         HTTPS / 443
```

| Laite | Tehtävä | Käyttöjärjestelmä |
| --- | --- | --- |
| VPS | VPN-keskuspiste ja liikenteen reititys | Debian |
| Client | Ansible-ohjauskone ja etähuoltokone | Fedora |
| Keenetic | Asiakaskohteen VPN-reititin | KeeneticOS |
| NVR | Etähuollettava verkkotallennin | Laitekohtainen |

Fedora ja Keenetic muodostavat VPN-yhteydet VPS-palvelimeen. Tallentimen huoltoliikenne kulkee VPN-tunnelin kautta, mutta muu Fedoran verkkoliikenne käyttää normaalia internet-yhteyttä (split tunneling).

## Esivaatimukset

- Fedora-työasema, jossa käyttäjällä on sudo-oikeudet.
- Debian VPS, jolla on julkinen IP-osoite, toimiva SSH-yhteys ja sudo-oikeuksilla varustettu käyttäjä. Projektissa VPS:n käyttäjällä on salasanaton sudo-oikeus.
- Keenetic Hero 5G (KN-4110) tai yhteensopiva reititin. Toteutus on kehitetty KeeneticOS 5.01.C.10.0-0 -versiolla.
- Keeneticin internet-yhteys ja SSH-palvelu on otettu käyttöön. WireGuard VPN -komponentti on asennettu reitittimeen etukäteen.
- Fedora pystyy tavoittamaan Keeneticin hallintaosoitteen lähiverkossa käyttöönoton aikana.
- NVR:n verkkoasetukset ja HTTPS-hallinta on määritetty etukäteen.
- VPS:n mahdollinen palveluntarjoajan palomuuri sallii SSH-hallinnan ja UDP-portin 51820.
- VPS:n UFW-palomuuri on asennettu ja käytössä. Varmista SSH-säännön olemassaolo ennen palomuurin käyttöönottoa.

WireGuard-paketit asennetaan Debianille ja Fedoralle automaattisesti playbookilla. Keeneticin ohjelmistokomponenttien asennus ei kuulu automaatioon.

## 1. Ansible-ympäristön asentaminen

Asenna Fedoralle Git, Ansible ja SSH-salasanatunnistautumisessa tarvittaessa käytettävä `sshpass`:

```bash
sudo dnf install git ansible sshpass
```

Asenna UFW-moduulin sisältävä Ansible-kokoelma:

```bash
ansible-galaxy collection install community.general
```

Tarkista asennus:

```bash
ansible --version
ansible-galaxy collection list community.general
```

## 2. Projektin lataaminen

```bash
git clone https://github.com/m1seno/wg-ansible.git
cd wg-ansible
```

Jos repositorio on yksityinen, käytä GitHubin tunnistautumista tai SSH-osoitetta:

```bash
git clone git@github.com:m1seno/wg-ansible.git
```

## 3. Laitteiden valmistelu

### Debian VPS

Varmista, että SSH-kirjautuminen toimii ja Ansible-käyttäjällä on tarvittavat sudo-oikeudet. Debianissa täytyy olla Python 3 Ansible-moduuleja varten sekä UFW-palomuuri.

Tarvittaessa asenna puuttuvat paketit VPS:llä:

```bash
sudo apt update
sudo apt install python3 ufw
```

Jos otat UFW:n käyttöön ensimmäistä kertaa, salli ensin SSH:n käyttämä portti. Esimerkki olettaa portin 22:

```bash
sudo ufw allow 22/tcp
sudo ufw enable
```

Testaa SSH Fedoralta (korvaa esimerkkiosoite oikealla VPS:n osoitteella):

```bash
ssh ansimi@203.0.113.10
```

### Keenetic

1. Määritä admin-käyttäjän salasana ja toimiva internet-yhteys.
2. Asenna SSH- ja WireGuard VPN -komponentit reitittimen käyttöliittymästä.
3. Ota SSH-hallinta käyttöön lähiverkosta.
4. Kytke Fedora ja NVR reitittimen lähiverkkoon käyttöönottoa varten.

Testaa SSH-yhteys Fedoralta:

```bash
ssh admin@192.168.1.1 'show interface Home'
```

### NVR

Tässä toteutuksessa käytetään seuraavia verkkoasetuksia:

| Asetus | Arvo |
| --- | --- |
| IP-osoite | `192.168.1.100` |
| Aliverkon peite | `255.255.255.0` |
| Oletusyhdyskäytävä | `192.168.1.1` |
| HTTPS-portti | `443` |

Varmista, että tallennin on kytketty Keeneticin lähiverkkoon ja sen HTTPS-hallinta toimii paikallisesti.

## 4. Inventoryn määrittäminen

Muokkaa projektin `hosts.ini`-tiedostoa. Seuraava on esimerkki:

```ini
[VPS]
VPS ansible_host=203.0.113.10 ansible_user=ansimi

[Client]
Client ansible_connection=local

[Keenetic]
Keenetic ansible_host=192.168.1.1 ansible_user=admin
```

Säilytä nykyisen inventoryn toimiva ryhmittely, jos se poikkeaa esimerkistä. Hostien nimien `VPS`, `Client` ja `Keenetic` täytyy vastata playbookin kohteita ja `hostvars`-viittauksia.

Tarkista inventoryn rakenne:

```bash
ansible-inventory --graph
```

Keenetic ei tarvitse Pythonia, sillä sen konfigurointiin käytetään Ansiblen `raw`-moduulia. Keeneticin play-lohkossa käytetään asetuksia `gather_facts: false` ja `become: false`.

## 5. Muuttujien määrittäminen

Projektin yhteiset konfiguraatiomuuttujat sijaitsevat tiedostossa `group_vars/all.yml`.

Tarkista ainakin seuraavat asetukset ennen playbookin suorittamista:

```yaml
# WireGuard network
wireguard_vps_ip: 10.77.0.1
wireguard_client_ip: 10.77.0.2
wireguard_keenetic_ip: 10.77.0.3

# WireGuard server
wireguard_endpoint_ip: 203.0.113.10
wireguard_port: 51820

# Keenetic interface
keenetic_wg_interface: Wireguard0
keenetic_wg_description: Remote_service_access
keenetic_wg_netmask: 255.255.255.0

# Keepalive
keenetic_wg_keepalive: 25
wireguard_client_keepalive: 25

# Maintenance target
maintenance_ip: "{{ wireguard_client_ip }}"
nvr_ip: 192.168.1.100
nvr_port: 443
```

> `203.0.113.10` on dokumentaatioon varattu esimerkkiosoite. Korvaa se VPS:n todellisella julkisella IP-osoitteella sekä inventoryssa että muuttujatiedostossa. Yllä on vain ote muuttujatiedostosta: säilytä myös muut projektin tarvitsemat muuttujat, komentopohjat ja regex-lausekkeet.

WireGuard-avaimet luodaan automaattisesti. Julkisten avainten viittaukset määritellään samassa muuttujatiedostossa:

```yaml
wireguard_vps_public_key: "{{ hostvars['VPS'].wireguard_public_key }}"
wireguard_client_public_key: "{{ hostvars['Client'].wireguard_public_key }}"
wireguard_keenetic_public_key: "{{ hostvars['Keenetic'].wireguard_public_key }}"
```

Avaimet luetaan host-kohtaisiin Ansible-facteihin playbookin ajon aikana. Avaimia ei tarvitse syöttää manuaalisesti.

## 6. Playbookin suorittaminen

Ennen ensimmäistä ajoa varmista, ettei Debianilla tai Fedoralla ole aikaisemmin manuaalisesti käynnistettyä `wg0`-liitäntää, joka estäisi systemd-palvelun käynnistymisen. Älä pysäytä käytössä olevaa VPN-yhteyttä, jos se on ainoa hallintareittisi.

Tarkista playbookin syntaksi:

```bash
ansible-playbook site.yml --syntax-check
```

Suorita koko playbook Fedoralla:

```bash
ansible-playbook site.yml -k -K
```

- `-k` (`--ask-pass`): kysyy SSH-salasanan Keeneticille.
- `-K` (`--ask-become-pass`): kysyy sudo-salasanan Fedoralle.

VPS:lle käytetään SSH-avainta ja projektin mukaisesti salasanatonta sudoa. Jos `ask_pass` ja `become_ask_pass` on jo asetettu `ansible.cfg`-tiedostossa, riittää myös:

```bash
ansible-playbook site.yml
```

Playbookin suoritusjärjestys:

1. Debian: WireGuard-paketit, IP forwarding, UFW-säännöt ja avainten luominen.
2. Fedora: WireGuard-paketit ja avainten luominen.
3. Keenetic: WireGuard-liitäntä, avain, palomuuri, peer ja aktivointi.
4. Debian: `wg0.conf`-tiedosto ja WireGuard-palvelu.
5. Fedora: `wg0.conf`-tiedosto ja WireGuard-palvelu.

Koko playbook tulee suorittaa, koska laitteiden konfiguraatiot tarvitsevat samalla ajokerralla muodostetut Ansible-factit. Pelkkä `--limit Keenetic` ei riitä peer-konfiguraatioon ilman VPS:n avainta.

## 7. Yhteyden tarkistaminen

Tarkista Fedoralla ja VPS:llä WireGuardin tila:

```bash
sudo wg show
sudo systemctl is-active wg-quick@wg0
```

VPS:llä pitäisi näkyä kaksi peeriä (Fedora ja Keenetic) sekä onnistuneet handshaket. Fedoralla pitäisi näkyä yksi peer (VPS).

Tarkista Fedoralta yhteys VPS:n VPN-osoitteeseen ja reitti NVR:lle:

```bash
ping -c 4 10.77.0.1
ip route get 192.168.1.100
```

Tallentimen reitin pitäisi kulkea `wg0`-liitännän kautta. Tarkista myös Keeneticin tunnelin tila lähiverkosta:

```bash
ssh admin@192.168.1.1 'show interface Wireguard0'
```

Toimivassa tunnelissa odotetaan arvoja `link: up`, `connected: yes` ja `online: yes`.

Testaa NVR:n HTTPS-hallintayhteys:

```bash
curl -vk --connect-timeout 5 https://192.168.1.100
```

`-k` ohittaa TLS-varmenteen tarkistuksen vain tätä vianetsintätestiä varten. Käytä luotettua varmennetta varsinaisessa käytössä.

Jos yhteys toimii, voit avata tallentimen hallintaliittymän selaimella osoitteessa `https://192.168.1.100`. Palomuurin vuoksi ping tallentimelle tai Keeneticin VPN-osoitteeseen ei välttämättä vastaa, vaikka HTTPS-yhteys toimisi.

## 8. Idempotenssin testaaminen

Suorita sama playbook uudelleen muuttamatta asetuksia:

```bash
ansible-playbook site.yml -k -K
```

Odotettu lopputulos:

```text
PLAY RECAP
Client   : changed=0  unreachable=0  failed=0
Keenetic : changed=0  unreachable=0  failed=0
VPS      : changed=0  unreachable=0  failed=0
```

Linux-rooleissa Ansible-moduulit tunnistavat tiedosto- ja palvelumuutokset automaattisesti. Keeneticillä running-config luetaan ennen ja jälkeen konfiguroinnin. Muuttuvat metatietorivit (`Agent` ja `Last change`) suodatetaan vertailusta. Handler tallentaa reitittimen konfiguraation muutoksen havaittuaan.

`changed=0` tarkoittaa, ettei hallittu konfiguraatio muuttunut. Keeneticin CLI-komentoja voidaan silti suorittaa uudelleen. Tunnelin toiminnallinen tila on siksi tarkistettava erikseen. `--check` ei simuloi Keeneticin konfigurointia eikä kaikkia avaimista riippuvia vaiheita.

## Projektin rakenne

```text
wg-ansible/
├── ansible.cfg
├── hosts.ini
├── site.yml
├── group_vars/
│   └── all.yml
├── roles/
│   ├── firewall/
│   ├── wireguard_server/
│   ├── wireguard_client/
│   ├── wireguard_keys/
│   └── wireguard_keenetic/
│       ├── handlers/
│       │   └── main.yml
│       └── tasks/
│           ├── main.yml
│           ├── interface.yml
│           ├── keys.yml
│           ├── config.yml
│           ├── firewall.yml
│           ├── peer.yml
│           └── activate.yml
├── README.md
└── LICENSE
```

Linux-roolit noudattavat package–file–service-mallia. Keenetic-rooli käyttää CLI-komentoja ja konfiguraation vertailua muutosten tunnistamiseen.

## Tietoturva ja rajoitukset

- WireGuardin yksityiset avaimet ja salasana-arvot eivät kuulu Git-repositorioon.
- Linuxin avain- ja konfiguraatiotiedostot suojataan tiedosto-oikeuksilla `0600`. Salaisuuksia käsittelevissä taskeissa käytetään `no_log: true` -asetusta.
- VPS:n UFW sallii reititetyn liikenteen huoltokoneelta NVR:n IP-osoitteeseen. Keeneticin ACL rajaa tallentimen huoltoyhteyden TCP-porttiin 443.
- Nykyinen toteutus on tarkoitettu yhdelle huoltokoneelle ja yhdelle asiakaskohteelle. Olemassa olevien ylimääräisten peerien tai palomuurisääntöjen poistamista ei ole automatisoitu.
- Playbookin onnistunut suoritus ei yksinään todista VPN-yhteyden tai palomuurin toimivuutta. Koko yhteysketju ja käyttöoikeusrajaukset on testattava ennen tuotantokäyttöä.

## Lisenssi

Projektin lisenssiehdot löytyvät [LICENSE](LICENSE)-tiedostosta.
