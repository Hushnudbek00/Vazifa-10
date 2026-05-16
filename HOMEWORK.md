# 📚 Uy vazifasi: React Router DOM bilan ishlash

## 🎯 Vazifa maqsadi

Ushbu uy vazifasini bajarish orqali siz **React Router DOM** kutubxonasi yordamida bir nechta sahifali (multi-page) React ilovasi yaratishni o'rganasiz. Vazifa yakunida quyidagi tushunchalarni mukammal o'zlashtirgan bo'lasiz:

- `BrowserRouter`, `Routes`, `Route` komponentlari
- `Link` va `NavLink` orqali navigatsiya
- `useNavigate` va `useParams` huklari
- Dinamik route'lar (`/products/:id`)
- Nested (ichma-ich) route'lar
- 404 (Not Found) sahifani sozlash
- Active link styling

---

## 📦 Vazifa shartlari

### 1-bosqich: Quyidagi 5 ta sahifani yarating

Loyihada **kamida 5 ta sahifa** bo'lishi shart. Har bir sahifa alohida komponent bo'lib, `src/pages/` papkasida saqlanishi kerak.

---

## 🗂 Sahifalar ro'yxati

### 1️⃣ Home (Bosh sahifa) — `/`

- Sayt nomi va qisqacha tanishtiruv (welcome banner)
- Boshqa sahifalarga olib boruvchi 3-4 ta kartochka (card)
- Har bir kartochka bosilganda tegishli sahifaga o'tish

### 2️⃣ About (Biz haqimizda) — `/about`

- Kompaniya yoki loyiha haqida ma'lumot
- Jamoa a'zolari ro'yxati (kamida 3 kishi, rasm + ism + lavozim)
- Aloqa uchun havola (`Contact` sahifasiga o'tuvchi tugma)

### 3️⃣ Products (Mahsulotlar) — `/products`

- **Kamida 6 ta mahsulot** kartochkalar ko'rinishida ko'rsatilsin
- Har bir mahsulotda: rasm, nomi, narxi va **"Batafsil"** tugmasi
- "Batafsil" tugmasi bosilganda `/products/:id` sahifasiga o'tsin

### 4️⃣ Product Detail (Mahsulot tafsiloti) — `/products/:id`

- **Dinamik route** orqali ishlashi shart
- `useParams` hukidan foydalanib URL'dan `id` ni olish
- O'sha `id` ga mos mahsulot ma'lumotlarini ko'rsatish
- "Orqaga qaytish" tugmasi (`useNavigate` orqali ishlashi kerak)

### 5️⃣ Contact (Aloqa) — `/contact`

- Forma: Ism, Email, Xabar maydonlari
- "Yuborish" tugmasi bosilganda ma'lumot konsolga chiqsin
- Yuborilgandan keyin avtomatik `Home` sahifasiga qaytish (`useNavigate`)

### ➕ Qo'shimcha: 404 Sahifa — `*`

- Foydalanuvchi mavjud bo'lmagan URL'ga kirsa, "404 — Sahifa topilmadi" sahifasi ko'rsatilsin
- Bosh sahifaga qaytish uchun tugma bo'lsin

---

## 🧭 Navigatsiya (Navbar) talablari

Barcha sahifalarda umumiy **Navbar** komponenti bo'lishi kerak:

- Logo (bosilganda `/` ga o'tadi)
- 4 ta `NavLink`: **Home**, **About**, **Products**, **Contact**
- Joriy (active) sahifa havolasi boshqa rangda ko'rinsin (`activeStyle` yoki `className` orqali)

Navbar `App.jsx` ichida `Routes`dan **tashqarida** joylashtirilishi kerak (har sahifada qayta ko'rsatilishi uchun).

---

## 📁 Tavsiya etilgan papka tuzilishi

```
src/
├── components/
│   ├── Navbar.jsx
│   └── ProductCard.jsx
├── pages/
│   ├── Home.jsx
│   ├── About.jsx
│   ├── Products.jsx
│   ├── ProductDetail.jsx
│   ├── Contact.jsx
│   └── NotFound.jsx
├── data/
│   └── products.js        // mahsulotlar massivi (id, name, price, image, description)
├── App.jsx
└── main.jsx
```
