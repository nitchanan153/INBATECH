# ทะเบียน SOP องค์กร

โฟลเดอร์นี้มีไฟล์ HTML สำหรับนำเข้า GitHub

## Push ไปยัง repository ที่มีอยู่

เปิด Terminal ในโฟลเดอร์นี้ แล้วรัน:

```powershell
git init
git add "ทะเบียน SOP องค์กร.html"
git commit -m "Add SOP register"
git branch -M main
git remote add origin <URL ของ GitHub repository>
git push -u origin main
```

แทน `<URL ของ GitHub repository>` ด้วย URL ของ repo เช่น `https://github.com/ชื่อผู้ใช้/ชื่อ-repo.git`

ถ้า repository มี commit อยู่แล้ว ให้ clone repository ลงมาก่อน แล้วคัดลอกไฟล์ HTML นี้เข้าไป จากนั้นใช้ `git add`, `git commit` และ `git push` ตามปกติ
