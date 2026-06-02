# 🚀 Python Flask - Jenkins & Docker CI/CD Pipeline

Bu proje, yerel bir geliştirme ortamında (macOS) sıfırdan kurulan, **Git**, **GitHub**, **Jenkins** ve **Docker** teknolojilerini uçtan uca birbirine bağlayan tam otomatik bir **CI/CD (Sürekli Entegrasyon / Sürekli Teslimat)** boru hattı (pipeline) uygulamasıdır.

Projenin temel amacı; geliştiricinin lokalde yaptığı bir kod değişikliğinin, hiçbir manuel müdahale gerektirmeden otomatik olarak test edilip, Docker imajı haline getirilerek canlıya (production) alınması sürecini simüle etmektir.

---

## 🛠️ Kullanılan Teknolojiler Mimarisi

* **Uygulama Katmanı:** Python 3 & Flask Framework
* **Sürüm Kontrolü:** Git & GitHub (SSH Kimlik Doğrulaması ile)
* **Otomasyon (CI/CD):** Jenkins (Pipeline as Code - Jenkinsfile)
* **Konteynerleştirme:** Docker & Dockerfile

---

## 🔄 CI/CD İş Akışı (Git Flow)

1.  **Lokal Geliştirme:** `app.py` üzerinde bir kod değişikliği yapılır.
2.  **Mühürleme & Push:** Değişiklikler yerelde commit'lenerek GitHub üzerindeki `main` dalına (branch) `git push` ile fırlatılır.
3.  **Otomatik Tetiklenme (Polling SCM):** Jenkins, SCM Polling mekanizması sayesinde (`* * * * *` cron yapısıyla) GitHub reposunu her dakika otomatik kontrol eder. Yeni bir commit algıladığında pipeline'ı tetikler.
4.  **Pipeline Aşamaları (Jenkinsfile):**
    * **SCM Checkout:** GitHub'daki güncel kodları Jenkins workspace alanına çeker.
    * **Docker Build:** Projenin içindeki `Dockerfile`'ı okuyarak güncel kodla yeni bir Docker imajı basar.
    * **Docker Run:** Eski çalışan konteyneri güvenli bir şekilde kapatır ve yeni imajı `8082` portundan ayağa kaldırır.

---

## 📁 Proje Yapısı

```text
├── app.py               # Flask web uygulaması ana kodu
├── Dockerfile           # Uygulamanın nasıl paketleneceğini belirten Docker tarifi
├── Jenkinsfile          # Jenkins pipeline aşamalarını (Stage) barındıran script
└── README.md            # Proje dökümantasyonu