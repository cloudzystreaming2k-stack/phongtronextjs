# 📚 Hướng dẫn Next.js — Từ Dự Án Demo Phòng Trọ

> Hướng dẫn này dựa hoàn toàn trên code thực tế của dự án tại `d:\demo-phong-tro-master`

---

## 1. 🏗️ Kiến Trúc Tổng Quan

```
Next.js 15 (App Router)
├── Frontend  → React Server/Client Components
├── Backend   → Route Handlers (API) trong thư mục /api
└── Database  → MongoDB qua Mongoose
```

**Stack công nghệ trong dự án:**
| Thành phần | Công nghệ |
|---|---|
| Framework | Next.js 15 + TypeScript |
| Database | MongoDB + Mongoose |
| Auth | NextAuth.js v4 |
| UI | Radix UI + TailwindCSS |
| Validation | Zod |
| Forms | React Hook Form |

---

## 2. 📁 Cấu Trúc Thư Mục

```
src/
├── app/                    ← App Router (cốt lõi của Next.js 15)
│   ├── layout.tsx          ← Layout gốc (bao toàn bộ app)
│   ├── page.tsx            ← Trang chủ (route: /)
│   ├── globals.css         ← CSS toàn cục
│   ├── (auth)/             ← Route Group: trang đăng nhập/đăng ký
│   ├── (dashboard)/        ← Route Group: trang quản lý (có layout riêng)
│   │   ├── layout.tsx      ← Layout cho dashboard (sidebar, header)
│   │   └── dashboard/      ← Trang dashboard (route: /dashboard)
│   ├── xem-phong/          ← Trang public xem phòng (route: /xem-phong)
│   └── api/                ← ⭐ API Backend (Route Handlers)
│       ├── phong/route.ts  ← GET/POST /api/phong
│       ├── auth/           ← NextAuth routes
│       └── ...             ← 20+ API routes khác
├── models/                 ← Mongoose Models (schema DB)
│   ├── Phong.ts
│   ├── ToaNha.ts
│   └── ...
├── components/             ← React Components tái sử dụng
│   ├── ui/                 ← shadcn/ui components
│   └── app-sidebar.tsx
├── lib/                    ← Utilities & helpers
│   ├── mongodb.ts          ← Kết nối DB
│   └── auth.ts             ← Cấu hình NextAuth
├── hooks/                  ← Custom React Hooks
├── types/                  ← TypeScript types
└── middleware.ts           ← Next.js Middleware (bảo vệ routes)
```

---

## 3. 🔑 Khái Niệm Cốt Lõi Next.js App Router

### 3.1 Layout — Bọc toàn bộ trang

