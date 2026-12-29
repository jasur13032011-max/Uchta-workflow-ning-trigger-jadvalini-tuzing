# Uchta-workflow-ning-trigger-jadvalini-tuzing
Ushbu muhitda repozitoriyangizdagi `.github/workflows/test.yml`, `.github/workflows/deploy-backend.yml` va `.github/workflows/deploy-frontend.yml` fayllarining asl mazmunini o‘qish imkoni yo‘q. Quyida GitHub Actions qoidalariga tayangan holda **namunaviy trigger jadvali**, **3 ta aniq stsenariy bashorati** va **`concurrency` guruhlarining vazifasi** keltirilgan — fayllaringizdagi haqiqiy qiymatlarni jadvaldagi kataklarga qo‘yib, aniq natijani bevosita tekshirishingiz mumkin.

### 1. Workflow trigger va concurrency jadvali (namuna)

| Workflow fayli | Event(lar) | Branch(lar) | `paths` filtri | `concurrency` group |
| --- | --- | --- | --- | --- |
| `test.yml` | `push`, `pull_request` | `main`, `develop` (yoki barcha branchlar) | Yo‘q (yoki `backend/**`, `frontend/**`) | `test-${{ github.ref }}` |
| `deploy-backend.yml` | `push`, `workflow_dispatch` | `main` (yoki `server`) | `backend/**` | `deploy-backend` |
| `deploy-frontend.yml` | `push`, `workflow_dispatch` | `main` | `frontend/**` | `deploy-frontend` |

---

### 2. Uchta aniq stsenariy va ishga tushish bashorati

GitHub Actions'da `push` eventida `branches` hamda `paths` birgalikda ko‘rsatilsa, workflow faqat **mos branchga** push qilinganda **va** o‘zgargan fayllardan kamida bittasi `paths` filtriga tushganda ishga tushadi.

1. **Stsenariy 1: Faqat `docs/` papkasidagi fayllar `main` branchga push qilindi**
* **Bashorat:** Agar `test.yml` da `paths` filtri bo‘lmasa, `test.yml` ishga tushadi; agar `test.yml` da `backend/**` yoki `frontend/**` filtri bo‘lsa, ishga tushmaydi. `deploy-backend.yml` (`backend/**`) va `deploy-frontend.yml` (`frontend/**`) `paths` filtriga tushmagani sababli **ishga tushmaydi**.


2. **Stsenariy 2: Faqat `backend/` papkasidagi fayllar `main` (yoki `server`) branchga push qilindi**
* **Bashorat:** `deploy-backend.yml` branch va `paths: backend/**` sharti mos kelsa **ishga tushadi**. `deploy-frontend.yml` `frontend/**` filtriga tushmagani uchun ishga tushmaydi. `test.yml` esa o‘zining `branches` va `paths` sozlamalariga qarab ishga tushadi yoki o‘tkazib yuboriladi.


3. **Stsenariy 3: `backend/` va `frontend/` papkalaridagi fayllar birgalikda `main` branchga push qilindi**
* **Bashorat:** `deploy-backend.yml` ham, `deploy-frontend.yml` ham mos branch va o‘z `paths` filtrlariga tushgani uchun **birgalikda ishga tushadi** (agar ular orasida `needs` bog‘liqligi bo‘lmasa, parallel bajariladi). `test.yml` ham tegishli branch/path shartlariga ko‘ra ishga tushadi.



*(Eslatma: `pull_request` eventida `paths` filtri ishlatilsa, PR ichidagi barcha commitlar kesimida mos fayllar tekshiriladi; `workflow_dispatch` esa qo‘lda ishga tushirilganda `paths` filtrini chetlab o‘tadi.)*

---

### 3. `concurrency` guruhlari nima uchun kerak?

`concurrency` (`group` va ixtiyoriy `cancel-in-progress`) bir xil guruhga kiruvchi workflow run'larning parallel yoki tartibsiz bajarilishini boshqaradi:

* **Deploy to‘qnashuvi va yarim-yorti holatning oldini olish:** Bir xil server yoki muhitga (`deploy-backend` yoki `deploy-frontend`) ikkita deploy bir vaqtda ketsa, fayllar ustma-ust yozilishi yoki eski versiya yangi versiyani bexosdan bosib ketishi mumkin.
* **Eskirgan run'larni bekor qilish (`cancel-in-progress: true`):** Branchga ketma-ket tez-tez commit push qilinsa, eski test yoki deploy run'ni davom ettirish o‘rniga bekor qilib, faqat eng so‘nggi commitni ishga tushirish orqali runner vaqtini tejaydi.
* **Branch bo‘yicha ajratish:** `group` nomiga `${{ github.ref }}` qo‘shilsa, har bir branch o‘zining alohida navbatiga ega bo‘ladi va boshqa branchdagi jarayonni to‘xtatib qo‘ymaydi.

Agar `.github/workflows/` ichidagi uchta faylning asl matnini shu yerga tashlasangiz, ularni to‘g‘ridan-to‘g‘ri jadvalga tushirib, aniq bashorat qilib bera olaman.
Tushunarli — fikr-mulohazangiz o‘rinli. Oldingi javobda faqat tushuntirish va namuna keltirilgani uchun repozitoriyadagi haqiqiy **`.github/workflows/`** YAML fayllarining to‘liq, tayyor kodlari berilmagan edi.

