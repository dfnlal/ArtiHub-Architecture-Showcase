# ArtiHub-Architecture-Showcase

Note: The complete source code for this project is hosted in a private repository. 


## CS 319 Project Proposal - D0



### Project Title: Arti-Hub



### Team Members

- Sudenaz Yılmaz (22103486)

- Defne Lal Oruncak (22201809)

- Mehmet Bars (22001875)

- Kerem Emre Bayrak (22303713)

- Can Akpınar (22103263)



## Project Description and Motivation

In modern software engineering, developers and researchers create many artifacts (source code, UML diagrams, test cases, documentation) manually or via automated tools (including LLMs). It is essential to evaluate and compare these artifacts to determine their quality, readability, and usefulness; however, this process is often error-prone, time-consuming, and difficult to manage manually.



Our motivation is to develop a platform that simplifies and automates conducting human-subject studies on software artifacts. Arti-Hub is a web-based application that supports researchers in performing reliable and consistent comparisons across diverse artifact types by providing a structured environment for artifact management, participant evaluation, and data collection.



## Goals

Build an efficient and user-friendly web platform that lets researchers conduct controlled artifact comparison studies. Researchers can upload various artifacts and assign them to participants by skill level, define evaluation tasks, and collect study data. Participants can compare artifacts using a side-by-side interface that supports ratings, annotations, and blinded assessments. The goal is to improve data accuracy, reduce manual effort, and encourage reproducibility in software engineering experiments.



## Important Problems Solved

- Manual data handling → Automate dataset handling and provide outputs for researchers.

- Lack of structured comparison environment → Side-by-side comparison and annotation-enabled UI.

- Participant management → Monitoring and management with predefined tests/criteria.

- Inconsistent evaluations → Blinded studies and standardized rating mechanisms.



## Fundamental Features

- User roles (Researcher, Participant, Admin) with different access levels.

- Artifact management (uploading, filtering, tagging, organizing artifacts such as code files, diagrams, test cases).

- Study management (create/configure studies, define comparison tasks, monitor progress).

- Participant evaluation (skill assessments, anonymous comparisons, annotations, ratings).

- Blinded evaluation (hide author/origin to reduce bias).

- Dashboards and reports (visual stats, summaries, data export).

- Scalable architecture (future integration with external tools/APIs).



## Extra Features

- Participant recommendation.

- AI-powered search for similar artifacts.

- Highlight similar/different lines for code comparison.

- Overall ranking system for users/artifacts.

- Data visualization and AI summaries.



## Selling Points

- Automation and accuracy.

- Structured comparison tools.

- User-friendly interface.

- Research-oriented design.

- Extensibility.



## What Makes This App Interesting?

Arti-Hub combines human insight with automation to improve software engineering research. It enables objective and reproducible evaluations by combining technical design, data management, and user experience. The platform provides a smarter, faster, and more reliable approach to studying software quality and human-AI interaction.



---



## Repository Structure

- `backend` – Spring Boot (Java, Maven) backend

- `frontend` – React + TypeScript frontend (Webpack)

- `db` – Database-related files (e.g., init scripts)

- `uploads` – File uploads volume (mounted in Docker)



## Nasıl Çalıştırılır (Kısa)



En hızlı yol Docker ile çalıştırmaktır.



Önkoşullar:

- Docker Desktop (Windows/Mac)

- İsteğe bağlı: Git, Node.js 18+, Java 17, Maven (yalnızca lokal geliştirme için)



Docker ile başlatma:

1) Docker Desktop’ı açın.

2) Proje kök klasöründe terminal açın ve çalıştırın:



   PowerShell:

   - Derleyip başlatır (arka planda):

     docker compose up -d --build



3) Servislere erişim:

   - Frontend: http://localhost:3000

   - Backend API: http://localhost:8080

   - pgAdmin: http://localhost:5050 (kullanıcı: admin@example.com, şifre: admin123)



4) İlk kullanıcı kaydı: Frontend arayüzünden Register/Login ile kullanıcı oluşturup giriş yapın (JWT ile korunur).



Kapatma:

- docker compose down



Logları görmek (opsiyonel):

- docker compose logs -f backend



## Lokal Geliştirme (Docker’sız veya kısmi Docker)



Veritabanını Docker ile, servisleri lokal çalıştırabilirsiniz.



1) Sadece veritabanını Docker ile açın:

- docker compose up -d db

- Bu compose dosyasında Postgres host’ta 5433 portuna yayınlanır (konteyner içi 5432).



2) Backend’i lokal çalıştırın:

- Gereksinimler: Java 17, Maven

- Varsayılan `application.properties` 5432 portunu varsayar. DB konteyneri host’ta 5433’te çalıştığı için backend’i şu URL ile başlatın:

  - PowerShell (tek seferlik env):

    $env:SPRING_DATASOURCE_URL = "jdbc:postgresql://localhost:5433/artifactsdb"; mvn -f backend spring-boot:run



3) Frontend’i lokal çalıştırın (hot-reload):

- Gereksinimler: Node.js 18+

- İlk kurulum: cd frontend; npm install

- Geliştirme sunucusu: npm start

- Varsayılan adres: http://localhost:8080 (Webpack dev server proxy ayarlarına göre değişebilir). Docker backend’i 8080’de ise API çağrıları doğrudan oraya gider.



Notlar:

- `uploads/` klasörü Docker ile `backend` konteynerine mount edilir. Lokal geliştirmede backend’in `uploads.dir` ayarı (/app/uploads) konteyner içindir; lokal için dosya yolları farklı olabilir.

- JWT için basit bir geliştirme secret’ı kullanılıyor; prod için değiştirin.

- pgAdmin bağlantı profilleri `db/servers.json` ile sağlanır.



Sorun Giderme:

- Port çakışması olursa (5432/5433/8080/3000/5050), compose dosyasındaki host portlarını değiştirin.

- “Connection refused” için DB’nin hazır olduğundan emin olun (docker compose logs -f db) ve backend bağlantı URL’sini kontrol edin.
