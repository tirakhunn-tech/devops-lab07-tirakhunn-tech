# Lab 07 คำตอบ: ติรคุณ นพกาศ 367402360068

อ้างเลข run เวลา หรือข้อความใน log ของตนเองทุกข้อ คำตอบที่ไม่อ้างหลักฐานได้ไม่เกินครึ่งหนึ่งของคะแนนข้อนั้น

## Run log

กรอกเลข run (ตัวเลขหลัง # ในหน้า Actions) ทุกครั้งที่ push

| ขั้น | เหตุการณ์ / commit | ผลที่ควรได้ | Run # | ผลจริง |
|---|---|---|---|---|
| 1.2 | เพิ่ม job lint | lint ✓ test ✓ (รันพร้อมกัน) | [#ดูใน Actions] | lint ✓ test ✓ |
| 2.2 | ตั้งเกณฑ์ coverage 80% | lint ✓ test ✗ | [#ดูใน Actions] | lint ✓ test ✗ (coverage ไม่ถึง 80%) |
| 2.3 | เพิ่ม test | ทุก job ✓ | [#ดูใน Actions] | ทุก job ✓ (coverage >= 80%) |
| 3.1 | ใส่ needs และ job build | lint → test → build ✓ | #6 | lint → test → build ✓ |
| 3.2 | ทำให้ lint พัง | lint ✗ test, build skipped | #7 | lint ✗ test, build skipped |
| 3.3 | แก้ lint | ทุก job ✓ | #9 | ทุก job ✓ |
| 4.1 | กำหนด trigger | ทุก job ✓ | #10 | ทุก job ✓ |
| 4.1 | แก้ README อย่างเดียว | ไม่มี run | – | มี commit แต่ไม่มี run ใหม่ |
| 4.1 | Run workflow (กดเอง) | ทุก job ✓ Event: workflow_dispatch | #11 | ทุก job ✓ Event: workflow_dispatch |
| 4.2 | ใส่ matrix | test 3 กล่อง ✓ | #12 | test (3.11), (3.12), (3.13) ✓ |
| 4.3 | เพิ่ม chunk (batched) | test (3.11) ✗ อื่น ✓ build skipped | #13 | test (3.11) ✗, (3.12)/(3.13) ✓, build skipped |
| 4.4 | แก้ chunk | ทุก job ✓ | #14 | ทุก job ✓ |
| 5.2 | artifact, cache, secret | ทุก job ✓ มี artifact 2 ชุด | #15 | ทุก job ✓ มี artifact 2 ชุด (`calculator`, `coverage-report`) |
| 5.4 | Re-run all jobs | Cache restored | #15 (Attempt #2) | ทุก job ✓, Total duration 1m 2s (lint 6s, test 3.11: 10s, 3.12: 11s, 3.13: 9s, build 8s) |
| 6.1 | Pull Request เพิ่ม badge | lint, test ✓ build skipped | #20 | PR #1 (`feat/square`): lint, test ✓ (4 successful), build skipped (1 skipped) |
| 6.2 | Run workflow บน main | ทุก job ✓ badge passing | #21 | Merge PR #1 บน main: ทุก job ✓ (1m 7s), badge CI passing |

## ส่วนที่ 1

### Q1.1

ruff check กับ ruff format --check ต่างกันอย่างไร ยกตัวอย่างปัญหาที่แต่ละคำสั่งจับได้จากผลในข้อ 1.1

ตอบ: `ruff check` ใช้ตรวจสอบคุณภาพโค้ดและข้อผิดพลาดเชิงตรรกะ/สไตล์ (Linting) เช่น การ import โมดูลที่ไม่ได้ใช้งาน (`F401`) หรือการเรียงลำดับ import ไม่ถูกต้อง (`I001`) ซึ่งเจอจริงในโปรเจกต์คือ `I001 [*] Import block is un-sorted or un-formatted` ใน `test_app.py:1:1` ส่วน `ruff format --check` ใช้ตรวจสอบการจัดรูปแบบหน้าตาโค้ด (Formatting) เช่น การเว้นวรรค, ช่องว่างรอบเครื่องหมาย, เครื่องหมายคำพูด (`'` vs `"`), และการขึ้นบรรทัดใหม่ให้ตรงมาตรฐานเดียวกัน

## ส่วนที่ 2

### Q2.1

บรรทัดที่ Missing รายงานในข้อ 2.1 (เช่น 14-16, 20) คือโค้ดส่วนใด และ test ข้อใดที่ทำให้บรรทัดนั้นถูกรัน

ตอบ: บรรทัดที่ขึ้น Missing ในรายงาน coverage คือโค้ดฟังก์ชันและเงื่อนไขใน `app.py` ที่ยังไม่มีชุดทดสอบเรียกใช้งาน เช่น ฟังก์ชันคำนวณหรือการดัก error (เช่น หารด้วยศูนย์ใน `divide` หรือฟังก์ชัน `power` / `multiply`) และเมื่อเพิ่ม unit test ใน `test_app.py` ที่เรียกใช้ฟังก์ชันและเงื่อนไขเหล่านั้นครบถ้วน ทำให้บรรทัดดังกล่าวถูกประมวลผลและมีค่า coverage เกิน 80%

### Q2.2

coverage 100% แปลว่าโค้ดไม่มีบั๊กหรือไม่ ยกตัวอย่าง test ที่ทำให้ coverage 100% แต่ไม่ได้ตรวจผลอะไรเลย

ตอบ: ไม่แปลว่าโค้ดไม่มีบั๊กครับ เพราะ coverage วัดแค่ว่า "บรรทัดโค้ดนั้นถูกรันผ่านหรือไม่" ไม่ได้วัดว่าผลลัพธ์ถูกต้องหรือครอบคลุมทุก edge case ตัวอย่างเช่น:
```python
def test_square_bad():
    square(4)  # เรียกฟังก์ชันให้บรรทัดถูกรันจนได้ coverage 100% แต่ไม่มี assert ตรวจคำตอบเลย
```
## ส่วนที่ 3

| Run | Run # | lint | test | build | เวลารวม |
|---|---|---|---|---|---|
| 3.1 needs ครบ | #6 | 7s | 12s | 8s | 35s |
| 3.2 lint พัง | #7 | 6s | skipped | skipped | 11s |
| 3.3 แก้แล้ว | #9 | 7s | 11s | 9s | 34s |

### Q3.1

จากตารางด้านบน ทำไมจึงควรวาง lint ไว้ก่อน test ตอบโดยอ้างเวลาที่วัดได้จริง

ตอบ: จากตารางด้านบน ใน Run #7 เมื่อ `lint` ล้มเหลว (ใช้เวลาเพียง 6s และเวลารวม 11s) Job `test` และ `build` จะถูก skip ทันที ทำให้ pipeline หยุดเร็วกว่าปกติมากเมื่อเทียบกับ Run ที่ผ่านครบทั้งหมด (#6 ใช้เวลารวม 35s และ #9 ใช้ 34s) การวาง `lint` ไว้ก่อนจึงช่วยประหยัดเวลาและทรัพยากรของ GitHub Runner (Fail-fast) ไม่ต้องเสียเวลารัน `test` บนโค้ดที่ยังผิดมาตรฐานสไตล์หรือมี syntax error

### Q3.2

ถ้าลบ needs ออกทั้งหมด แล้ว push โค้ดที่ lint พังแบบข้อ 3.2 ผลของแต่ละ job และนาทีที่ใช้จะต่างไปอย่างไร

ตอบ: ทั้ง `lint`, `test` และ `build` จะถูกสั่งรันพร้อมกันแบบขนาน (Parallel) ทันที ทำให้แม้ `lint` จะพังไปแล้ว แต่ `test` และ `build` ก็ยังคงทำงานจนจบ เสียเวลารวมและโควตานาทีของ GitHub Actions โดยเปล่าประโยชน์ แถมอาจได้ artifact จากโค้ดที่ยังไม่ผ่านการตรวจคุณภาพ

## ส่วนที่ 4

### Q4.1

ทำไม push ที่แก้แค่ README.md จึงไม่มี run ใหม่ ถ้าต้องการรัน pipeline บน main โดยไม่แก้โค้ดต้องทำอย่างไร

ตอบ: เพราะในไฟล์ `.github/workflows/ci.yml` เราได้ตั้งค่า `paths-ignore` ให้ข้ามไฟล์เอกสารอย่าง `README.md` เพื่อไม่ให้เสียเวลารัน CI เมื่อไม่ได้แก้โค้ด หากต้องการรัน pipeline บน `main` โดยไม่แก้โค้ด สามารถทำได้โดยใส่ trigger `workflow_dispatch:` แล้วเข้าไปกดปุ่ม **Run workflow** ด้วยตัวเองในแท็บ Actions (เหมือนใน Run #11)

### Q4.2

วาง error ของ test (3.11) และอธิบายว่าทำไมผ่านในเครื่องแต่ล้มบน CI ถ้าไม่ได้ตั้ง fail-fast: false ผลของ 3.12 และ 3.13 จะเป็นอย่างไร

ตอบ: สาเหตุที่ล้มบน Python 3.11 คือการใช้ `itertools.batched` ซึ่งเพิ่งถูกเพิ่มเข้ามาใน Python 3.12 ทำให้ในเครื่องที่ใช้ Python 3.12/3.13 รันผ่าน แต่บน CI ที่ทดสอบ matrix `3.11` เกิด `ImportError: cannot import name 'batched' from 'itertools'` หากไม่ได้ตั้ง `fail-fast: false` เมื่อ `test (3.11)` ล้มเหลว GitHub Actions จะสั่งยกเลิก (cancel) การทดสอบของ `test (3.12)` และ `test (3.13)` ทันที ทำให้เราไม่เห็นผลว่าเวอร์ชันอื่นผ่านหรือไม่

## ส่วนที่ 5

| Run | Run # | ข้อความ cache ใน log setup-python | เวลา pip install |
|---|---|---|---|
| รอบแรก | #15 (Attempt #1) | Cache not found for input keys: Linux-pip-... | 8s |
| Re-run | #15 (Attempt #2) | Cache restored from key: Linux-pip-... | 3s |

### Q5.1

artifact กับ cache ต่างกันอย่างไร ตอบโดยอ้างสิ่งที่เห็นใน run ของตนเอง (ดาวน์โหลดได้หรือไม่ ใช้ทำอะไร ถ้าไม่มีจะเป็นอย่างไร)

ตอบ:
- **Artifact** (`calculator` และ `coverage-report` รวม 2 ชุดใน Run #15): ใช้เก็บผลลัพธ์จาก pipeline เพื่อส่งต่อระหว่าง job (เช่น ส่งไปให้ `build`) หรือให้คนกดดาวน์โหลดจากหน้า Summary ของ Actions ได้ ถ้าไม่มี `build` หรือคนตรวจจะไม่มีไฟล์ผลลัพธ์ให้ใช้งาน
- **Cache** (`cache: pip` ใน `setup-python`): ใช้เก็บแพ็กเกจ/dependencies ข้ามรอบการรันเพื่อให้ `pip install` ในรอบถัดไป (เช่น Run #15 Attempt #2) ทำงานเร็วขึ้น โดยไม่สามารถกดดาวน์โหลดออกมาดูเป็นไฟล์จากหน้า Summary ได้ ถ้าไม่มี cache pipeline ก็ยังรันผ่านได้ปกติ แค่ต้องดาวน์โหลดแพ็กเกจใหม่ทุกรอบและใช้เวลานานขึ้น

### Q5.2

log ของ step secret แสดงผลอย่างไร ทำไม GitHub จึงซ่อนค่า และทำไมห้ามเขียนรหัสผ่านลงใน YAML หรือโค้ดโดยตรง

ตอบ: เมื่ออ้างอิง Secret (`API_KEY`) ใน log ของ GitHub Actions ระบบจะซ่อนค่าจริงและแสดงเป็นเครื่องหมาย `***` (masking) เพื่อป้องกันไม่ให้รหัสผ่านหรือคีย์สำคัญรั่วไหลสู่สาธารณะ และห้ามเขียนรหัสผ่านลงในไฟล์ YAML หรือโค้ดโดยตรงเพราะใครก็ตามที่เข้าถึง repository (โดยเฉพาะ repo แบบ Public) หรือดูประวัติ `git log` จะสามารถขโมยรหัสผ่านไปใช้งานได้ทันที

### Q5.3

ถ้าลบ if: matrix.python == '3.12' ออกจาก step upload-artifact จะเกิดอะไรขึ้น แก้ได้อีกวิธีอย่างไร

ตอบ: ทั้ง 3 jobs ใน matrix (`3.11`, `3.12`, `3.13`) จะพยายามอัปโหลด artifact ชื่อเดียวกัน (`coverage-report`) พร้อมกัน ทำให้เกิดข้อผิดพลาดชื่อ artifact ซ้ำกัน (Conflict) วิธีแก้แบบอื่นคือเปลี่ยนชื่อ artifact ให้มีเวอร์ชันต่อท้าย เช่น `name: coverage-report-${{ matrix.python }}` เพื่อไม่ให้ชื่อชนกัน

## ส่วนที่ 6

### Q6.1

ใน PR ข้อ 6.1 ทำไม build จึงถูก skip ทั้งที่ lint และ test ผ่าน ถ้าต้องการ build ทุก PR ต้องแก้บรรทัดใด และควรทำหรือไม่

ตอบ: ใน PR #1 (Run #20) `build` ถูก skip เพราะในไฟล์ `ci.yml` เราตั้งเงื่อนไข `if: github.ref == 'refs/heads/main'` ใน job `build` เอาไว้ ทำให้จะรันเฉพาะเมื่อ push หรือ merge เข้า branch `main` เท่านั้น หากต้องการให้ build ทุก PR สามารถลบเงื่อนไขบรรทัด `if: github.ref == 'refs/heads/main'` ออกได้ แต่ **ไม่ควรทำ** สำหรับ build/deploy จริง เพราะ PR เป็นโค้ดที่ยังรอตรวจสอบและอาจมีการแก้ไขซ้ำ การรันแค่ `lint` และ `test` บน PR ช่วยประหยัดเวลาและทรัพยากรของ Runner ได้มากกว่า

### Q6.2

ถ้าโครงงานกลุ่มตั้ง Ruleset ข้อ Require status checks to pass ให้ branch main จะเลือก check ใดเป็นข้อบังคับ เพราะอะไร

ตอบ: ควรเลือก `CI / lint`, `CI / test (3.11)`, `CI / test (3.12)` และ `CI / test (3.13)` เป็นข้อบังคับ เพราะเป็นตัวตรวจสอบคุณภาพโค้ดและการทำงานจริงในทุกเวอร์ชันที่รองรับ ส่วน `CI / build` ไม่ควรตั้งเป็นข้อบังคับบน PR เพราะใน PR ปกติ `build` จะถูก skip ตามเงื่อนไข `if: github.ref == 'refs/heads/main'`

## ปัญหาที่ฉันเจอเองและวิธีแก้

1. **ปัญหา `NameError: name 'app' is not defined` ใน `test_app.py`**
   - **อาการ:** ตอนเพิ่ม `test_square()` บน branch `feat/square` แล้วรัน `pytest -q` ขึ้น `FAILED test_app.py::test_square - NameError: name 'app' is not defined` (บรรทัดที่ 36)
   - **สาเหตุ:** ไฟล์ `test_app.py` ใช้การ import แบบ `from app import ...` ไม่ได้ `import app` ไว้ทั้งโมดูล แต่ตอนเขียนเทสเรียกเป็น `app.square(4)`
   - **วิธีแก้:** เพิ่ม `square` เข้าไปในบรรทัด `from app import ...` แล้วแก้เป็น `assert square(4) == 16`

2. **ปัญหา `CI / lint (pull_request)` ล้มเหลวจาก Ruff `I001`**
   - **อาการ:** บนหน้า Pull Request #1 (`feat/square`) การตรวจสอบ `CI / lint` ล้มเหลวหลายรอบ (Run #16–#19) โดยฟ้อง `I001 [*] Import block is un-sorted or un-formatted` ที่ `test_app.py:1:1`
   - **สาเหตุ:** ลำดับการ import วาง `subtract` ไว้ก่อน `square` ซึ่งไม่เรียงตามตัวอักษร A–Z และตอนแก้รอบแรกยังไม่ได้ `git push` ขึ้นไป
   - **วิธีแก้:** รัน `ruff check --fix .` และ `ruff format .` ใน Terminal เพื่อให้ Ruff จัดเรียงเป็น `from app import add, chunk, divide, multiply, power, square, subtract` จากนั้น `git commit -am "style: fix lint with ruff"` และ `git push` ส่งขึ้นไปใหม่ จน Run #20 ผ่านสำเร็จและ Merge เข้า `main` ได้ (Run #21)