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
