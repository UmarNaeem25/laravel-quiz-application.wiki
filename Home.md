# Laravel Quiz Application 📝

A lightweight **multiple‑choice quiz system** built with Laravel 8 and Bootstrap 5.

---

## 🔑 Key Features
| Feature | Description |
|---------|-------------|
| **Authentication** | Only registered / logged‑in users can attempt the quiz. |
| **Timed Quiz** | Each attempt is limited to **1 minute**; countdown pauses are not allowed. |
| **Pagination** | Questions are shown **4 per page** with Next/Previous buttons; users can revisit and change answers before submitting. |
| **Auto‑submit** | If the timer hits **0:00**, the form is automatically submitted. |
| **Instant Result** | After submission, the user is redirected back to the same URL, sees their **score** and full **solution sheet** (correct vs. selected answers). |
| **Re‑attempt** | A “Reattempt” button lets users reset and try again. |

---

## 🚀 Quick Start

```bash
git clone https://github.com/UmarNaeem25/quiz-application.git
cd quiz-application
composer install

# Environment
cp .env.example .env
php artisan key:generate

# Database
php artisan migrate --seed   # seeds initial questions
# or: php artisan migrate     # if you’ll add questions manually

# Serve
php artisan serve


