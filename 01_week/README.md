# Java Spring Boot képzés – 1. alkalom előkészítő anyag

## Cél
Az első alkalomra legyen mindenkinél telepítve: 
- **JDK 21**
- **Maven** 
- **Git**
- **IntelliJ IDEA**  

Valamint szükség lesz ezen felül **GitHub regisztrációra**    
Áttekintjük a nyelv alap szintaxisát (változók, elágazások, ciklusok, metódusok, osztályok, OOP alapok).  

---

## 1. Telepítések és környezet előkészítése

### OpenJDK 21
- Töltsd le és telepítsd az **OpenJDK 21** verziót:  
   [Download OpenJDK 21](https://jdk.java.net/21/)

### Maven
- Maven általában az IntelliJ-ben be van építve, de telepítsd külön is:  
  👉 [Apache Maven Download](https://maven.apache.org/download.cgi)   
  👉 [How to install maven 3.8.6 in windows 10 / 11 | Maven Environment Variable Path Setup with Java](https://www.youtube.com/watch?v=3EfvEZ_wThc)

### Git
- Git telepítése:  
  👉 [Git Download](https://git-scm.com/downloads)
- Alap Git parancsok áttekintés:  
  👉 [Git Tutorial for Beginners](https://www.youtube.com/watch?v=USjZcfj8yxE)

### GitHub regisztráció
- Készíts fiókot:   
 👉 [GitHub Sign Up](https://github.com/)   
 👉 [How To Generate A Personal Access Token In GitHub And Use It To Push Using Git](https://www.youtube.com/watch?v=iLrywUfs7yU)
- Git config beállítása:   
```bash
  git config --global user.name "Your Name"
  git config --global user.email "your_email@example.com"
  git config --global core.sshCommand "ssh -i ~/.ssh/ssh_key_name -F /dev/null"
```

- Hozz létre egy új **public repository-t** `java-console-app` néven.
- Clone-ozd le a gépedre
```bash
  git clone git@github.com:YOUR_USER/java-console-app.git
```

### IntelliJ IDEA
- Ha van egyetemi licenszed: **Ultimate Edition** ajánlott
- Ha nincs: **Community Edition** is tökéletes  
  👉 [IntelliJ letöltés](https://www.jetbrains.com/idea/download/)
- PRO tip: mentsd le, nyomtasd ki [IntelliJ hotkeys / keymaps](https://resources.jetbrains.com/storage/products/intellij-idea/docs/IntelliJIDEA_ReferenceCard.pdf?_gl=1*hi5wqh*_gcl_au*ODg3ODMwMDU4LjE3NTg4OTgzNDg.*FPAU*ODg3ODMwMDU4LjE3NTg4OTgzNDg.*_ga*MTU3ODAyNjYxNi4xNzI1MTgyNTE3*_ga_9J976DJZ68*czE3NTkzMDg2ODMkbzIwJGcxJHQxNzU5MzA4NzAwJGo0MyRsMCRoMA..&_cl=MTsxOzE7SndnbHVZNmxRWk5oUEhXVW1kSVJkM2E3dXNob3V0eWx2VlhQVFRDaGlVSmtZU2NhYlVua0dKc3BvVHd2R1JlMzs=)

---

## 2. Telepítések ellenőrzése

Ha mindent helyesen telepítettél akkor az alábbi parancsok terminálban hasonló output-okat kell látnod
```bash
  $ java --version
java 21.0.7 2025-04-15 LTS
Java(TM) SE Runtime Environment (build 21.0.7+8-LTS-245)
Java HotSpot(TM) 64-Bit Server VM (build 21.0.7+8-LTS-245, mixed mode, sharing)
```
```bash
  $ mvn --version
Apache Maven 3.8.4 (9b656c72d54e5bacbed989b64718c159fe39b537)
Maven home: /PATH_TO/apache-maven-3.8.4
Java version: 21.0.7, vendor: Oracle Corporation, runtime: /PATH_TO/jdk-21.0.7.jdk/Contents/Home
Default locale: en_HU, platform encoding: UTF-8
OS name: "mac os x", version: "15.3.2", arch: "aarch64", family: "mac"
```
```bash
  $ git --version
git version 2.39.5 (Apple Git-154)
```
```bash
  $ ssh -T git@github.com
Hi <your-username>! You've successfully authenticated, but GitHub does not provide shell access.
```

---

## 3. Java szintaxis alapok

### Bevezető videók
- **IMPORTANT! [Learn Java in 15 Minutes (seriously)](https://www.youtube.com/watch?v=b5l5UodFzMo)**
- **IMPORTANT! [Learn Java Object-Oriented Programming (with actual code)](https://www.youtube.com/watch?v=TiccevwEVe8)**  

----------------
## Ha valamiről több infó kéne ajánlott mankó elérhető itt  🚑
[W3Schools Java Tutorial](https://www.w3schools.com/java/)  
[Java Programming for Beginners ](https://www.youtube.com/watch?v=eIrMbAQSU34)  