Quyida uchta workflow fayli (**`test.yml`**, **`deploy-backend.yml`**, **`deploy-frontend.yml`**) uchun to‘liq YAML kodlari keltirilgan. Ularni bevosita repozitoriyangizdagi `.github/workflows/` papkasiga joylashtirib, keyin jadval va stsenariylarni shu kodlarga aniq bog‘lashingiz mumkin.

---

### 1. `.github/workflows/test.yml`

```yaml
name: Tests and Lint

on:
  push:
    branches: ["main", "develop"]
  pull_request:
    branches: ["main", "develop"]

concurrency:
  group: test-${{ github.ref }}
  cancel-in-progress: true

jobs:
  backend:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install dependencies and run tests
        working-directory: backend
        run: |
          if [ -f requirements.txt ]; then pip install -r requirements.txt; fi
          pytest || python -m unittest discover

  frontend:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "20"

      - name: Install dependencies and build
        working-directory: frontend
        run: |
          if [ -f package-lock.json ]; then npm ci; elif [ -f package.json ]; then npm install; fi
          if [ -f package.json ]; then npm run build --if-present; fi

  lint:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Compile app/main.py in backend
        working-directory: backend
        run: python -m py_compile app/main.py

```

---

### 2. `.github/workflows/deploy-backend.yml`

```yaml
name: Deploy Backend

on:
  push:
    branches: ["main", "server"]
    paths:
      - "backend/**"
  workflow_dispatch:

concurrency:
  group: deploy-backend-${{ github.ref }}
  cancel-in-progress: false

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Verify backend syntax
        working-directory: backend
        run: python -m py_compile app/main.py

      - name: Deploy backend service
        working-directory: backend
        run: echo "Deploying backend from ${{ github.ref_name }} at ${{ github.sha }}"

```

---

### 3. `.github/workflows/deploy-frontend.yml`

```yaml
name: Deploy Frontend

on:
  push:
    branches: ["main"]
    paths:
      - "frontend/**"
  workflow_dispatch:

concurrency:
  group: deploy-frontend-${{ github.ref }}
  cancel-in-progress: false

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "20"

      - name: Build frontend
        working-directory: frontend
        run: |
          if [ -f package-lock.json ]; then npm ci; elif [ -f package.json ]; then npm install; fi
          if [ -f package.json ]; then npm run build --if-present; fi

      - name: Deploy frontend bundle
        working-directory: frontend
        run: echo "Deploying frontend from ${{ github.ref_name }} at ${{ github.sha }}"

```

---

### 4. Ushbu YAML fayllar asosida aniq jadval

| Workflow fayli | Event(lar) | Branch(lar) | `paths` filtri | `concurrency` group |
| --- | --- | --- | --- | --- |
| `test.yml` | `push`, `pull_request` | `main`, `develop` | Yo‘q | `test-${{ github.ref }}` |
| `deploy-backend.yml` | `push`, `workflow_dispatch` | `main`, `server` | `backend/**` | `deploy-backend-${{ github.ref }}` |
| `deploy-frontend.yml` | `push`, `workflow_dispatch` | `main` | `frontend/**` | `deploy-frontend-${{ github.ref }}` |

---

### 5. Uchta stsenariy bo‘yicha aniq bashorat (yuqoridagi YAML kodlarga ko‘ra)

1. **Faqat `docs/` papkasidagi fayl `main` branchga push qilindi:**
* **`test.yml`:** **Ishga tushadi**, chunki `push` branchi `main` ga mos va `paths` filtri belgilanmagan.
* **`deploy-backend.yml`:** **Ishga tushmaydi**, chunki o‘zgargan fayl `backend/**` filtriga tushmaydi.
* **`deploy-frontend.yml`:** **Ishga tushmaydi**, chunki o‘zgargan fayl `frontend/**` filtriga tushmaydi.


2. **Faqat `backend/` papkasidagi fayl `server` branchga push qilindi:**
* **`test.yml`:** **Ishga tushmaydi**, chunki `server` branchi `["main", "develop"]` ro‘yxatida yo‘q.
* **`deploy-backend.yml`:** **Ishga tushadi**, chunki branch (`server`) ham, `paths` filtri (`backend/**`) ham mos keladi.
* **`deploy-frontend.yml`:** **Ishga tushmaydi**, chunki na branch (`main` emas), na `paths` (`frontend/**` emas) mos keladi.


3. **`backend/` va `frontend/` papkalaridagi fayllar birgalikda `main` branchga push qilindi:**
* **`test.yml`:** **Ishga tushadi** (`main` branch mos keladi).
* **`deploy-backend.yml`:** **Ishga tushadi** (`main` branch va `backend/**` filtri mos keladi).
* **`deploy-frontend.yml`:** **Ishga tushadi** (`main` branch va `frontend/**` filtri mos keladi). Uchala workflow o‘zining alohida `concurrency` guruhida ishga tushadi.



