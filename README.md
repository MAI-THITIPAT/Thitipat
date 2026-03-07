# ## สรุปการทำงานของ Process ใน OS ผ่านตัวอย่างโค้ด

ไฟล์ในโปรเจกต์นี้ (`main.c`, `parrent.c`, `mama.c`) ถูกออกแบบมาเพื่อสาธิตแนวคิดสำคัญของ **Process** ในระบบปฏิบัติการ (Operating System) ได้แก่:

- **การสร้าง process ลูกด้วย `fork()`**
- **พฤติกรรมของ parent / child**
- **orphan process และ zombie process (แนวคิด)**
- **การจบ (terminate) process ด้วยสัญญาณ `kill()`**

ด้านล่างนี้คือคำอธิบายแบบอ่านง่าย พร้อมเชื่อมโยงกับโค้ดในแต่ละไฟล์

---

## 1. Process คืออะไรในมุมมองของ OS

- **Process**: คือโปรแกรมที่กำลัง “รันอยู่จริง” บนหน่วยความจำ พร้อม context ครบ เช่น
  - ค่า register
  - stack / heap / code segment
  - open files
  - PID (Process ID) ที่ OS ใช้ระบุตัว
- ระบบปฏิบัติการจะเก็บข้อมูล process ไว้ใน **Process Control Block (PCB)** และใช้ **scheduler** เลือก process มารันบน CPU แบบสลับกันไป

เมื่อตัวโปรแกรมในภาษา C เรียก `fork()` OS จะ:

1. สร้าง process ใหม่ (child) โดย copy สถานะจาก process เดิม (parent)
2. กำหนด PID ใหม่ให้ child
3. ทำให้ทั้ง parent และ child กลับไปทำงานต่อจากบรรทัด `fork()` เหมือนกัน แต่ได้ค่าคืน (`return value`) ต่างกัน

---

## 2. ภาพรวมโค้ดทั้งสามไฟล์

- **`main.c`**: ตัวอย่างการสร้าง child ที่ทำงานต่ออยู่ในขณะที่ parent จบไปก่อน → นำไปสู่แนวคิด **orphan process**
- **`parrent.c`**: ตัวอย่าง parent ที่ “ฆ่า” child ด้วย `kill(pid, SIGTERM)` แล้วตัวเองก็จบ → สาธิตการจัดการชีวิตของ child โดยตรง
- **`mama.c`**: ตัวอย่าง parent ที่ **ยังไม่เรียก `wait()`** ให้ child → เชื่อมกับแนวคิด **zombie process** (ในระบบจริง)

แต่ละไฟล์ใช้ `fork()` เหมือนกัน ต่างกันที่ **“หลังจาก fork แล้วทำอะไรต่อ”** ซึ่งทำให้พฤติกรรม process แตกต่างกัน

---

## 3. อธิบายการทำงาน `main.c`

โค้ดหลัก:

```c
pid_t pid = fork();

if (pid == 0) {
    sleep(5);
    printf("Child still running\n");
} else {
    printf("Parent exiting\n");
}
```

- `fork()` แบ่งออกเป็น 2 สาย:
  - **Child (`pid == 0`)**
    - `sleep(5);` → หยุด 5 วินาที (ถูก OS นำออกจาก CPU ชั่วคราว)
    - พิมพ์ `"Child still running\n"`
  - **Parent (`pid > 0`)**
    - พิมพ์ `"Parent exiting\n"`
    - จากนั้น `main()` จบ → process parent จบการทำงาน

### มุมมอง OS

- หลังจาก parent จบไปแล้ว แต่ child ยังรันอยู่ → child กลายเป็น **orphan process**
- OS จะให้ process พิเศษ (เช่น `init` หรือ `systemd`) มารับเลี้ยง child แทน เพื่อจัดการเมื่อ child จบ (เรียก `wait()` ให้)

**ประเด็นที่น่าสนใจ**

- แสดงให้เห็นว่า parent กับ child สามารถมี “อายุ” ไม่เท่ากัน
- การจบของ parent ไม่ได้ kill child โดยอัตโนมัติ (ขึ้นกับโปรแกรมว่าจะจัดการอย่างไร)

---

## 4. อธิบายการทำงาน `parrent.c`

โค้ดหลัก:

```c
pid_t pid = fork();

if (pid == 0) {  // Child
    while (1) {
        printf("Child running...\n");
        sleep(2);
    }
} else {  // Parent
    sleep(5);
    printf("Parent terminating child\n");

    kill(pid, SIGTERM);  // kill child

    printf("Parent exiting\n");
}
```

### ฝั่ง Child

- เข้าลูป `while (1)` ไม่มีวันจบเอง
- พิมพ์ `"Child running...\n"` ทุก 2 วินาที
- ถ้าไม่มีใครมาหยุด จะ “รันไปเรื่อย ๆ”

### ฝั่ง Parent

- `sleep(5);` → ปล่อยให้ child รันไปก่อนสักพัก
- พิมพ์ `"Parent terminating child\n"`
- เรียก `kill(pid, SIGTERM);`
  - ส่งสัญญาณ `SIGTERM` ไปยัง child
  - โดยปกติแล้ว `SIGTERM` จะทำให้ process จบการทำงาน
- พิมพ์ `"Parent exiting\n"` แล้วจบ process parent

