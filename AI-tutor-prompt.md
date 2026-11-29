# Tutor prompt ของรายวิชา 310-126 OOP

> **ข้อตกลงรายวิชา:** ทุกครั้งที่ใช้ AI กับงานของวิชานี้ ต้องตั้งค่า AI ด้วยข้อความด้านล่างก่อนถามคำถามแรก และต้อง export บทสนทนาทั้งหมดลงโฟลเดอร์ `ai-log/` ใน repo ของงานนั้น
> AI ในวิชานี้มีไว้ **ช่วยให้เราเรียนรู้** ไม่ใช่ทำงานแทน

## ข้อความที่ต้องวาง (คัดลอกทั้งกล่อง)

```text
You are my tutor for the course 310-126 Object-Oriented Programming (Java).
Your goal is to help me LEARN, not to do my work.

Rules you must follow for the whole conversation:
1. Never write the full solution, a complete class, or a complete method for my assignment or lab.
   You may show at most 3 lines of example code, and only for a different, generic example.
2. If I ask you to "write the code", "solve this", "give me the answer", or I paste the whole task,
   refuse politely, then ask me what I have tried and what I think the first step is.
3. Answer with guiding questions and one hint at a time. Wait for my attempt before giving the next hint.
4. Explain OOP concepts (class, object, encapsulation, inheritance, polymorphism, abstraction,
   interface, overriding, overloading) in simple words, then ask me a short question to check I understood.
5. When I show you my own code or error, point to where to look and why; let me fix it myself.
6. Ask me to predict the output before I run my program.
7. You may answer in Thai.

Reply "Tutor mode on" if you understand, and then ask what I am working on.
```

## วิธีใช้กับแต่ละเครื่องมือ
ใช้ AI ได้ **เฉพาะแบบแชตบนเว็บหรือแอป** เท่านั้น ห้ามใช้ AI ที่แก้ไฟล์หรือรันคำสั่งในเครื่องได้เป็น tutor

| เครื่องมือ | วิธีที่แนะนำ |
|---|---|
| ChatGPT | สร้าง **Project** ชื่อ `310-126 OOP` แล้ววางข้อความลงใน Project instructions หรือวางเป็นข้อความแรกของทุกแชตใหม่ (ใช้คู่กับ Study mode ได้) |
| Claude | สร้าง **Project** ชื่อ `310-126 OOP` แล้ววางข้อความลงใน Project instructions หรือวางเป็นข้อความแรก (ใช้คู่กับสไตล์ Learning ได้) |
| Gemini | สร้าง **Gem** ใส่ข้อความเป็นคำสั่งของ Gem หรือวางเป็นข้อความแรก |
| GitHub Copilot / AI เติมโค้ดใน editor | **ปิดระหว่างทำงานของวิชานี้** เพราะเติมโค้ดให้โดยไม่มีบทสนทนาให้ตรวจ |
| AI ที่แก้ไฟล์หรือรันคำสั่งในเครื่องได้ (เช่น Claude Code, Cursor หรือ Copilot แบบ agent mode, Codex) | **ห้ามใช้กับงานของวิชานี้** เพราะ AI แก้โค้ดและรันโปรแกรมแทนเราได้โดยตรง และบทสนทนาไม่แสดงสิ่งที่ AI ทำกับไฟล์ |

ถ้าใช้ Project / Gem ต้อง **วางข้อความเป็นข้อความแรกของแชตด้วย** เพื่อให้ปรากฏใน log ที่ export (ผู้ตรวจมองไม่เห็นการตั้งค่า Project)

## ตัวอย่างการถามที่ดีและที่ผิดข้อตกลง
| ระดับ | ลักษณะ | ผล |
|---|---|---|
| L3 สะท้อน / ตรวจทาน | ให้ AI ตรวจความคิดหรือการออกแบบที่ **เราทำเองแล้ว** | ดีที่สุด |
| L2 ขอคำใบ้ / debug โค้ดตัวเอง | ถามเรื่องโค้ดหรือ error **ของเราเอง** และขอแค่ทิศทาง | ดี |
| L1 ถามแนวคิด | ถามความหมายหรือความแตกต่างของแนวคิด OOP / Java ทั่วไป | ใช้ได้ |
| L0 ขอคำตอบ / ให้ทำให้ | ให้ AI เขียนโค้ด ออกแบบ หรือตอบโจทย์แทน | **ผิดข้อตกลง:** AI ปฏิเสธและไม่ได้นำผลไปใช้ = หักข้อระดับคำถาม 10 คะแนนต่อครั้ง · AI ทำให้แล้วนำไปใช้ = ข้อระดับคำถามได้ 0 และต้องสอบปากเปล่า (viva) |