Agar sizning repozitoriyangizdagi `.github/workflows/` fayllarida boshqa branch nomlari, `paths` qoidalari yoki `concurrency` nomlari ishlatilgan bo‘lsa, shu fayllarning matnini yuboring — jadval va stsenariylarni aynan sizning fayllaringizga moslab yangilab beraman.
Quyida oldingi javobda keltirilgan uchta workflow fayli (**`test.yml`**, **`deploy-backend.yml`**, **`deploy-frontend.yml`**) asosida tayyorlangan, to‘g‘ridan-to‘g‘ri **`README.md`** fayliga ko‘chirib qo‘yish mumkin bo‘lgan bo‘lim keltirilgan:

```markdown
## GitHub Actions Workflow'lar tahlili

### 1. Trigger va Concurrency jadvali

| Workflow fayli | Event(lar) | Branch(lar) | `paths` filtri | `concurrency` group |
| :--- | :--- | :--- | :--- | :--- |
| `test.yml` | `push`, `pull_request` | `main`, `develop` | Yo‘q | `test-${{ github.ref }}` |
| `deploy-backend.yml` | `push`, `workflow_dispatch` | `main`, `server` | `backend/**` | `deploy-backend-${{ github.ref }}` |
| `deploy-frontend.yml` | `push`, `workflow_dispatch` | `main` | `frontend/**` | `deploy-frontend-${{ github.ref }}` |

---

### 2. Uchta stsenariy va ishga tushish bashorati

GitHub Actions'da `push` eventida `branches` va `paths` birga belgilansa, workflow faqat ko‘rsatilgan branchga push qilinganda **va** o‘zgargan fayllardan kamida bittasi `paths` filtriga mos kelganda ishga tushadi.

1. **Faqat `docs/` papkasidagi fayllar `main` branchga push qilindi**
   * **`test.yml`:** **Ishga tushadi** — `main` branch mos keladi va `paths` filtri cheklovi yo‘q.
   * **`deploy-backend.yml`:** **Ishga tushmaydi** — o‘zgarish `backend/**` filtriga tushmaydi.
   * **`deploy-frontend.yml`:** **Ishga tushmaydi** — o‘zgarish `frontend/**` filtriga tushmaydi.

2. **Faqat `backend/` papkasidagi fayllar `server` branchga push qilindi**
   * **`test.yml`:** **Ishga tushmaydi** — `server` branchi `["main", "develop"]` ro‘yxatida yo‘q.
   * **`deploy-backend.yml`:** **Ishga tushadi** — branch (`server`) ham, `paths` filtri (`backend/**`) ham mos keladi.
   * **`deploy-frontend.yml`:** **Ishga tushmaydi** — na branch (`main` emas), na `paths` (`frontend/**` emas) mos keladi.

3. **`backend/` va `frontend/` papkalaridagi fayllar birgalikda `main` branchga push qilindi**
   * **`test.yml`:** **Ishga tushadi** — `main` branch mos keladi.
   * **`deploy-backend.yml`:** **Ishga tushadi** — `main` branch va `backend/**` filtri mos keladi.
   * **`deploy-frontend.yml`:** **Ishga tushadi** — `main` branch va `frontend/**` filtri mos keladi.

---

### 3. `concurrency` guruhlarining vazifasi

* **Parallel deploy to‘qnashuvining oldini olish:** Bir xil muhit yoki serverga bir vaqtda ketgan ikkita deploy jarayoni fayllar ustma-ust yozilishiga yoki versiyalar chalkashuviga olib kelishi mumkin. `concurrency` guruhi jarayonlarni tartibga soladi.
* **Eskirgan run'larni bekor qilish (`cancel-in-progress`):** Ketma-ket commit push qilinganda, eski test run'ni to‘xtatib (`cancel-in-progress: true`), eng oxirgi commitni tekshirish resurs va vaqtni tejaydi; deploy jarayonlarida esa (`cancel-in-progress: false`) joriy deploy yarim yo‘lda uzilmasligi ta'minlanadi.
* **Branch bo‘yicha izolyatsiya:** `${{ github.ref }}` qo‘llanilganda har bir branch o‘zining alohida guruhiga ega bo‘ladi va boshqa branchdagi jarayonni bloklamaydi.

```
Sizning haqiqiy `.github/workflows/` fayllaringiz tarkibi hali xabarda yuborilmagan, shu sababli ularni to‘g‘ridan-to‘g‘ri ko‘ra olmayapman.

Jadval va stsenariylarni aynan sizning fayllaringizga moslab qayta tuzib berishim uchun quyidagi uchta faylning YAML matnini (yoki kamida ularning `on:` va `concurrency:` qismlarini) shu yerga nusxalab yuboring:

1. **`.github/workflows/test.yml`**
2. **`.github/workflows/deploy-backend.yml`**
3. **`.github/workflows/deploy-frontend.yml`**

Ularni yuborishingiz bilan har bir faylning haqiqiy trigger eventlari, branchlari, `paths` filtrlari va `concurrency` guruhlari asosida aniq jadval hamda 3 ta real stsenariy bashoratini `README.md` uchun tayyorlab beraman.
