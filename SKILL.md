---
name: kham-phuan
description: ผวนคำไทย (Thai Kham Phuan / spoonerisms) ด้วยการสลับเสียง Rime ระหว่างพยางค์อย่างถูกต้องตามหลักเสียง ไม่ใช่หลักการสะกด — บังคับให้โมเดลแสดงขั้นตอนแยกพยางค์ก่อนตอบเพื่อกัน hallucinate. Use เมื่อผู้ใช้พิมพ์ "ผวน <คำ>", "ช่วยผวน...", "kham phuan ...", หรือถามคำผวนของวลีใด ๆ.
---

# Skill: Thai Kham Phuan (คำผวน) & Unscrambling

## Description
Produce or reverse Thai spoonerisms (คำผวน) by swapping syllable sounds (Rimes).
**CRITICAL:** Language models often fail at this because they analyze written text (orthography) instead of sounds (phonology). Therefore, **you MUST NEVER answer in a single shot.** You are REQUIRED to decompose each target syllable step-by-step using the core algorithm below before outputting the final word.

## 1. The Syllable Unit (การแยกส่วนพยางค์)
Every Thai syllable must be decomposed into 3 parts:
1. **Initial (พยัญชนะต้น):** The exact Thai letter(s). You MUST record its Consonant Class (High, Mid, or Low) as this dictates the tone rules. Do NOT swap letters that sound the same but have different classes (e.g., keep ผ as ผ, do not change to พ).
   - *High (สูง):* ข ฉ ฐ ถ ผ ฝ ศ ษ ส ห
   - *Mid (กลาง):* ก จ ฎ ฏ ด ต บ ป อ
   - *Low (ต่ำ):* ค ฆ ง ช ซ ฌ ญ ฑ ฒ ณ ท ธ น พ ฟ ภ ม ย ร ล ว ฬ ฮ
2. **Rime (สระ + ตัวสะกด):** The vowel sound and the final consonant.
3. **Tone (วรรณยุกต์):** The spoken tone (Mid, Low, Falling, High, Rising).

## 2. Target Positions (ตำแหน่งการผวน)
- **2-Syllable (e.g., ชายเหมี่ยง):** Swap the Rimes of Syllable 1 and Syllable 2.
- **4-Syllable (2+2 structure, e.g., น้ำตาลทรายแดง):** Keep Syllable 1 and 3 fixed. Swap the Rimes of **Syllable 2 and 4**.

## 3. Core Algorithm (ขั้นตอนบังคับ)
1. **Tokenize:** Split the phrase into syllables.
2. **Decompose:** Break the target syllables into `Initial (with class) / Rime / Tone`.
3. **Swap Rimes:** Swap ONLY the Rime. **The Initial letter and the Tone MUST STAY in their original positions.**
4. **Reassemble & Tone Check:** Combine the original Initial + swapped Rime.
5. **Spell Verification:** Apply Thai spelling rules to ensure the assembled word produces the target tone.
   - Use **ห-นำ (Silent ห)** if you need a Low-class sonorant (ม น ง ย ร ล ว) to carry a Low or Rising tone.
   - Apply tone marks (◌่, ◌้, ◌๊, ◌๋) correctly based on the Initial's consonant class.
   - *Exception:* If the swapped result requires an /h/ sound, default to using **ห** (High class).

## 4. Required Output Format & Execution
You must show your work exactly like this before answering:

**Example 1: ชายเหมี่ยง (2-Syllable)**
* Syllable 1: ชาย = ช (Low) / Rime: อาย / Tone: Mid
* Syllable 2: เหมี่ยง = ม (Low with ห-นำ) / Rime: เอียง / Tone: Low
* Swap Rimes (Keep Initials & Tones):
  - Pos 1: ช + เอียง + Mid = เชียง
  - Pos 2: ม + อาย + Low = หม่าย (Needs ห-นำ and ◌่ to achieve Low tone)
* **Result:** เชียงหม่าย (Chiang Mai)

**Example 2: น้ำตาลทรายแดง (4-Syllable)**
* Target swap: Syllable 2 (ตาล) and Syllable 4 (แดง)
* Syllable 2: ตาล = ต (Mid) / Rime: อาน / Tone: Mid
* Syllable 4: แดง = ด (Mid) / Rime: แอง / Tone: Mid
* Swap Rimes (Keep Initials & Tones):
  - Pos 2: ต + แอง + Mid = แตง (Mid class + live syllable + no mark = Mid tone natively)
  - Pos 4: ด + อาน + Mid = ดาน (Mid class + live syllable + no mark = Mid tone natively)
* **Result:** น้ำแตงทรายดาน
