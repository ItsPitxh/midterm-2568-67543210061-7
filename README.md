# Student Management System - Layered Architecture

## 📋 Project Information
- **Student Name:** นาย พิชฌ์ สินธรสวัสดิ์
- **Student ID:** 6754310061-7
- **Course:** ENGSE207 Software Architecture

## 🏗️ Architecture Style
Layered Architecture (3-tier)

## 📂 Project Structure


## 🎯 Refactoring Summary

### ปัญหาของ Monolithic (เดิม):
- [ระบุปัญหา 3-5 ข้อ]

### วิธีแก้ไขด้วย Layered Architecture:
- [อธิบายวิธีแก้แต่ละปัญหา]

### ประโยชน์ที่ได้รับ:
- [ระบุประโยชน์ 3-5 ข้อ]

## 🚀 How to Run

\`\`\`bash
# 1. Clone repository
git clone [your-repo-url]

# 2. Install dependencies
npm install

# 3. Run server
npm start

# 4. Test API
# Open browser: http://localhost:3000
\`\`\`

## 📝 API Endpoints
[ระบุ API endpoints ทั้งหมด]# Student Management System - Layered Architecture

## 📋 Project Information
- **Student Name:** นาย พิชฌ์ สินธรสวัสดิ์
- **Student ID:** 6754310061-7
- **Course:** ENGSE207 Software Architecture

## 🏗️ Architecture Style
Layered Architecture (3-tier)

## 📂 Project Structure
layered-student/
├── public/
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   ├── api.js
│   │   └── app.js
│   └── index.html
├── src/
│   ├── business/                  # Layer 2: Business Logic
│   │   ├── services/
│   │   │   └── studentService.js  # Business logic & rules
│   │   └── validators/
│   │       └── studentValidator.js # Validation logic
│   ├── data/                      # Layer 3: Data Access
│   │   ├── database/
│   │   │   └── connection.js      # Database connection
│   │   └── repositories/
│   │       └── studentRepository.js # Database operations
│   └── presentation/              # Layer 1: Presentation
│       ├── controllers/
│       │   └── studentControllers.js # Handle HTTP requests/responses
│       └── middlewares/
│           └── errorHandler.js     # Error handling middleware
├── node_modules/
├── package-lock.json
├── package.json
├── server.js                      # Entry point
└── students.db                    # SQLite database

## 🎯 Refactoring Summary

### ปัญหาของ Monolithic (เดิม):
- 1. ความซับซ้อนที่ยากเกินควบคุม (High Complexity)
- 2. ขยายระบบได้ยาก (Scalability Issues)
- 3. ขาดความยืดหยุ่นด้านเทคโนโลยี (Technology Stack Barrier)
- 4. ความเสี่ยงในการล่มทั้งระบบ (Single Point of Failure)
- 5. การ Deployment ที่ล่าช้า (Slow Deployment Cycle)

### วิธีแก้ไขด้วย Layered Architecture:
- 1. แก้ปัญหาความซับซ้อนด้วย "การแบ่งชั้นความรับผิดชอบ"
- 2. แก้ปัญหาความเสี่ยง (Failure) ด้วย "การแยก Logic"
- 3. แก้ปัญหาการขยายระบบด้วย "Scalability เฉพาะส่วน (Logical)"
- 4. แก้ปัญหาความยืดหยุ่นด้วย "การเปลี่ยน Component ได้ง่ายขึ้น"
- 5. แก้ปัญหาการทำงานเป็นทีม (Parallel Development)

### ประโยชน์ที่ได้รับ:
- 1. Maintainability: แก้ไขโค้ดได้ง่ายและเร็วขึ้น เพราะโค้ดถูกจัดกลุ่มตามหน้าที่อย่างชัดเจน

- 2. Reusability: นำ Logic ในแต่ละชั้นไปใช้ซ้ำกับโปรเจกต์อื่นได้ เช่น ใช้ Logic  ชุดเดิมแต่เปลี่ยนหน้ากาก (UI) ใหม่

- 3. Testability: ทดสอบระบบได้แม่นยำขึ้น เพราะสามารถเขียน Unit Test แยกเฉพาะส่วน (เช่น ทดสอบ Logic โดยไม่พึ่งพา Database)

- 4. Security: เพิ่มความปลอดภัย โดยการซ่อน Database ไว้หลัง Layer อื่นๆ ทำให้ User เข้าถึงข้อมูลผ่านช่องทางที่กำหนดเท่านั้น

- 5. Team Independence: ทีมพัฒนาทำงานขนานกันได้ง่ายขึ้น (เช่น ทีม UI ทำงานไปพร้อมกับทีม Database)

## 🚀 How to Run

\`\`\`bash
# 1. Clone repository
git clone https://github.com/ItsPitxh/midterm-2568-67543210061-7.git

# 2. Install dependencies
npm install

# 3. Run server
npm start

# 4. Test API
# Open browser: http://localhost:3000
\`\`\`

## 📝 API Endpoints
[ระบุ API endpoints ทั้งหมด]