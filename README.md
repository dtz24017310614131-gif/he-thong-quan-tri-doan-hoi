# Hệ thống Quản trị Đoàn – Hội | TNUS

Bộ khung triển khai React + TypeScript + Vite + Supabase + Vercel.

## 1. Yêu cầu
- Node.js phiên bản LTS
- Tài khoản GitHub, Supabase, Vercel

## 2. Chạy trên máy
```bash
npm install
cp .env.example .env.local
# Điền URL và publishable/anon key của Supabase vào .env.local
npm run dev
```

## 3. Cấu hình cơ sở dữ liệu
1. Tạo Supabase project.
2. Mở SQL Editor.
3. Chạy toàn bộ `supabase/migrations/0001_initial_schema.sql`.
4. Tạo người dùng đầu tiên trong Authentication > Users.
5. Gán vai trò `super_admin` bằng SQL theo hướng dẫn bên dưới.

```sql
update public.profiles
set system_role = 'super_admin', is_active = true
where email = 'EMAIL_ADMIN_CUA_BAN';
```

Nếu hồ sơ chưa tự sinh, tạo profile sau khi người dùng đăng ký:
```sql
insert into public.profiles (id, email, full_name, system_role, is_active)
select id, email, coalesce(raw_user_meta_data->>'full_name','Quản trị viên'),
       'super_admin', true
from auth.users
where email = 'EMAIL_ADMIN_CUA_BAN'
on conflict (id) do update
set system_role = 'super_admin', is_active = true;
```

## 4. GitHub
Tạo repository Private, tải toàn bộ thư mục này lên. Không tải `.env.local` lên GitHub.

## 5. Vercel
Import repository từ GitHub, Framework Preset: Vite.
Thêm Environment Variables:
- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY`

Deploy.

## 6. Bảo mật quan trọng
- Chỉ dùng publishable/anon key ở frontend.
- Tuyệt đối không đưa `service_role` key vào frontend, GitHub hoặc biến `VITE_*`.
- Bật RLS cho mọi bảng nghiệp vụ.
- Phân quyền phải kiểm tra ở database, không chỉ ẩn nút trên giao diện.
- Trước khi nhập dữ liệu sinh viên thật, cần rà soát chính sách RLS và thử nghiệm bằng các tài khoản có vai trò khác nhau.
