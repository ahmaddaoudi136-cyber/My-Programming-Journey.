## 📅 اليوم الثاني (24/12/2026) - الدرس السادس: أجزاء البايت ومصطلحاتها (Byte Parts & Terms)

### 1️⃣ المصطلحات الأساسية (Basic Terms)
* **Bit:** أصغر خانة في الذاكرة، وتُخزّن قيمة واحدة فقط إما `0` أو `1`.
* **Crumb:** مجموعة مكونة من `2 Bits` متجاورة (ربع بايت).
* **Nibble:** مجموعة مكونة من `4 Bits` متجاورة (نصف بايت - Half Byte).
* **Byte:** مجموعة مكونة من `8 Bits` متجاورة.

---

### 2️⃣ التحويلات والأعداد (Conversions)
* **How many bits in a byte?** ➔ `8 Bits`.
* **How many crumbs in a byte?** ➔ `4 Crumbs`.
* **How many nibbles in a byte?** ➔ `2 Nibbles`.
* **How many crumbs in a nibble?** ➔ `2 Crumbs`.

---

### 3️⃣ تقسيمات البايت والبتات المهمة (Nibble & Bit Positions)
* **Lower Nibble:** أول `4 Bits` في البايت (من اليمين، أصحاب القيمة الأقل).
* **Upper Nibble:** ثاني `4 Bits` في البايت (من اليسار، أصحاب القيمة الأعلى).
* **LSB (Least Significant Bit):** أول بت في البايت (على اليمين)، سُمي بذلك لأنه يحمل أقل قيمة وزن في البايت وهي $2^0 = 1$.
* **MSB (Most Significant Bit):** آخر بت في البايت (على اليسار)، سُمي بذلك لأنه يحمل أعلى قيمة وزن في البايت وهي $2^7 = 128$.
