# ◈ TASKFLOW
### Storage Architecture Blueprint
**Chapter 07 — Class Activity**

> طراحی معماری ذخیره‌سازی برای یک سیستم مدیریت وظایف با تمرکز بر پایداری داده‌ها، سرعت دسترسی و توسعه‌پذیری.

---

## 01 / SYSTEM OVERVIEW

**TaskFlow** یک سیستم مدیریت وظایف است که کاربران از طریق آن می‌توانند پروژه ایجاد کنند، اعضا را به پروژه اضافه کنند، وظایف را مدیریت کنند و فایل‌های مرتبط را نگهداری کنند.

### Core Requirements

| نیازمندی | توضیحات |
|---|---|
| Data Persistence | نگهداری دائمی اطلاعات |
| Fast Read Access | دسترسی سریع به اطلاعات پرتکرار |
| Data Consistency | حفظ صحت اطلاعات |
| File Management | مدیریت فایل‌های پیوست |
| Scalability | امکان توسعه در آینده |

---

## 02 / STORAGE STRATEGY

معماری ذخیره‌سازی بر اساس سه بخش اصلی طراحی می‌شود.

<details>
<summary>Database Layer – PostgreSQL</summary>

پایگاه داده اصلی سیستم است.

موارد ذخیره‌شده:
- Users
- Projects
- Tasks
- Project Members
- Task History

</details>

<details>
<summary>Cache Layer – Redis</summary>

برای افزایش سرعت دسترسی به اطلاعات موقت استفاده می‌شود.

موارد ذخیره‌شده:
- User Sessions
- Frequently Accessed Tasks
- Temporary Query Results

</details>

<details>
<summary>File Layer – Object Storage</summary>

برای ذخیره فایل‌های مربوط به پروژه‌ها استفاده می‌شود.

موارد ذخیره‌شده:
- تصاویر
- اسناد
- فایل‌های پیوست

</details>

---

## 03 / SYSTEM ARCHITECTURE

```mermaid
flowchart TB
    U[Users] --> APP[TaskFlow Application]

    APP --> API[Storage Access Layer]

    API --> DB[(PostgreSQL)]
    API --> CACHE[(Redis)]
    API --> OBJ[Object Storage]

    DB --> USERS[User Data]
    DB --> TASKS[Task Data]
    DB --> PROJECTS[Project Data]

    CACHE --> SESSION[Sessions]
    CACHE --> READ[Cached Queries]

    OBJ --> FILES[Project Attachments]
```

---

## 04 / DATA MODEL

ساختار پیشنهادی جداول پایگاه داده:

| Table | Fields |
|---|---|
| Users | id, name, email |
| Projects | id, title, owner_id |
| Tasks | id, project_id, title, status |
| Project_Members | project_id, user_id |
| Task_History | id, task_id, changed_at |

**ارتباط جداول:**

- هر کاربر می‌تواند چند پروژه داشته باشد.
- هر پروژه می‌تواند چند وظیفه داشته باشد.
- هر پروژه می‌تواند چند عضو داشته باشد.
- هر وظیفه می‌تواند چند سابقه تغییر داشته باشد.

---

## 05 / READ & WRITE POLICY

### Write Operations

هنگام ایجاد یا تغییر اطلاعات اصلی:

1. درخواست به برنامه ارسال می‌شود.
2. اطلاعات اعتبارسنجی می‌شوند.
3. تغییرات در PostgreSQL ذخیره می‌شوند.
4. Cache مربوط به اطلاعات تغییرکرده حذف یا به‌روزرسانی می‌شود.

### Read Operations

هنگام دریافت اطلاعات:

1. ابتدا Redis بررسی می‌شود.
2. در صورت وجود اطلاعات، نتیجه از Cache بازگردانده می‌شود.
3. در صورت نبود اطلاعات، PostgreSQL خوانده می‌شود.
4. نتیجه برای درخواست‌های بعدی در Redis Cache می‌شود.

---

## 06 / CACHE POLICY

| مورد | سیاست پیشنهادی |
|---|---|
| Session Data | دارای زمان انقضا |
| Frequently Read Tasks | Cache کوتاه‌مدت |
| Updated Task | حذف Cache قدیمی |
| Permanent Data | نگهداری در PostgreSQL |

اطلاعات Cache جایگزین پایگاه داده اصلی نیستند و در صورت حذف آن‌ها، داده‌های اصلی باید همچنان در PostgreSQL موجود باشند.

---

## 07 / ARCHITECTURE DECISIONS

| فناوری | دلیل انتخاب |
|---|---|
| PostgreSQL | روابط مشخص، تراکنش و یکپارچگی داده |
| Redis | سرعت بالا و پشتیبانی از داده‌های موقت |
| Object Storage | مدیریت مستقل فایل‌ها |

### Why Not Use Only One Database?

استفاده از یک سیستم برای تمام نیازها همیشه بهترین انتخاب نیست. داده‌های رابطه‌ای، اطلاعات موقت و فایل‌های حجیم نیازهای متفاوتی دارند.

جداسازی این بخش‌ها باعث مدیریت بهتر هر نوع داده می‌شود.

---

## 08 / FINAL ARCHITECTURE REVIEW

- [x] انتخاب پایگاه داده اصلی
- [x] تعریف لایه Cache
- [x] مشخص کردن محل ذخیره فایل‌ها
- [x] طراحی ارتباط اجزای معماری
- [x] تعریف سیاست خواندن و نوشتن
- [x] تعیین ساختار اولیه داده‌ها

**FINAL DECISION**

برای نسخه پیشنهادی TaskFlow از PostgreSQL به عنوان پایگاه داده اصلی، Redis برای Cache و Object Storage برای فایل‌ها استفاده می‌شود.

این معماری تعادل مناسبی میان نظم داده‌ها، سرعت دسترسی و قابلیت توسعه ایجاد می‌کند.

---

<sub>TaskFlow Architecture Blueprint · Chapter 07</sub>
