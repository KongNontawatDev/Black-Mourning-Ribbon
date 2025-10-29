# 🖤 Black Mourning Ribbon / ริบบิ้นไว้อาลัย

ชุดริบบิ้นสีดำไว้อาลัยสำหรับติดบนเว็บไซต์ 4 ตำแหน่ง พร้อมใช้งานทันที! by นักเดฟ - NakDev Studio

---

## 📍 ตำแหน่งที่มีให้

### 1. มุมบนขวา (Top Right)
![Top Right](https://github.com/KongNontawatDev/Black-Mourning-Ribbon/blob/2150640c0e623c7fbcca07024287b597f7999a84/ribbon_top_right.png)

### 2. มุมบนซ้าย (Top Left)
![Top Left](https://github.com/KongNontawatDev/Black-Mourning-Ribbon/blob/2150640c0e623c7fbcca07024287b597f7999a84/ribbon_top_left.png)

### 3. มุมล่างขวา (Bottom Right)
![Bottom Right](https://github.com/KongNontawatDev/Black-Mourning-Ribbon/blob/2150640c0e623c7fbcca07024287b597f7999a84/ribbon_bottom_right.png)

### 4. มุมล่างซ้าย (Bottom Left)
![Bottom Left](https://github.com/KongNontawatDev/Black-Mourning-Ribbon/blob/2150640c0e623c7fbcca07024287b597f7999a84/ribbon_bottom_left.png)

---

## 🚀 วิธีใช้งาน

### วิธีที่ 1: ติดมุมบนขวา (Top Right)

**เพียงแค่คัดลอกโค้ดด้านล่างไปวางในแท็ก `<body>` ของคุณ:**

```html
<img src="https://github.com/KongNontawatDev/Black-Mourning-Ribbon/blob/2150640c0e623c7fbcca07024287b597f7999a84/ribbon_top_right.png?raw=true" 
     alt="Black mourning ribbon for websites, top right corner, ริบบิ้นไว้ทุกข์สีดำ มุมบนขวา สำหรับแสดงความอาลัยบนเว็บไซต์" 
     style="position:fixed; top:0; right:0; width:80px; opacity:0.9; z-index:9999; pointer-events:none;">
```

---

### วิธีที่ 2: ติดมุมบนซ้าย (Top Left)

```html
<img src="https://github.com/KongNontawatDev/Black-Mourning-Ribbon/blob/2150640c0e623c7fbcca07024287b597f7999a84/ribbon_top_left.png?raw=true" 
     alt="Black mourning ribbon for websites, top left corner, ริบบิ้นไว้ทุกข์สีดำ มุมบนซ้าย สำหรับแสดงความอาลัยบนเว็บไซต์" 
     style="position:fixed; top:0; left:0; width:80px; opacity:0.9; z-index:9999; pointer-events:none;">
```

---

### วิธีที่ 3: ติดมุมล่างขวา (Bottom Right)

```html
<img src="https://github.com/KongNontawatDev/Black-Mourning-Ribbon/blob/2150640c0e623c7fbcca07024287b597f7999a84/ribbon_bottom_right.png?raw=true" 
     alt="Black mourning ribbon for websites, bottom right corner, ริบบิ้นไว้ทุกข์สีดำ มุมล่างขวา สำหรับแสดงความอาลัยบนเว็บไซต์" 
     style="position:fixed; bottom:0; right:0; width:80px; opacity:0.9; z-index:9999; pointer-events:none;">
```

---

### วิธีที่ 4: ติดมุมล่างซ้าย (Bottom Left)

```html
<img src="https://github.com/KongNontawatDev/Black-Mourning-Ribbon/blob/2150640c0e623c7fbcca07024287b597f7999a84/ribbon_bottom_left.png?raw=true" 
     alt="Black mourning ribbon for websites, bottom left corner, ริบบิ้นไว้ทุกข์สีดำ มุมล่างซ้าย สำหรับแสดงความอาลัยบนเว็บไซต์" 
     style="position:fixed; bottom:0; left:0; width:80px; opacity:0.9; z-index:9999; pointer-events:none;">
```

---

## 📝 ตัวอย่างการใช้งาน

```html
<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>เว็บไซต์ของฉัน</title>
</head>
<body>
    
    <!-- ริบบิ้นไว้อาลัย มุมบนขวา -->
    <img src="/ribbon/ribbon_top_right.png" 
         alt="Black Ribbon" 
         style="position:fixed; top:0; right:0; width:80px; opacity:0.9; z-index:9999; pointer-events:none;">
    
    <!-- เนื้อหาของเว็บไซต์ -->
    <div id="app">
        <!-- Your content here -->
    </div>

    <script src="your-script.js"></script>
</body>
</html>
```

---

## ⚙️ การปรับแต่ง (Customization)

### เปลี่ยนขนาดริบบิ้น

ปรับค่า `width` ตามต้องการ:
```html
<!-- ขนาดเล็ก -->
style="... width:60px; ..."

<!-- ขนาดกลาง (แนะนำ) -->
style="... width:80px; ..."

<!-- ขนาดใหญ่ -->
style="... width:100px; ..."
```

### เปลี่ยนความโปร่งใส

ปรับค่า `opacity` (0.0 - 1.0):
```html
<!-- โปร่งใสมาก -->
style="... opacity:0.5; ..."

<!-- โปร่งใสปานกลาง (แนะนำ) -->
style="... opacity:0.9; ..."

<!-- ทึบเต็มที่ -->
style="... opacity:1.0; ..."
```

### เปลี่ยนตำแหน่ง

ปรับค่า `top`, `bottom`, `left`, `right`:
```html
<!-- เลื่อนลงจากบน 10px -->
style="... top:10px; right:0; ..."

<!-- เลื่อนไปทางซ้าย 10px -->
style="... top:0; right:10px; ..."
```

---

## 🎨 คุณสมบัติ

- ✅ ไม่บังเนื้อหา (pointer-events:none)
- ✅ ลอยอยู่บนสุดตลอดเวลา (z-index:9999)
- ✅ Responsive ทุกขนาดหน้าจอ
- ✅ น้ำหนักไฟล์เบา
- ✅ ไม่ส่งผลต่อ SEO
- ✅ ใช้งานได้ทุก Browser

---

## 📦 โครงสร้างไฟล์

```
public/
└── ribbon/
    ├── ribbon_top_right.png      (มุมบนขวา)
    ├── ribbon_top_left.png       (มุมบนซ้าย)
    ├── ribbon_bottom_right.png   (มุมล่างขวา)
    └── ribbon_bottom_left.png    (มุมล่างซ้าย)
```

---

## 👤 Made with ❤️

**Developer:** นักเดฟ - NakDev StudioKongNontawat  
**Tiktok:** [https://www.tiktok.com/@nakdev_studio](https://www.tiktok.com/@nakdev_studio)  
ผมมีเทคนิคเจ๋งๆอีกเพียบเลย กดติดตาม Tiktok ไว้นะครับ😊

---


---

## ⚠️ หมายเหตุ

- ริบบิ้นจะแสดงผลอย่างถูกต้องเฉพาะเมื่อไฟล์รูปภาพถูกวางไว้ที่ path ที่ถูกต้อง
- รองรับ PNG และ GIF
- แนะนำให้ใช้กับเว็บไซต์ที่มีธีมสีสว่างเพื่อให้เห็นริบบิ้นได้ชัดเจน



