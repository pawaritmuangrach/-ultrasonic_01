# Ultrasonic 40 kHz TDOA — จากต้นแบบ 1 TX + 2 RX สู่ Array แทน LiDAR

หลักการและที่มาของสูตรทั้งหมดอยู่ใน [`US015_TDOA_Codex_Spec.md`](US015_TDOA_Codex_Spec.md) เอกสารนี้สรุปเฉพาะสิ่งที่จำเป็นต่อการต่อวงจร รัน และตีความผลลัพธ์

หัวข้อ 1-6 คือต้นแบบเริ่มต้น (1 TX + 2 RX บน Arduino Nano) ที่ build/upload/ทดสอบจริงแล้ว — ถ้าต้องการภาพรวม
การออกแบบขั้นสูงขึ้น (Y-array, MIMO, ทำไม phased array ใช้ไม่ได้, เปรียบเทียบ Nano/ESP32) ข้ามไปหัวข้อ
**[7. จากต้นแบบ TDOA สู่การออกแบบ Ultrasonic Array เต็มรูปแบบ](#7-จากต้นแบบ-tdoa-สู่การออกแบบ-ultrasonic-array-เต็มรูปแบบ-y-array--mimo)** ได้เลย

## 1. Wiring

```
US-015 board 1 (มีตัวส่ง T และตัวรับ R1)
  VCC  -> 5V
  GND  -> GND
  TRIG -> Nano A2
  ECHO -> Nano A0

US-015 board 2 (ถอด/ปิดหัวส่ง ใช้เฉพาะตัวรับ R2)
  VCC  -> 5V
  GND  -> GND
  TRIG -> Nano A2   (สาย TRIG ต่อร่วมกับบอร์ด 1)
  ECHO -> Nano A1
```

A0/A1/A2 ถูกใช้เป็นขา **digital** ล้วน (PC0/PC1/PC2) ไม่มีการเรียก `analogRead()` กับ ECHO เพราะ ECHO เป็นสัญญาณ LOW/HIGH ไม่ใช่ waveform 40 kHz จริง

### 1.1 กรณีใช้ทรานสดิวเซอร์ดิบ (ไม่มี comparator ในตัว)

ถ้าฮาร์ดแวร์ของคุณเป็นทรานสดิวเซอร์ดิบต่อตรงเข้า A0/A1 (ไม่ใช่โมดูล US-015/HC-SR04 สำเร็จรูปที่มีวงจรขยาย+comparator ในตัว) **จะใช้งานไม่ได้** เพราะสัญญาณจาก piezo รับเป็น AC ระดับ mV เท่านั้น ขา digital input จะไม่เห็น echo จริง ต้องเพิ่มวงจร analog front-end ต่อหน้า A0/A1 แต่ละช่อง ประกอบด้วย 4 สเตจ (ทรานซิสเตอร์ NPN ทั่วไป 4 ตัว/ช่อง):

1. ขยายสัญญาณ 2 สเตจ (common-emitter amplifier, AC-coupled)
2. Envelope detector (ใช้ขา Base-Emitter ของทรานซิสเตอร์อีกตัวแทนไดโอด + ตัวเก็บประจุ)
3. Threshold switch (ทรานซิสเตอร์อีกตัวทำหน้าที่เทียบระดับแทน comparator IC)

วงจรนี้ **output จะ idle ที่ HIGH แล้วลง LOW เมื่อพบสัญญาณ** (กลับด้านกับโมดูลสำเร็จรูป) โค้ดมี flag `ECHO_ACTIVE_LOW` (ตั้งเป็น 1 ไว้แล้วในไฟล์ .ino) เพื่อรองรับ polarity แบบนี้ — ถ้าเปลี่ยนไปใช้โมดูลสำเร็จรูปจริงในอนาคต ให้ตั้งกลับเป็น 0

แนะนำจัดวางแบบสมมาตรสำหรับ calibrate:

```
R1        T        R2
|---------|---------|
      แผ่นสะท้อนเรียบ 30-50 cm ด้านหน้า
```

## 2. Flash และเปิด Serial

1. เปิด `ultrasonic_tdoa_nano/ultrasonic_tdoa_nano.ino` ด้วย Arduino IDE, เลือกบอร์ด "Arduino Nano" / processor ATmega328P (เก่า ถ้า upload ไม่ผ่านให้ลอง "ATmega328P (Old Bootloader)")
2. Upload
3. เปิด Serial Monitor/Serial Plotter ที่ **115200 baud** — หรือใช้หน้าเว็บ simulation ใน `simulation/index.html` แทน (ดูหัวข้อ 6)

ค่าเริ่มต้นของ output คือ **CSV** (ส่ง `s` ทาง Serial เพื่อสลับเป็น human-readable)

Header ของ CSV:

```
timestamp_ms,r1_pulse_us,r2_pulse_us,r1_cm,r2_cm,raw_dt_us,calibrated_dt_us,path_diff_cm,angle_deg,confidence,status,cycle_shift
```

ตัวอย่างบรรทัดข้อมูล:

```
1250,212.5,230.5,3.64,3.95,18.0,18.0,0.617,7.10,91,VALID,0
```

Human-readable (หลังส่ง `s`):

```
R1=212.5us 3.64cm | R2=230.5us 3.95cm | raw_dt=18.0us | calibrated_dt=18.0us | path=0.617cm | angle=7.10deg | confidence=91 | status=VALID | cycle_shift=0
```

## 3. Serial Commands

| คำสั่ง | ผลลัพธ์ |
|---|---|
| `c` | เริ่ม calibration (เก็บ ~200 samples แล้วหา median offset ของ raw dt) — **ต้องวางอุปกรณ์สมมาตรตามรูปด้านบนก่อนส่งคำสั่งนี้** |
| `p` | พิมพ์ parameters ปัจจุบัน (sound speed, spacing, offset, output mode) |
| `r` | ล้าง median-filter / cycle-slip history |
| `s` | สลับ CSV <-> human-readable |
| `t25` | ตั้งอุณหภูมิ 25 °C แล้วคำนวณความเร็วเสียงใหม่ |
| `d5.0` | ตั้ง receiver spacing เป็น 5.0 cm |

## 4. สมการหลัก

```
pulse_us          = fall_tick - rise_tick   (Timer1, 0.5 us/tick)
distance_cm       = pulse_us * c / 2                      (ระยะแบบ pulse-echo ปกติ)
raw_dt_us         = pulse2_us - pulse1_us
calibrated_dt_us  = raw_dt_us - calibration_offset_us      (+ cycle-slip correction)
path_diff_cm      = calibrated_dt_us * c                   (ไม่หาร 2 เพราะเทียบเส้นทางถึงตัวรับสองตัว)
max_dt_us         = receiver_spacing_cm / c                 (ขอบเขตทางฟิสิกส์)
angle_deg         = asin(path_diff_cm / receiver_spacing_cm) * 180/pi   (เฉพาะเมื่อ status == VALID)
```

`c = 0.0343 cm/us` ที่อุณหภูมิห้อง (ปรับได้ด้วยคำสั่ง `t<celsius>`)

## 5. ข้อจำกัดสำคัญ (อ่านก่อนเชื่อผลลัพธ์)

1. US-015 เป็น black-box — ECHO ที่เห็นคือผลหลัง comparator/threshold ภายในโมดูล ไม่ใช่ raw 40 kHz waveform
2. `raw_dt_us` **ไม่รับประกัน** ว่าเท่ากับส่วนต่างเวลาที่คลื่นมาถึงจริง เพราะแต่ละบอร์ดมี internal delay/threshold ไม่เท่ากัน — ต้อง calibrate (`c`) ก่อนเสมอ
3. Calibration ลบ static offset ได้ แต่ลบ dynamic jitter ไม่ได้ทั้งหมด
4. `cycle_shift != 0` แปลว่าเกิด cycle-slip correction (ค่ากระโดดเป็นทวีคูณของ 25 us) — เป็น heuristic ไม่ใช่การพิสูจน์
5. `angle_deg` ใช้สมมติฐาน far-field / plane-wave ถ้าวัตถุอยู่ใกล้มาก มุมนี้จะไม่แม่น
6. ผลลัพธ์ทั้งหมดควรเรียกว่า **pseudo-TDOA** ไม่ใช่ true TDOA จนกว่าจะเข้าถึง raw receiver signal ได้จริง (ดูหัวข้อ 27 ในสเปก)
7. ไม่ควรใช้ระบบนี้ในงาน safety-critical

## 6. Real-time 2D wave simulation

`simulation/index.html` เป็นหน้าเว็บ (self-contained, ไม่ต้องติดตั้งอะไร) ที่:

- ต่อกับ Arduino ผ่าน **Web Serial API** (Chrome/Edge เท่านั้น) ที่ 115200 baud
- อ่านบรรทัด CSV ทีละแถว แล้ววาดภาพ 2D: ตำแหน่ง T/R1/R2, คลื่นวงกลมที่ขยายตัวออกจาก T ไปกระทบวัตถุ (คำนวณตำแหน่งวัตถุจาก r1_cm และระยะ target->R2 ที่แปลงจาก r2_pulse_us) แล้วมีคลื่นสะท้อนกลับไปหา R1 และ R2 พร้อม timing สัมพัทธ์ตามข้อมูลจริง (สโลว์โมชันเพื่อให้ตามองเห็น)
- มีปุ่ม **Demo mode** สำหรับดูตัวอย่างการทำงานโดยไม่ต้องต่อ Arduino จริง
- **สะสมจุดสะท้อนทุกจุดที่ตรวจพบ** (ไม่ใช่แค่ ping ล่าสุด) เป็นแผนที่จุดสีชมพูบานเย็น (magenta point cloud) คล้าย
  scatter plot ของ SLAM map — จุดที่วัดได้ต่อเนื่องกันและอยู่ใกล้กัน (<15 cm) จะมีเส้นเชื่อมให้ดูเป็นขอบวัตถุ/กำแพงคร่าวๆ
  เอาเมาส์ชี้จุดใดก็ได้เพื่อดูระยะ/มุม/confidence ของจุดนั้น มีปุ่ม "Clear Map" และ "Export Map (CSV)"
  หมายเหตุ: เซนเซอร์ชุดนี้ไม่ได้หมุนสแกนแบบ lidar การจะได้แผนที่ห้องเต็มรูปแบบต้องเลื่อน/หมุนวัตถุหรือตัวเซนเซอร์เอง
  แล้วเก็บผลสะสมไว้ (เหมาะกับ Experiment 4 ในสเปก)

วิธีใช้:

1. อัปโหลดโค้ดลง Arduino Nano และปิด Serial Monitor ใน Arduino IDE ก่อน (พอร์ตใช้ได้ทีละโปรแกรม)
2. เปิด `simulation/index.html` ด้วย **Chrome หรือ Edge** (ดับเบิลคลิกเปิดไฟล์ได้เลย ไม่ต้องมี server)
3. กดปุ่ม "Connect Arduino" แล้วเลือกพอร์ต COM ของ Nano
4. ดูคลื่นวิ่งแบบ real-time ทุกครั้งที่ Arduino ยิงคลื่นออกไป

ถ้าต้องการดูตัวอย่างก่อนต่อฮาร์ดแวร์จริง ให้กด "Demo mode (no hardware)" แทน

---

## 7. จากต้นแบบ TDOA สู่การออกแบบ Ultrasonic Array เต็มรูปแบบ (Y-array + MIMO)

หัวข้อ 1-6 ด้านบนคือต้นแบบเริ่มต้น (1 TX + 2 RX, US-015/front-end แบบ discrete transistor) ต่อมาโปรเจกต์ขยายเป้าหมาย
เป็น **ใช้ ultrasonic array แทน LiDAR** สำหรับ obstacle avoidance ระยะใกล้ (เทรน NN โดยใช้กล้องเป็น ground truth)
หัวข้อนี้สรุปข้อค้นพบและการออกแบบที่ได้จากการสำรวจแนวทางต่างๆ

### 7.1 ทำไมตัวส่งหลายตัว + ตัวรับตัวเดียว (phased array) ใช้ไม่ได้

แนวคิดแรกที่พิจารณาคือใช้ตัวส่งหลายตัวรวมคลื่นเป็นลำแคบแล้วกวาดทิศทาง (transmit beam steering) แต่พบข้อจำกัดทาง
ฟิสิกส์ที่แก้ไม่ได้:

- ที่ 40kHz, c=343 m/s → ความยาวคลื่น **λ ≈ 8.575mm** → ต้องวางตัวส่งห่างกันไม่เกิน **λ/2 ≈ 4.3mm** ถึงจะไม่เกิด
  ลำคลื่นหลอก (grating lobe)
- ทรานสดิวเซอร์ TCT40-16 มีตัวถังจริง **16mm** — ใหญ่กว่าที่ต้องการเกือบ 4 เท่า และไม่มีทางวางให้ใกล้กว่านี้ได้
  เพราะเป็นขนาดจริงของอุปกรณ์ในอากาศ
- ทดสอบด้วยการจำลอง (`simulation/beamforming_compare.html`) ยืนยันว่าที่ระยะ 16mm ยิงพร้อมกันเกิดลำคลื่นแรง
  พร้อมกัน **3 ทิศ** (-32°, 0°, 32°) และถ้าพยายาม steer ไป 20° ด้วยการหน่วงเวลา จะยิ่งแย่ลงเป็น **4 ทิศ**
  (-47°, -11°, 20°, 61°)
- **ปัญหานี้แก้ด้วยซอฟต์แวร์ไม่ได้เลย** เพราะพลังงานเสียงกระจายผิดทิศไปแล้วตั้งแต่ในอากาศ ไม่ใช่ความผิดพลาดของ
  การประมวลผลสัญญาณ

สรุป: ตัวส่งหลายตัวยิงพร้อมกันเพื่อเล็งลำคลื่นไม่ใช่ทางที่ไปได้กับทรานสดิวเซอร์ขนาดนี้

### 7.2 ทางที่เลือกแทน: TDOA (วัดเวลา ไม่ใช่วัดเฟส)

แทนที่จะเล็งลำคลื่นตอนส่ง เปลี่ยนมายิงคลื่นกระจายกว้างครั้งเดียว แล้วใช้ **ตัวรับหลายตัว** ฟังพร้อมกัน คำนวณทิศทาง
จากผลต่างเวลาที่เสียงมาถึงแต่ละตัว (`sinθ = c·Δt/d`) สมการนี้มีคำตอบเดียวเสมอ (วัดเวลา ไม่ใช่เฟสที่วนซ้ำทุกคาบ)
จึง**ไม่มี grating lobe** — เป็นเหตุผลที่ต้นแบบในหัวข้อ 1-6 ใช้สถาปัตยกรรมนี้มาตั้งแต่แรก

กฎของ aperture ก็กลับด้านจาก phased array: ความละเอียดเชิงมุม `θ_res ≈ λ/D` → **ยิ่งตัวรับกระจายกว้าง (D ใหญ่)
ยิ่งแยกมุมได้ละเอียด** ตรงข้ามกับ phased array ที่ต้องการให้ชิดกัน

### 7.3 ขยายเพิ่มด้วย MIMO (coded TX หลายตัว)

ยิงตัวส่งหลายตัว**พร้อมกัน**โดยแต่ละตัวใช้ code ต่างกัน (แยกด้วย matched filter ฝั่งรับ) จะได้เส้นทางข้อมูล
(TX→วัตถุ→RX) แยกกันได้ = จำนวน TX × จำนวน RX (virtual array, ตำแหน่งเสมือน = ตำแหน่ง TXi + RXj) — ได้ข้อมูล
เพิ่มแบบ**ทวีคูณ**จากอุปกรณ์ที่เพิ่มแบบบวก และยังยิงครั้งเดียวจบเหมือนเดิม (ไม่ช้าลง เพราะยิงพร้อมกัน) ต่างจาก
การยิงตัวส่งทีละตัว (reciprocity ให้ข้อมูลเท่ากันแต่ช้ากว่า 6 เท่าและวงจรซับซ้อนกว่า จึงไม่คุ้ม)

### 7.4 ผังที่แนะนำ: Scaled Array — 3 TX + 9 RX (12 อุปกรณ์จริง, 27 เส้นทางเสมือน)

- **TX1-TX3**: กลุ่มสามเหลี่ยมเล็กกึ่งกลางแผง (รัศมี 14mm จากศูนย์กลาง — ห่างพอให้ตัวถัง 16mm ไม่ชนกัน)
- **RX1-RX9**: 3 แขนมุม 120° (แบบเดียวกับผัง VLA radio telescope เพื่อ sampling มุมสม่ำเสมอทุกทิศ) แขนละ 3 ตัว
  ที่ระยะ **40 / 80 / 140mm** (140mm คือตัวขยายใหม่จากเดิม 40/80mm)
- แต่ละแขนให้ทั้งข้อมูล azimuth (ซ้าย-ขวา) และ elevation (บน-ล่าง) พร้อมกัน
- Diminishing returns: ขยายรัศมี 40→60mm ได้ θ_res ดีขึ้น 2.05° แต่ขยาย 140→160mm ได้แค่ 0.22° (จึงหยุดที่ 140mm)
- Circuit BOM เต็มระบบ: TX driver (TC4427A) 3 ชุด, MCP6024 (quad op-amp, 2 RX/ชิป) 5 ชิป, วงจร VREF 2.5V 1 ชุด
  (ใช้ร่วมกันได้ทุกช่อง)

### 7.5 ข้อจำกัดของแพลตฟอร์มควบคุม (Nano / ESP32 / ESP32+ADS1115)

| แพลตฟอร์ม | RX สูงสุดที่ใส่ได้จริง | จับ raw chirp 40kHz ได้ไหม | MIMO coded TX |
|---|---|---|---|
| Arduino Nano | ≤6-7 (จาก 8 ขา A0-A7) | ไม่ได้ (ADC มัลติเพล็กซ์ช้าเกิน) → ใช้ envelope+threshold แทน | ไม่ไหว |
| ESP32 เดี่ยว | 8 (ADC1) | ได้ (DMA ~100-500kS/s) | ได้ 3 ตัวเต็มรูปแบบ |
| ESP32 + ADS1115 | 8 + 4 (I2C) | เฉพาะช่อง ESP32; ADS1115 ช้าเกิน (860 SPS) ใช้ได้แค่ envelope | ได้ 3 ตัว |

**สรุป**: ผัง 3TX+9RX เต็มรูปแบบต้องใช้ ESP32+ADS1115 แบบ hybrid (RX 8 ช่องแรกจับ raw waveform ผ่าน ESP32,
RX "far" 140mm ที่เหลือจับแค่ envelope ผ่าน ADS1115) — Nano ทำได้แค่ 1TX+6RX แบบ envelope เท่านั้น

### 7.6 เครื่องมือ visualization ทั้งหมด (self-contained, เปิดตรงจากไฟล์ได้)

| ไฟล์ | ใช้ทำอะไร |
|---|---|
| `simulation/index.html` | Real-time 2D wave + point-cloud map จากข้อมูล serial จริง (หัวข้อ 6) |
| `simulation/beamforming_compare.html` | เปรียบเทียบ interference pattern 2-TX ที่ระยะห่างต่างกัน (λ/2 vs 16mm vs steered) — ที่มาของข้อสรุปข้อ 7.1 |
| `simulation/sparse_array_layout.html` | ผัง L-shape sparse receiver บนโต๊ะ (สำหรับทดลองเก็บข้อมูล + กล้องเป็น ground truth) |
| `simulation/front_array_plate_layout.html` | ผังหน้าแผง Y-array รุ่นแรก (1 TX + 6 RX) พร้อม difference co-array |
| `simulation/mimo_virtual_array_layout.html` | สาธิต MIMO virtual array (3 TX + 4 RX ตัวอย่าง) เทียบกับผัง 1TX+6RX |
| `simulation/scaled_array_layout.html` | ผังสุดท้าย 3TX+9RX เต็มรูปแบบ + diminishing returns + เทียบ 3 แพลตฟอร์ม (7.4-7.5) |
| `diagnostics/r1_basic_test/r1_basic_test.ino` | สเก็ตช์ทดสอบเปล่า (`pulseIn()`) ใช้แยกว่าปัญหา R1 ค้างที่ 4.6cm เป็นที่ฮาร์ดแวร์ ไม่ใช่เฟิร์มแวร์ |

### 7.7 ข้อจำกัดที่ยังเหลืออยู่

**Cycle slip**: คลื่น 40kHz คาบ 25µs ถ้าวัดเวลาไม่แม่นพอ ระบบอาจสับสนว่าจับคลื่นลูกไหน (ค่ากระโดดเป็นก้อนละ ~25µs
— ปรากฏการณ์เดียวกับที่เจอจริงตอน calibrate ฮาร์ดแวร์ในหัวข้อ 2-3) ต่างจาก grating lobe ตรงที่**แก้ได้** ด้วย:

1. Chirp + Pulse Compression (แผนระยะยาว) — กวาดความถี่แทนโทนเดียว ทำให้วัดเวลาคมขึ้นมาก
2. วางตัวรับแบบ sparse/non-redundant — ความกำกวมของแต่ละคู่ตกคนละมุม ไม่ทับกัน
3. Neural Network + กล้องเป็น ground truth — เรียนรู้ล้างส่วนที่เหลือจากข้อมูลจริง

**ข้อจำกัดที่ต้องยอมรับ**: อัลตราโซนิกในอากาศไม่มีวันเทียบ LiDAR ได้ในเรื่องระยะไกล (สิบ-ร้อยเมตร) และความละเอียด
ระดับ mm — เป้าหมายที่สมจริงคือใช้แทนได้เฉพาะบริบท obstacle avoidance ระยะใกล้ (<5-10m) เท่านั้น
