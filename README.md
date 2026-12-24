# Learn-Japanese
React + TypeScript + Vite + Tailwind + Supabase (Phase 1 บางส่วน)

## ติดตั้ง
1. `npm install` แล้ว `npm run dev`
2. สร้างโปรเจกต์ Supabase แล้วรัน `supabase/migrations/001_init.sql` ตามด้วย `supabase/seed.sql` ใน SQL Editor
3. คัดลอก `.env.example` เป็น `.env` ใส่ Project URL และ anon key (ห้ามใช้ service_role key)
4. Supabase > Authentication > URL Configuration: ใส่ URL เว็บใน Site URL และ Redirect URLs

## Deploy (GitHub Pages)
Settings > Pages > Source: GitHub Actions และเพิ่ม Variables สองตัวตาม `.env.example` ที่ Settings > Secrets and variables > Actions แล้ว push ขึ้น main
