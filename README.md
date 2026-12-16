# Còpies de seguretat amb Duplicati

- **Autor:** Pau Lopez · 2n SMX B
- **Data:** 16/12/2026

## 1. Introducció

En aquesta pràctica configurem un sistema de còpies de seguretat a Windows 11 amb **Duplicati**. Farem dues còpies dels perfils d'usuari (`C:\Users`): una al segon disc de la màquina i una altra a Google Drive.

Així seguim la regla **3-2-1**:
- **3 còpies de les dades:** l'original a `C:\Users`, la còpia local i la còpia al núvol.
- **2 suports diferents:** el segon disc de la màquina i Google Drive.
- **1 còpia fora de l'equip:** la de Google Drive, que es manté encara que l'ordinador s'espatlli.

Les dues còpies són **incrementals**: la primera vegada es copia tot, i a partir d'aquí només es copien els canvis.

---

## 2. Preparació de l'entorn

### 2.1 Afegir un segon disc

Amb la màquina virtual apagada, anem a **Configuració → Emmagatzematge** i creem un disc dur nou de **10 GB** en format **VDI**.

![img](./img/1.png)

El connectem al controlador **SATA**, al costat del disc del sistema.

![img](./img/2.png)

### 2.2 Inicialitzar i formatar el disc

Engeguem la màquina i obrim l'administrador de discos amb **Win + R** → `diskmgmt.msc`. Windows detecta el disc nou i ens demana inicialitzar-lo (GPT).

Després, fem clic dret a l'espai **No assignat** → **Nou volum simple**, li posem el nom **DiscDuplicati**, li assignem la lletra **F:** i el formatem en **NTFS** amb format ràpid.

![img](./img/3.png)

Finalment, creem la carpeta on es guardaran les còpies: `F:\BackupsDuplicati\Local`.

![img](./img/4.png)

---

## 3. Instal·lació de Duplicati

