# 🏠 Windows Homelab – Active Directory Domain Controller

> Windows Server 2022 alapú labor környezet Active Directory Domain Services-szel, felhasználókezeléssel és DNS szolgáltatással.

![Platform](https://img.shields.io/badge/Platform-Windows%20Server%202022-blue)
![AD DS](https://img.shields.io/badge/Active%20Directory-Domain%20Services-green)
![DNS](https://img.shields.io/badge/DNS-Integrated-orange)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)

---

## 📋 Projekt leírás

Ez a projekt egy otthoni labor (homelab) környezet felépítését dokumentálja Windows Server 2022 alapokon. A cél egy működő Active Directory tartomány létrehozása, felhasználók és csoportok kezelése, valamint a kapcsolódó DNS szolgáltatás konfigurálása.

### Projekt célok:
- Windows Server 2022 alapkonfiguráció (gépnév, statikus IP, időzóna)
- Active Directory Domain Services telepítése és Domain Controller promotálás
- Szervezeti egységek (OU) struktúra kialakítása
- Felhasználók és biztonsági csoportok létrehozása
- DNS szolgáltatás ellenőrzése és dokumentálása

---

## 🖥️ Labor környezet

### Szerver konfiguráció

| Beállítás | Érték |
|-----------|-------|
| Gépnév | DC01 |
| Operációs rendszer | Windows Server 2022 Datacenter |
| Domain | homelab.local |
| IP cím | 192.168.100.50 |
| Subnet mask | 255.255.255.0 |
| Default gateway | 192.168.100.1 |
| DNS szerver | 127.0.0.1 (saját maga) |

### Telepített szerepkörök

- **Active Directory Domain Services (AD DS)** - tartományvezérlő
- **DNS Server** - névfeloldás (AD-integrált)

---

## 📁 Active Directory struktúra

```
homelab.local (Domain)
├── Builtin
├── Computers
├── Domain Controllers
│   └── DC01
├── Users
│   └── Administrator
└── Labor (OU)
    ├── Felhasznalok (OU)
    │   └── Teszt Felhasznalo (tesztuser)
    └── Csoportok (OU)
        └── IT_Support (Security Group)
```

### Létrehozott objektumok

| Típus | Név | Hely |
|-------|-----|------|
| Organizational Unit | Labor | homelab.local |
| Organizational Unit | Felhasznalok | Labor |
| Organizational Unit | Csoportok | Labor |
| Security Group | IT_Support | Labor/Csoportok |
| User | Teszt Felhasznalo (tesztuser) | Labor/Felhasznalok |

---

## 🚀 Telepítési lépések

### 1. Szerver alapkonfiguráció

#### Gépnév beállítása
1. Server Manager > Local Server
2. Computer name > Change
3. Új név: `DC01`
4. Újraindítás

#### Statikus IP konfiguráció
1. Network Connections > Ethernet > Properties
2. IPv4 Properties:
   - IP: `192.168.100.50`
   - Subnet: `255.255.255.0`
   - Gateway: `192.168.100.1`
   - DNS: `127.0.0.1`

#### Időzóna beállítása
1. Server Manager > Local Server > Time zone
2. (UTC+01:00) Budapest

### 2. Active Directory Domain Services telepítése

#### Role telepítés
1. Server Manager > Add roles and features
2. Role-based installation > Next
3. Server Roles: **Active Directory Domain Services** ✔️
4. Add Features > Next > Next > Install

#### Domain Controller promotálás
1. Server Manager > sárga háromszög > Promote this server to a domain controller
2. Add a new forest
3. Root domain name: `homelab.local`
4. DSRM jelszó megadása
5. DNS Server: ✔️ (automatikus)
6. NetBIOS: HOMELAB
7. Install > automatikus újraindítás

### 3. AD felhasználók és csoportok

#### Organizational Unit létrehozás
1. Server Manager > Tools > Active Directory Users and Computers
2. Jobb klikk homelab.local > New > Organizational Unit
3. Létrehozás: `Labor`, `Felhasznalok`, `Csoportok`

#### Csoport létrehozás
1. Jobb klikk Csoportok OU > New > Group
2. Név: `IT_Support`
3. Scope: Global, Type: Security

#### Felhasználó létrehozás
1. Jobb klikk Felhasznalok OU > New > User
2. Név: `Teszt Felhasznalo`, Logon: `tesztuser`
3. Jelszó beállítása
4. Member Of: IT_Support csoport

---

## 📸 Screenshotok

### Szerver alapkonfiguráció
![Local Server Config](screenshots/local_Server_config.png)

### Gépnév beállítása
![Computer Name](screenshots/change_Server_name.png)

### IP konfiguráció
![IPv4 Config](screenshots/IPv4_config.png)

### Időzóna beállítása
![Time Zone](screenshots/Time_zone_config.png)

### AD DS telepítés
![AD DS Installation](screenshots/AD-DS.png)

### Domain Controller
![DC01 Server](screenshots/DC01_Server.png)

---

## 🔧 Hasznos PowerShell parancsok

### AD információk lekérdezése

```powershell
# Domain információk
Get-ADDomain

# Domain Controllerek listázása
Get-ADDomainController -Filter *

# Összes felhasználó listázása
Get-ADUser -Filter * | Select-Object Name, SamAccountName

# Összes csoport listázása
Get-ADGroup -Filter * | Select-Object Name, GroupScope

# Felhasználó csoporttagságai
Get-ADPrincipalGroupMembership -Identity "tesztuser"
```

### Felhasználó kezelés

```powershell
# Új felhasználó létrehozása
New-ADUser -Name "Új Felhasználó" -SamAccountName "ujuser" -Path "OU=Felhasznalok,OU=Labor,DC=homelab,DC=local"

# Felhasználó hozzáadása csoporthoz
Add-ADGroupMember -Identity "IT_Support" -Members "ujuser"

# Jelszó visszaállítása
Set-ADAccountPassword -Identity "tesztuser" -Reset -NewPassword (ConvertTo-SecureString "UjJelszo123!" -AsPlainText -Force)
```

### DNS ellenőrzés

```powershell
# DNS zónák listázása
Get-DnsServerZone

# DNS rekordok a homelab.local zónában
Get-DnsServerResourceRecord -ZoneName "homelab.local"

# Névfeloldás teszt
Resolve-DnsName dc01.homelab.local
nslookup dc01.homelab.local
```

---

## 🐛 Troubleshooting

| Probléma | Megoldás |
|----------|---------|
| DC promotálás: TCP/IP hiba | Ellenőrizd a statikus IP beállításokat, a subnet-nek egyeznie kell a host hálózattal |
| Bejelentkezés nem sikerül | Magyar Windows = "Adminisztrátor" (nem "Administrator"), ellenőrizd a billentyűzetkiosztást |
| OU nem törölhető | View > Advanced Features > Object fül > "Protect from deletion" kikapcsolása |
| DNS nem működik | Ellenőrizd: `nslookup dc01.homelab.local`, DNS szerver legyen 127.0.0.1 |

---

## 📚 Tanulási célok

Ez a projekt az alábbi IT üzemeltetési készségeket fejleszti:

- **Windows Server adminisztráció**: Telepítés, alapkonfiguráció, szerepkörök kezelése
- **Active Directory**: Domain Controller, OU struktúra, felhasználó- és csoportkezelés
- **DNS**: AD-integrált DNS, névfeloldás, zónakezelés
- **Hálózat**: Statikus IP konfiguráció, subnet tervezés
- **PowerShell**: AD és DNS parancsok, automatizálás alapjai
- **Troubleshooting**: Hibakeresés és megoldás

---

## 🔜 Következő lépések

- [ ] DHCP szerver konfiguráció
- [ ] Group Policy Objects (GPO) létrehozása
- [ ] Második DC hozzáadása (redundancia)
- [ ] Kliens gép csatlakoztatása a domainhez
- [ ] File Server role és megosztások
- [ ] Backup és restore tesztelés

---

## 👤 Szerző

**Magyar Gyula**
- GitHub: [@magyargyula](https://github.com/magyargyula)
- Portfolio: [magyargyula.github.io](https://magyargyula.github.io)

---

## 🤖 AI-asszisztált fejlesztés

Ez a projekt AI-asszisztált fejlesztéssel készült (Claude, Anthropic). A tervezés, döntések és végrehajtás a szerző munkája, az AI kódolási és dokumentációs segédeszközként szolgált.

---

*Ez a projekt tanulási és portfólió célokat szolgál.*