### มุมมอง OS

- OS เก็บว่ามี 2 process: parent กับ child
- เมื่อตัว parent ส่งสัญญาณ `SIGTERM` ให้ child:
  - kernel จะทำให้ child จบ
  - เคลียร์ resource ต่าง ๆ ของ child (ถ้ามี `wait()` จาก parent หรือ process อื่นมารับผล)

**ประเด็นที่น่าสนใจ**

- แสดงให้เห็นว่า parent สามารถ “ควบคุมชีวิต” ของ child ได้ด้วยสัญญาณ (signal)
- ใช้สาธิตแนวคิด **process control** และการจัดการ resource ไม่ให้ child วิ่งทิ้งไว้จนกิน CPU / memory

---

## 5. อธิบายการทำงาน `mama.c`

โค้ดหลัก:

```c
pid_t pid = fork();

if (pid == 0) {
    printf("Child process finished\n");
} else {
    sleep(5);   // parent ยังไม่เรียก wait()
    printf("Parent finished\n");
}
```

### ฝั่ง Child

- พิมพ์ `"Child process finished\n"`
- จากนั้นจบทันที

### ฝั่ง Parent

- `sleep(5);` → ยังไม่ทำอะไรเกี่ยวกับ child ทันที
- พิมพ์ `"Parent finished\n"` แล้วจบ

### เชื่อมกับแนวคิด Zombie Process

- ในระบบจริง ๆ ถ้า **child จบแล้ว แต่ parent ยังไม่เรียก `wait()`**:
  - ข้อมูลสถานะของ child (exit status) จะยังค้างอยู่ในตาราง process ของ OS
  - child ในสถานะนี้เรียกว่า **zombie process**
- ในโค้ดนี้ไม่ได้เขียน `wait()` แต่อาจไม่ได้เห็นผลชัดเจนเสมอ (ขึ้นกับระบบและเวลาที่สังเกต) แต่ใช้เพื่ออธิบายแนวคิดว่า:
  - **ควรเรียก `wait()` หรือ `waitpid()` ใน parent หลัง child จบ** เพื่อล้าง zombie ทิ้ง

---

## 6. เปรียบเทียบความแตกต่างของทั้งสามไฟล์

- **จุดร่วม**
  - ใช้ `fork()` สร้าง child จาก parent
  - มีการแยกการทำงานของ parent และ child ผ่าน `if (pid == 0) { ... } else { ... }`

- **จุดต่างหลัก**

1. **`main.c` – Orphan แนวคิด parent จบก่อน**
   - Parent พิมพ์ `"Parent exiting"` แล้วจบทันที
   - Child `sleep(5)` แล้วยังพิมพ์ `"Child still running"`
   - ชี้ให้เห็นว่า child สามารถอยู่ต่อได้แม้ parent หายไป

2. **`parrent.c` – Parent ควบคุมชีวิต Child**
   - Child รันวนลูปไม่จบเอง
   - Parent รอ 5 วินาที แล้วส่ง `SIGTERM` ไป kill child
   - แสดงการใช้ `kill()` และ signal เพื่อจัดการ process ที่สร้างขึ้น

3. **`mama.c` – เชื่อมแนวคิด Zombie**
   - Child จบเร็ว (พิมพ์แล้วออก)
   - Parent ยัง `sleep(5)` โดยไม่เรียก `wait()`
   - ใช้อธิบายว่าถ้าไม่ `wait()` อาจเกิด zombie process

---

## 7. สิ่งที่ควรจำเกี่ยวกับ Process ใน OS

- **`fork()`**: ใช้สร้าง process ลูกจาก process แม่
- **Parent / Child**:
  - มีโค้ดเหมือนกัน แต่ใช้ค่าคืนจาก `fork()` แยก flow การทำงาน
- **Orphan process**:
  - เกิดเมื่อ parent จบไปก่อน แต่ child ยังรันอยู่
  - OS จะยกให้ process พิเศษมารับเลี้ยง
- **Zombie process**:
  - เกิดเมื่อ child จบแล้ว แต่ parent ยังไม่เรียก `wait()` มารับ exit status
  - กิน slot ในตาราง process โดยไม่ทำงานอะไรแล้ว
- **Signal (`kill`, `SIGTERM`, ฯลฯ)**:
  - ใช้ควบคุม/สั่งจบ process
  - เป็นเครื่องมือสำคัญในการจัดการ process ระดับ OS

---

## 8. แนะนำการทดลองเพิ่มเติม

ถ้าอยากเข้าใจลึกขึ้น ลอง:

- คอมไพล์และรันทีละไฟล์ แล้วสังเกตลำดับข้อความที่พิมพ์ออกมา
- ใช้คำสั่งอย่าง `ps`, `top`, `htop` (บน Linux) เพื่อดู process ในขณะที่โปรแกรมรัน
- ลองเพิ่ม `wait()` หรือ `waitpid()` ใน parent แล้วสังเกตความต่าง

ไฟล์ทั้งสามนี้จึงเป็นตัวอย่างที่ดีในการเข้าใจ **แนวคิด process, parent/child, orphan, zombie, signal** ในระบบปฏิบัติการ ผ่านโค้ด C สั้น ๆ อ่านง่าย และเชื่อมโยงกับพฤติกรรมจริงใน OS ได้อย่างชัดเจน