Des de la web oficial ([duplicati.com/download](https://duplicati.com/download)) baixem l'instal·lador per a Windows (**.msi**), l'executem i acceptem la llicència.

![img](./img/5.png)

Durant la instal·lació, marquem l'opció **Launch Duplicati at startup**, perquè Duplicati s'iniciï sol cada vegada que s'engega Windows. Si no s'executa, les còpies programades no es farien.

![img](./img/6.png)

Un cop instal·lat, Duplicati s'obre al navegador a l'adreça `http://localhost:8200`.

![img](./img/7.png)

---

## 4. Còpia local (segon disc)

**Objectiu:** fer còpies incrementals dels perfils d'usuari cada hora.

Fem clic a **Afegir còpia de seguretat** → **Configurar una nova còpia de seguretat**.

### Pas 1: General
- **Nom:** Còpia Local - C Users
- **Xifratge:** AES-256
- **Contrasenya:** generem una contrasenya forta amb el botó **Generate password**.

![img](./img/8.png)

### Pas 2: Destí
- **Tipus d'emmagatzematge:** unitat o carpeta local.
- **Ruta:** `F:\BackupsDuplicati\Local`

Amb **Test destination** comprovem que Duplicati pot escriure a la carpeta.

![img](./img/9.png)

### Pas 3: Dades d'origen
Marquem la carpeta `C:\Users`, que inclou el perfil del nostre usuari (`C:\Users\cfgm2smxb18`) i el de la resta d'usuaris de l'equip.

A **Filtres**, afegim regles per excloure els fitxers temporals i la memòria cau dels navegadors, perquè ocupen molt espai i canvien constantment:
- `C:\Users\*\AppData\Local\Temp\`
- `C:\Users\*\AppData\Local\Microsoft\Edge\User Data\Default\Cache\`

![img](./img/10.png)

### Pas 4: Horari
- Marquem **Executar còpies de seguretat automàtiques**.
- **Pròxima vegada:** l'hora actual arrodonida (per exemple, 18:00).
- **Repetir cada:** 1 hora.
- **Dies permesos:** tots els dies.

![img](./img/11.png)

### Pas 5: Opcions
- **Mida del volum:** 50 MB (valor per defecte).
- **Retenció de còpies:** **Retenció intel·ligent de còpies de seguretat**. Guarda una còpia per hora de les últimes 24 hores, una per dia de l'última setmana, una per setmana de l'últim mes, etc. Així podem tornar enrere i no s'omple el disc.

Desem la configuració.

![img](./img/12.png)

---

## 5. Còpia al núvol (Google Drive)

Primer, a Google Drive creem una carpeta per a les còpies: `Backups_duplicati`.

![img](./img/13.png)

A Duplicati, tornem a fer clic a **Afegir còpia de seguretat** → **Configurar una nova còpia de seguretat**.

### Pas 1: General
- **Nom:** Còpia Google Drive - C Users
- **Xifratge:** AES-256
- **Contrasenya:** fem servir la mateixa que a la còpia local.

![img](./img/14.png)

### Pas 2: Destí
- **Tipus d'emmagatzematge:** Google Drive.
- **Ruta de la carpeta:** `Backups_duplicati`
- **AuthID:** fem clic a l'enllaç **AuthID**, iniciem sessió amb el compte de Google i donem permís a Duplicati. El codi s'omple automàticament.

Amb **Test destination** comprovem la connexió.

![img](./img/15.png)

### Pas 3: Dades d'origen
Marquem `C:\Users` i afegim els mateixos filtres d'exclusió que a la còpia local.

![img](./img/16.png)

### Pas 4: Horari
- Marquem **Executar còpies de seguretat automàtiques**.
- **Repetir cada:** 1 dia, a les 20:00.
- **Dies permesos:** tots els dies.

Fem la còpia al núvol cada dia i no cada hora perquè pujar dades a Internet és més lent i gasta més ample de banda. La còpia local ja cobreix els canvis de cada hora.

![img](./img/17.png)

### Pas 5: Opcions
- **Mida del volum:** 50 MB.
- **Retenció de còpies:** **Retenció intel·ligent de còpies de seguretat**.

Desem la configuració. A la pantalla inicial ja apareixen les dues còpies.

![img](./img/18.png)

---

## 6. Prova de funcionament

### 6.1 Executar les còpies
Creem un fitxer de prova a `C:\Users\cfgm2smxb18\Documents\prova_duplicati.txt` i executem les dues còpies manualment amb **Run now** (o **Start**).

![img](./img/19.png)

### 6.2 Comprovar els fitxers
A `F:\BackupsDuplicati\Local` i a la carpeta `Backups_duplicati` de Google Drive apareixen els fitxers `duplicati-*.zip.aes`. Estan xifrats, i només es poden llegir des de Duplicati amb la contrasenya.

![img](./img/20.png)

![img](./img/21.png)

### 6.3 Restaurar un fitxer
Esborrem `prova_duplicati.txt` i el recuperem des de Duplicati: **Restaurar** → triem la còpia → marquem el fitxer → **Restaurar a la ubicació original**.

![img](./img/22.png)

El fitxer torna a aparèixer a `C:\Users\cfgm2smxb18\Documents`.

![img](./img/23.png)

---

## 7. Important: la contrasenya

Hem desat la contrasenya de les còpies en un gestor de contrasenyes. Com que les còpies estan xifrades amb AES-256, **sense la contrasenya no es poden recuperar les dades**, ni tan sols des de Duplicati.

---

## 8. Conclusió

Amb Duplicati he configurat un sistema de còpies que segueix la regla 3-2-1: una còpia local cada hora per recuperar fitxers ràpidament i una còpia diària a Google Drive per si l'equip es perd o s'espatlla. Les còpies són incrementals, estan xifrades i fan servir la retenció intel·ligent, així que no ocupen massa espai. A la prova he pogut esborrar un fitxer i recuperar-lo sense problemes.