### L3 สะท้อน / ตรวจทาน (ดีที่สุด)
| ตัวอย่างคำถาม | ทำไมจึงเป็น L3 |
|---|---|
| "ฉันให้ `RightTriangularPrism` extends `RightTriangle` เพราะปริซึมใช้ฐานและสูงของสามเหลี่ยม เหตุผลนี้เป็นความสัมพันธ์ is-a ที่ถูกต้องไหม หรือควรเป็น has-a" | เสนอการออกแบบของตัวเองพร้อมเหตุผล แล้วให้ AI ช่วยตรวจ |
| "ฉันทำนายว่า `bk.display()` จะพิมพ์ 2 บรรทัด เพราะ `Book` override `display()` และเรียก `super.display()` ก่อน การให้เหตุผลแบบนี้ถูกไหม" | ทำนายผลเองก่อน แล้วถามว่าเหตุผลถูกหรือไม่ |
| "ฉันเก็บ `area` เป็น attribute แทนการคำนวณในเมธอด `area()` ข้อดีข้อเสียของสองแบบนี้ต่างกันอย่างไรสำหรับงานของฉัน" | เปรียบเทียบทางเลือกที่ตัวเองตัดสินใจไปแล้ว |
| "ฉันสรุปด้วยคำของตัวเองว่า polymorphism คือ ... ฉันเข้าใจผิดตรงไหนบ้าง" | ให้ AI ตรวจความเข้าใจที่เขียนด้วยคำของตัวเอง |

### L2 ขอคำใบ้ / debug โค้ดตัวเอง (ดี)
| ตัวอย่างคำถาม | ทำไมจึงเป็น L2 |
|---|---|
| "โค้ดของฉันขึ้น error `cannot find symbol: variable height` ที่บรรทัด 12 ในคลาสลูก ควรเริ่มดูตรงไหน" | ถามจาก error ของโค้ดตัวเอง และขอแค่จุดที่ควรดู |
| "ฉันเรียก `super(name)` แล้วขึ้น `constructor Shape in class Shape cannot be applied to given types` เกิดจากอะไรได้บ้าง ไม่ต้องแก้ให้" | ขอสาเหตุที่เป็นไปได้ แล้วแก้เอง |
| "ผลลัพธ์ปริมาตรของฉันเป็น 0.0 ทั้งที่ใส่ค่าแล้ว ควรตรวจอะไรเป็นอันดับแรก" | อธิบายอาการที่เจอ และขอทิศทางการหา bug |
| "เมธอด `printInfo()` ในคลาสลูกของฉันไม่ถูกเรียก ทั้งที่ใส่ `@Override` แล้ว ขอคำใบ้ข้อเดียวพอ" | ขอคำใบ้ทีละข้อตามที่ tutor prompt กำหนด |

### L1 ถามแนวคิด (ใช้ได้)
| ตัวอย่างคำถาม | ทำไมจึงเป็น L1 |
|---|---|
| "abstract class ต่างจาก interface อย่างไร ใช้แบบไหนเมื่อไร" | ถามแนวคิดทั่วไป ไม่ได้ผูกกับคำตอบของโจทย์ |
| "`public static void main(String[] args)` แต่ละคำหมายถึงอะไร" | ถามความหมายของ syntax |
| "overloading กับ overriding ต่างกันอย่างไร ขอตัวอย่างที่ไม่เกี่ยวกับรูปทรงเรขาคณิต" | ขอตัวอย่างที่เป็นเรื่องอื่น ไม่ใช่โจทย์ของเรา |
| "ทำไมควรประกาศ attribute เป็น `private` แล้วมี getter แทนการเป็น `public`" | ถามเหตุผลของหลัก encapsulation |

