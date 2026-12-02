# ModifyCar3D สำหรับ iOS (Capacitor)

## สำหรับคนใช้คอมวินโดว์ (ไม่มี Mac)

ทำได้ 2 ขั้น คือให้ GitHub สร้างไฟล์ .ipa แล้วติดตั้งลง iPhone ด้วย Sideloadly

1. สร้างที่เก็บใหม่บน GitHub แบบ Private ชื่อเช่น `ModifyCar3D-ios`
2. อัปโหลดไฟล์ทั้งหมดในโฟลเดอร์นี้ขึ้นไป (รวมโฟลเดอร์ `.github` ด้วย)
3. ไปที่แท็บ Actions ของที่เก็บ เลือก **Build iOS IPA** แล้วกด Run workflow
4. รอประมาณ 10-20 นาที เมื่อเสร็จให้เปิดรายการ run นั้น แล้วดาวน์โหลด artifact ชื่อ `ModifyCar3D-ipa` จะได้ไฟล์ `ModifyCar3D.ipa`
5. ติดตั้งลง iPhone ด้วย Sideloadly (sideloadly.io) บน Windows
   - ติดตั้ง iTunes และ iCloud จากเว็บ Apple (ไม่ใช่จาก Microsoft Store) ก่อน
   - เสียบ iPhone แล้วลาก `ModifyCar3D.ipa` ใส่โปรแกรม ใส่ Apple ID ของคุณ แล้วกด Start
   - ไปที่ตั้งค่า iPhone → ทั่วไป → การจัดการอุปกรณ์ แล้วเชื่อถือโปรไฟล์ของคุณ
   - Apple ID ฟรีจะหมดอายุทุก 7 วัน ต้องติดตั้งใหม่ด้วย Sideloadly

ข้อควรรู้: ยังไม่ได้ทดสอบ workflow นี้จริง ถ้า build ไม่ผ่าน ให้ส่งข้อความใน log มาให้ผมดู

## สำหรับคนที่มี Mac


โฟลเดอร์นี้ห่อ `www/index.html` ให้เป็นแอป iOS ต้องทำบน Mac ที่ลง Xcode แล้ว

## ขั้นตอน (ทำบน Mac)

1. ติดตั้ง Node.js LTS จาก nodejs.org
2. เปิด Terminal ในโฟลเดอร์นี้ แล้วรัน
   ```
   npm install
   npx cap add ios
   npx cap sync ios
   npx cap open ios
   ```
   `cap add ios` จะสร้างโฟลเดอร์ `ios/` พร้อมโปรเจกต์ Xcode ให้
3. ใน Xcode เลือกโปรเจกต์ `App` แล้วไปที่ tab **Signing & Capabilities**
   - ติ๊ก Automatically manage signing
   - เลือก Team เป็น Apple ID ของคุณ
   - Bundle Identifier คือ `com.ohmmongkhon.modifycar3d` (ถ้าชนกับของคนอื่นให้เปลี่ยน)
4. ที่ tab **General** ตรงหัวข้อ Deployment Info ติ๊ก iPhone และตั้ง Supported Orientations ให้มี Landscape Left และ Landscape Right
5. เสียบ iPhone แล้วเลือกเครื่องในแถบด้านบน กด ▶ Run
   - ครั้งแรกไปที่ตั้งค่า iPhone → ทั่วไป → การจัดการอุปกรณ์ แล้วเชื่อถือโปรไฟล์ของคุณ

## เมื่อแก้ไฟล์ HTML

เปลี่ยน `www/index.html` แล้วรัน `npx cap sync ios` และกด Run ใหม่

## หมายเหตุ

- Apple ID ฟรี แอปจะหมดอายุหลัง 7 วัน ต้อง Run ใหม่
- ถ้าจะส่งลง TestFlight หรือ App Store ต้องมี Apple Developer Program ($99 ต่อปี)
- ฟีเจอร์ "บันทึกลงไฟล์" ใน iOS ยังใช้เมนูแชร์ของเว็บอยู่ ถ้าต้องการให้บันทึกลงแอปไฟล์ได้ตรงๆ ควรเพิ่มปลั๊กอิน @capacitor/filesystem ทีหลัง
- ยังไม่ได้ทดสอบบน iOS จริง