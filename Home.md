# **Linnafooride juhtimise süsteem** 🚦

```
████████╗██╗  ██╗ █████╗ ███████╗██╗  ██╗
╚══██╔══╝██║  ██║██╔══██╗██╔════╝██║  ██║
   ██║   ███████║███████║███████╗███████║
   ██║   ██╔══██║██╔══██║╚════██║██╔══██║
   ██║   ██║  ██║██║  ██║███████║██║  ██║
   ╚═╝   ╚═╝  ╚═╝╚═╝  ╚═╝╚══════╝╚═╝  ╚═╝
```

---

## **📂 Wiki Sisu**

1. [📝 Projekti ülevaade](./Projekti_ylevaade)
2. [📐 Arhitektuur](./Arhitektuur)
3. [⚠️ Riskianalüüs](./Riskianalyys)
4. [💾 Andmebaasi struktuur](./Andmebaas)
5. [🔗 API dokumentatsioon](./API)
6. [🛠 Kasutamine ja seadistamine](./Kasutamine)

---

## **📝 [Projekti ülevaade](./Projekti_ylevaade)**
```
██████╗ ██████╗  ██████╗ ██╗  ██╗███████╗██╗   ██╗ █████╗ 
██╔══██╗██╔══██╗██╔═══██╗██║  ██║██╔════╝██║   ██║██╔══██╗
██████╔╝██████╔╝██║   ██║███████║███████╗██║   ██║███████║
██╔═══╝ ██╔═══╝ ██║   ██║██╔══██║╚════██║██║   ██║██╔══██║
██║     ██║     ╚██████╔╝██║  ██║███████║╚██████╔╝██║  ██║
╚═╝     ╚═╝      ╚═════╝ ╚═╝  ╚═╝╚══════╝ ╚═════╝ ╚═╝  ╚═╝
```

### **🎯 Eesmärk**
Selle projekti eesmärk on arendada tarkvara, mis optimeerib linnafooride tööd, kasutades reaalajas andmeid ja AI-põhiseid algoritme.

### **🔍 Probleemi kirjeldus**
Linnaliiklus on keeruline süsteem, kus valed signaalimustrid võivad põhjustada suuri ummikuid. Meie lahendus kohandub dünaamiliselt liiklusvoogudega, parandades sujuvust ja vähendades viivitusi.

➡️ [Tagasi Wiki pealehele](./)

---

## **📐 [Arhitektuur](./Arhitektuur)**

```
 █████╗ ██████╗ ██╗  ██╗██╗  ██╗ █████╗ ████████╗██╗ ██████╗ ██╗   ██╗
██╔══██╗██╔══██╗██║  ██║██║  ██║██╔══██╗╚══██╔══╝██║██╔════╝ ██║   ██║
███████║██████╔╝███████║███████║███████║   ██║   ██║██║  ███╗██║   ██║
██╔══██║██╔═══╝ ██╔══██║██╔══██║██╔══██║   ██║   ██║██║   ██║██║   ██║
██║  ██║██║     ██║  ██║██║  ██║██║  ██║   ██║   ██║╚██████╔╝╚██████╔╝
╚═╝  ╚═╝╚═╝     ╚═╝  ╚═╝╚═╝  ╚═╝╚═╝  ╚═╝   ╚═╝   ╚═╝ ╚═════╝  ╚═════╝ 
```

### **🖥 Frontend:** React / Vue.js + WebSocket
### **🛠 Backend:** Flask (Python) / Node.js + Express
### **💾 Andmebaas:** PostgreSQL + Redis
### **📡 Reaalajas andmed:** MQTT / WebSocket ühendus sensoritega

➡️ [Tagasi Wiki pealehele](./)

---

## **⚠️ [Riskianalüüs](./Riskianalyys)**

| Risk | Tagajärg | Tõenäosus | Mõju | Lahendus |
|------|---------|-----------|------|---------|
| Vale API seadistus | Süsteem ei saa liiklusandmeid | Keskmine | Kõrge | API täiendav testimine |
| Anduri rike | Süsteem ei suuda liiklusele reageerida | Madal | Kõrge | Varuandurite kasutamine |
| Algoritmide vead | Vale signaalide vahetamine | Kõrge | Kõrge | Algoritmide koormustestimine |

➡️ [Tagasi Wiki pealehele](./)

---

## **💾 [Andmebaasi struktuur](./Andmebaas)**

### **📊 Põhitabelid**
- `traffic_lights` – Valgusfooride info
- `sensors` – Liiklusandurite andmed
- `logs` – Süsteemi tegevuste logid

➡️ [Tagasi Wiki pealehele](./)

---

## **🔗 [API dokumentatsioon](./API)**

📡 **Endpointid:**
- `GET /api/lights` – Tagastab kõik valgusfoorid
- `POST /api/lights/:id` – Muudab foori olekut

➡️ [Tagasi Wiki pealehele](./)

---

## **🛠 [Kasutamine ja seadistamine](./Kasutamine)**

### **📦 Paigaldamine**
```
git clone https://github.com/user/repo.git
cd repo
npm install / pip install -r requirements.txt
```

➡️ [Tagasi Wiki pealehele](./)