File [layout.tsx](file:///d:/demo-phong-tro-master/src/app/layout.tsx) là **layout gốc**, chạy một lần bao toàn bộ app:

```tsx
// src/app/layout.tsx
export const metadata: Metadata = {
  title: "Hệ thống quản lý phòng trọ",  // ← SEO title
  description: "...",
};

export default function RootLayout({ children }) {
  return (
    <html lang="vi">
      <body className={`${geistSans.variable} antialiased`}>
        {children}       {/* ← Nội dung từng page render ở đây */}
        <Toaster />      {/* ← Component dùng chung cho mọi trang */}
      </body>
    </html>
  );
}
```

> **Quy tắc**: Mỗi thư mục có thể có `layout.tsx` riêng. Layout lồng nhau (nested).

### 3.2 Page — Một trang/màn hình

File [page.tsx](file:///d:/demo-phong-tro-master/src/app/page.tsx) = một route (URL):

```tsx
// src/app/page.tsx → URL: /
export default function Home() {
  return (
    <div>
      <h1>Hệ thống quản lý phòng trọ</h1>
      <Link href="/dang-nhap">Đăng nhập</Link>   {/* điều hướng client-side */}
      <Link href="/xem-phong">Xem phòng</Link>
    </div>
  );
}
```

### 3.3 Route Groups — Nhóm Routes (Không ảnh hưởng URL)

Dự án dùng `(auth)` và `(dashboard)` — dấu ngoặc `()` = route group:

```
app/
├── (auth)/dang-nhap/page.tsx   → URL: /dang-nhap  (không có /auth/ trong URL)
├── (dashboard)/dashboard/page.tsx → URL: /dashboard
```

**Dùng để:** Áp dụng layout khác nhau mà không thay đổi URL.

---

## 4. 🚀 Backend — API Route Handlers

Trong Next.js App Router, API được viết trong file `route.ts` bên trong thư mục `api/`.

### 4.1 Cấu trúc một API Route

```
app/api/phong/route.ts  →  URL: /api/phong
```

File [route.ts của phong](file:///d:/demo-phong-tro-master/src/app/api/phong/route.ts) — ví dụ đầy đủ:

```typescript
// src/app/api/phong/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { getServerSession } from 'next-auth';
import { authOptions } from '@/lib/auth';
import dbConnect from '@/lib/mongodb';
import Phong from '@/models/Phong';
import { z } from 'zod';

// ── 1. Validation Schema (Zod) ──────────────────────────────
const phongSchema = z.object({
  maPhong: z.string().min(1, 'Mã phòng là bắt buộc'),
  tang: z.number().min(0),
  giaThue: z.number().min(0),
  // ...
});

// ── 2. GET /api/phong ───────────────────────────────────────
export async function GET(request: NextRequest) {
  // Bước 1: Kiểm tra xác thực
  const session = await getServerSession(authOptions);
  if (!session) {
    return NextResponse.json({ message: 'Unauthorized' }, { status: 401 });
  }

  // Bước 2: Kết nối database
  await dbConnect();

  // Bước 3: Đọc query params từ URL
  const { searchParams } = new URL(request.url);
  const page = parseInt(searchParams.get('page') || '1');
  const search = searchParams.get('search') || '';

  // Bước 4: Query MongoDB
  const phongList = await Phong.find({ maPhong: { $regex: search } })
    .populate('toaNha', 'tenToaNha diaChi')  // join với collection ToaNha
    .sort({ maPhong: 1 })
    .skip((page - 1) * 10)
    .limit(10);

  // Bước 5: Trả về JSON
  return NextResponse.json({ success: true, data: phongList });
}

// ── 3. POST /api/phong ──────────────────────────────────────
export async function POST(request: NextRequest) {
  const session = await getServerSession(authOptions);
  if (!session) {
    return NextResponse.json({ message: 'Unauthorized' }, { status: 401 });
  }

  const body = await request.json();          // đọc body
  const validatedData = phongSchema.parse(body); // validate bằng Zod

  await dbConnect();

  const newPhong = new Phong(validatedData);
  await newPhong.save();

  return NextResponse.json(
    { success: true, data: newPhong, message: 'Tạo phòng thành công' },
    { status: 201 }
  );
}
```

### 4.2 Các HTTP Method được hỗ trợ

| Export function | HTTP Method | Mục đích |
|---|---|---|
| `GET` | GET | Lấy dữ liệu |
| `POST` | POST | Tạo mới |
| `PUT` | PUT | Cập nhật toàn bộ |
| `PATCH` | PATCH | Cập nhật một phần |
| `DELETE` | DELETE | Xóa |

### 4.3 Dynamic Routes

```
app/api/phong/[id]/route.ts  →  /api/phong/abc123
```

```typescript
// app/api/phong/[id]/route.ts
export async function GET(
  request: NextRequest,
  { params }: { params: Promise<{ id: string }> }
) {
  const { id } = await params;  // lấy id từ URL
  const phong = await Phong.findById(id);
  return NextResponse.json({ data: phong });
}
```

---

## 5. 🗄️ Database — Mongoose Models

### 5.1 Tạo một Model

File [Phong.ts](file:///d:/demo-phong-tro-master/src/models/Phong.ts):

```typescript
// src/models/Phong.ts
import mongoose, { Schema, Document } from 'mongoose';

// 1. Định nghĩa TypeScript Interface
export interface IPhong extends Document {
  maPhong: string;
  toaNha: mongoose.Types.ObjectId;  // ← tham chiếu sang collection khác
  tang: number;
  giaThue: number;
  trangThai: 'trong' | 'daDat' | 'dangThue' | 'baoTri';  // ← enum
}

// 2. Định nghĩa Schema (cấu trúc document)
const PhongSchema = new Schema<IPhong>({
  maPhong: {
    type: String,
    required: [true, 'Mã phòng là bắt buộc'],
    unique: true,
    uppercase: true,
  },
  toaNha: {
    type: Schema.Types.ObjectId,
    ref: 'ToaNha',  // ← tên collection để populate
    required: true,
  },
  trangThai: {
    type: String,
    enum: ['trong', 'daDat', 'dangThue', 'baoTri'],
    default: 'trong',
  },
}, {
  timestamps: { createdAt: 'ngayTao', updatedAt: 'ngayCapNhat' }  // tự động
});

// 3. Index để tăng tốc query
PhongSchema.index({ toaNha: 1 });
PhongSchema.index({ trangThai: 1 });

// 4. Export (pattern tránh tạo model nhiều lần khi hot-reload)
export default mongoose.models.Phong || mongoose.model<IPhong>('Phong', PhongSchema);
```

### 5.2 Kết nối Database

File [mongodb.ts](file:///d:/demo-phong-tro-master/src/lib/mongodb.ts) dùng pattern **singleton cached connection**:

```typescript
// src/lib/mongodb.ts
let cached = global.mongoose;  // cache ở global để tránh kết nối lại khi hot-reload

async function dbConnect() {
  if (cached.conn) return cached.conn;  // đã có → dùng lại

  cached.promise = mongoose.connect(MONGODB_URI, { bufferCommands: false });
  cached.conn = await cached.promise;

  return cached.conn;
}
```

> **Quan trọng**: Luôn gọi `await dbConnect()` trước khi query DB trong mỗi API route.

---

## 6. 🔐 Authentication — NextAuth.js

### 6.1 Cấu hình

```typescript
// src/lib/auth.ts
export const authOptions: NextAuthOptions = {
  providers: [
    CredentialsProvider({
      credentials: { email: {}, password: {} },
      async authorize(credentials) {
        const user = await NguoiDung.findOne({ email: credentials.email });
        const isValid = await bcryptjs.compare(credentials.password, user.matKhau);
        if (isValid) return user;
        return null;
      }
    })
  ],
  session: { strategy: 'jwt' },
};
```

### 6.2 Bảo vệ API Route

```typescript
// Trong bất kỳ route.ts nào
const session = await getServerSession(authOptions);
if (!session) {
  return NextResponse.json({ message: 'Unauthorized' }, { status: 401 });
}
```

### 6.3 Middleware — Bảo vệ tất cả routes dashboard

File [middleware.ts](file:///d:/demo-phong-tro-master/src/middleware.ts):

```typescript
// src/middleware.ts — chạy TRƯỚC khi render page/API
export default withAuth(
  function middleware(req) {
    return NextResponse.next();
  },
  {
    callbacks: {
      authorized: ({ token, req }) => {
        if (req.nextUrl.pathname.startsWith('/dashboard')) {
          return !!token;  // phải có token mới được vào /dashboard
        }
        return true;       // các route khác: ai cũng vào được
      },
    },
  }
);

export const config = {
  matcher: ['/dashboard/:path*', '/api/:path*']  // áp dụng cho các path này
};
```

---

## 7. 🖥️ Frontend — Gọi API và Hiển Thị Data

### 7.1 Server Component — Fetch trực tiếp (không cần useState)

```tsx
// app/dashboard/page.tsx (Server Component - mặc định)
async function DashboardPage() {
  // Fetch data ở server → không cần useEffect
  const res = await fetch('http://localhost:3000/api/phong');
  const { data } = await res.json();

  return (
    <div>
      {data.map(phong => <PhongCard key={phong._id} phong={phong} />)}
    </div>
  );
}
```

### 7.2 Client Component — Dùng useState + useEffect

```tsx
// Thêm 'use client' ở đầu file khi cần interactivity
'use client';

import { useState, useEffect } from 'react';

function PhongList() {
  const [phongs, setPhongs] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    fetch('/api/phong?page=1')
      .then(res => res.json())
      .then(data => setPhongs(data.data))
      .finally(() => setLoading(false));
  }, []);

  if (loading) return <div>Đang tải...</div>;

  return (
    <div>
      {phongs.map(p => <div key={p._id}>{p.maPhong}</div>)}
    </div>
  );
}
```

### 7.3 Form + POST API

```tsx
'use client';
import { useState } from 'react';

function TaoPhongForm() {
  const [form, setForm] = useState({ maPhong: '', giaThue: 0 });

  async function handleSubmit(e) {
    e.preventDefault();

    const res = await fetch('/api/phong', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(form),
    });

    const result = await res.json();
    if (result.success) alert('Tạo phòng thành công!');
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        value={form.maPhong}
        onChange={e => setForm(f => ({ ...f, maPhong: e.target.value }))}
        placeholder="Mã phòng"
      />
      <button type="submit">Tạo phòng</button>
    </form>
  );
}
```

---

## 8. 🔄 Luồng Hoạt Động Đầy Đủ

```mermaid
sequenceDiagram
    participant User as 🧑 User (Trình duyệt)
    participant MW as ⚡ Middleware
    participant Page as 📄 Page Component
    participant API as 🚀 API Route
    participant DB as 🗄️ MongoDB

    User->>MW: GET /dashboard/phong
    MW->>MW: Kiểm tra JWT token
    alt Chưa đăng nhập
        MW-->>User: Redirect → /dang-nhap
    else Đã đăng nhập
        MW->>Page: Cho phép tiếp tục
        Page->>API: fetch('/api/phong?page=1')
        API->>API: getServerSession() - kiểm tra auth
        API->>DB: Phong.find({}).populate('toaNha')
        DB-->>API: Danh sách phòng
        API-->>Page: JSON { success, data, pagination }
        Page-->>User: Render danh sách phòng
    end
```

---

## 9. 📋 Tổng Hợp Các Pattern Quan Trọng

| Pattern | File ví dụ | Mục đích |
|---|---|---|
| **Route Handler** | [api/phong/route.ts](file:///d:/demo-phong-tro-master/src/app/api/phong/route.ts) | API endpoint |
| **Mongoose Model** | [models/Phong.ts](file:///d:/demo-phong-tro-master/src/models/Phong.ts) | Schema DB |
| **DB Connection** | [lib/mongodb.ts](file:///d:/demo-phong-tro-master/src/lib/mongodb.ts) | Singleton kết nối |
| **Auth Guard** | [middleware.ts](file:///d:/demo-phong-tro-master/src/middleware.ts) | Bảo vệ routes |
| **Root Layout** | [app/layout.tsx](file:///d:/demo-phong-tro-master/src/app/layout.tsx) | Bọc toàn app |
| **Page Component** | [app/page.tsx](file:///d:/demo-phong-tro-master/src/app/page.tsx) | Trang cụ thể |
| **Zod Validation** | [api/phong/route.ts#L11](file:///d:/demo-phong-tro-master/src/app/api/phong/route.ts#L11-L22) | Validate input |

---

## 10. 🛠️ Câu Lệnh Phổ Biến

```bash
npm run dev       # Chạy development server (http://localhost:3000)
npm run build     # Build production
npm run start     # Chạy production server
npm run lint      # Kiểm tra lỗi code
```

---

> 💡 **Mẹo**: Trong dự án này có **21 API routes** và **10 Mongoose models** — đây là ví dụ thực tế về một ứng dụng quản lý đầy đủ chức năng CRUD với Next.js.