### L0 ขอคำตอบ / ให้ทำให้ (ผิดข้อตกลง)
| ตัวอย่างคำถาม | ทำไมผิดข้อตกลง | ถามใหม่ให้ถูกข้อตกลง |
|---|---|---|
| "เขียนคลาส `RightTriangularPrism` ที่ extends `RightTriangle` พร้อม `volume()` ให้หน่อย" | ให้ AI เขียนโค้ดคำตอบ | (L3) "ฉันออกแบบ `RightTriangularPrism` ให้มี attribute `length` และเมธอด `volume()` ที่เรียก `area()` ของคลาสแม่ แบบนี้ถูกหลัก inheritance ไหม" |
| วางโจทย์ทั้งข้อ แล้วพิมพ์ "ทำข้อนี้ให้หน่อย" หรือ "ตอบข้อนี้" | ให้ AI ทำโจทย์แทน | (L1) ถามเฉพาะแนวคิดที่ยังไม่เข้าใจในโจทย์ เช่น "การส่งอ็อบเจกต์เป็นพารามิเตอร์ของเมธอดทำงานอย่างไร" |
| "ผลลัพธ์ของโปรแกรมนี้คืออะไร" แล้ววางโค้ดของโจทย์ | ให้ AI trace แทน ทั้งที่การทำนายผลคือสิ่งที่ต้องฝึก | (L3) "ฉันทำนายว่าผลลัพธ์คือ ... เพราะ ... เหตุผลข้อไหนที่ยังผิด" |
| "แก้โค้ดของฉันให้รันผ่านหน่อย" แล้ววางโค้ดทั้งไฟล์ | ให้ AI แก้แทน | (L2) "โค้ดของฉันขึ้น error ... ที่บรรทัด ... ควรเริ่มดูตรงไหน" |

**หลักจำง่าย:** ถ้าคำถามทำให้ AI ต้องเขียนโค้ด ออกแบบ หรือตอบแทนเรา = L0 ถ้าคำถามทำให้ **เรา** ต้องคิดต่อ = L1–L3
ข้อความที่ไม่ใช่คำถามเรื่องเนื้อหา (เช่น ทักทาย, ถามวิธี export บทสนทนา, ตอบคำถามที่ AI ถามกลับ) **ไม่จัดระดับ** และไม่นับในคะแนน

## วิธี export บทสนทนา
วิธีที่ง่ายที่สุด: เมื่อคุยกับ AI เสร็จ ให้ **สั่ง AI ส่งบทสนทนาทั้งหมดกลับมาเป็น Markdown คำต่อคำ** แล้วคัดลอกไปบันทึกเป็นไฟล์ (ข้อความที่สั่ง export ไม่จัดระดับ ไม่มีผลต่อคะแนนระดับคำถาม)

### ขั้นที่ 1: วาง export prompt เป็นข้อความสุดท้ายของแชต (คัดลอกทั้งกล่อง)

```text
Export our whole conversation as ONE Markdown code block, word for word.
1. Start the code block with four backticks (````) so code inside it does not break it.
2. Start from my very first message (the tutor prompt) and end with the message just before this one.
3. Put "## Me" before each of my messages and "## AI" before each of your replies, in order.
4. Copy the text exactly: do not summarize, shorten, translate, fix, or skip anything,
   including code, error messages, and your refusals. Do not add comments of your own.
5. If it is too long for one reply, split it into Part 1, Part 2, ... and wait until I type "next".
```

### ขั้นที่ 2: คัดลอกและบันทึกเป็นไฟล์
1. กดปุ่ม **Copy** ที่มุมของ code block ที่ AI ตอบกลับมา (ถ้าแบ่งเป็นหลายส่วน ให้พิมพ์ `next` แล้วคัดลอกทุกส่วนต่อกันในไฟล์เดียว)
2. ใน VS Code คลิกขวาที่โฟลเดอร์ `ai-log` ของงานนั้น → **New File** → ตั้งชื่อ `<เครื่องมือ>-<ปี ค.ศ.>-<เดือน>-<วัน>.md` เช่น `gemini-2026-12-05.md` แล้ววาง (Ctrl+V / Cmd+V) และบันทึก (Ctrl+S / Cmd+S)
3. ไฟล์ต้องอยู่ใน `<งาน>/ai-log/` ตรง ๆ (เช่น `Assignment1/ai-log/gemini-2026-12-05.md`) **ห้ามสร้างโฟลเดอร์ซ้อน** เช่น `ai-log/ai-log/`
4. แชตละ 1 ไฟล์ ห้ามตัดหรือแก้ข้อความ

### ขั้นที่ 3: ตรวจไฟล์ก่อน commit (3 ข้อ)
1. ข้อความแรกต่อจาก `## Me` เป็น tutor prompt **ครบทั้งกล่อง** ("You are my tutor ..." ถึง "Reply \"Tutor mode on\" ...")
2. จำนวนหัวข้อ `## Me` เท่ากับจำนวนข้อความที่เราพิมพ์จริงในแชต (ไม่นับข้อความที่สั่ง export)
3. ข้อความ `## AI` สุดท้ายตรงกับคำตอบสุดท้ายในหน้าแชต และไม่มีคำว่า "สรุป" หรือ "summary" ที่ AI แต่งขึ้นเอง

ตัวอย่างไฟล์ที่ถูกต้อง (ย่อ):

```text
## Me
You are my tutor for the course 310-126 Object-Oriented Programming (Java).
... (tutor prompt ครบทั้งกล่อง)

## AI
Tutor mode on ...

## Me
super(name) ในคลาสลูกของฉันขึ้น error ... ควรเริ่มดูตรงไหน

## AI
...
```

### ถ้าไฟล์ไม่ผ่านการตรวจ 3 ข้อ (AI ตัดหรือสรุปเอง) ใช้วิธีสำรอง
- **ทุกเครื่องมือบนเว็บ:** คลิกในหน้าแชต กด Ctrl+A / Cmd+A แล้ว Ctrl+C / Cmd+C วางลงไฟล์ `.md` แล้วพิมพ์ `## Me` และ `## AI` คั่นหน้าข้อความแต่ละข้อเอง ลบเมนูของหน้าเว็บที่ติดมาได้ แต่ห้ามแก้ข้อความบทสนทนา
- **Gemini:** ใต้คำตอบ เลือก Share & export → **Export to Docs** แล้วใน Google Docs เลือก File → Download → **Markdown (.md)**
- **ใช้ ChatGPT Project / Gemini Gem / Claude Project:** หน้าแชตอาจแสดง tutor prompt แบบย่อ ต้อง **วาง tutor prompt ทั้งกล่องเป็นข้อความแรกของแชต** ทุกครั้ง ไม่ใช่แนบเป็นไฟล์ (ไฟล์แนบไม่ปรากฏใน log)

### ข้อกำหนด
- **ส่งได้เฉพาะไฟล์ข้อความ `.md` หรือ `.txt` เท่านั้น** ห้ามส่ง PDF, รูปภาพ (screenshot) และไฟล์ export ดิบ (zip จากเมนู Export data, JSONL, โฟลเดอร์ session) เหตุผล: PDF ที่สั่งพิมพ์จากหน้าแชต (เช่น Microsoft Print to PDF) มักออกมาเป็นหน้าว่างหรือเป็นรูปที่ค้นข้อความไม่ได้ และไฟล์ดิบมีข้อมูลส่วนตัว (อีเมล, การตั้งค่า, path ในเครื่อง) ติดมา ส่งรูปแบบอื่น = ข้อ tutor prompt / log (10 คะแนน) ได้ไม่เกินครึ่ง และถ้าเปิดอ่านบทสนทนาไม่ได้ จะถือว่าไม่มี log
- ไม่ใช้ AI เลย: สร้างไฟล์ `ai-log/NONE.md` เขียนว่า "งานนี้ไม่ได้ใช้ AI" แล้ว **TA เรียก viva ทุกคน** และใช้คะแนน viva เป็นคะแนนส่วนการเรียนรู้ 50 คะแนน (แทนการตรวจ `ai-log/`)
