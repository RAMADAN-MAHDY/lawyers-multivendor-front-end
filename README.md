# منصة محاماة متعددة المكاتب (SaaS) | Lawyers Multivendor SaaS Platform

منصة SaaS متعددة المستأجرين (Multi-tenant) تخدم مكاتب المحاماة والمحامين المستقلين: كل مكتب يعمل في مساحة معزولة خاصة به، بينما يشرف مدير المنصة على النظام كله.

A multi-tenant SaaS platform for law firms and independent lawyers: each firm works in its own isolated tenant workspace, while a Super Admin oversees the whole platform.

---

## المشكلة والحل بالأرقام | Problem & Solution in Numbers

**المشكلة:** مكاتب المحاماة تدير القضايا والموظفين والحضور والفواتير في ملفات متفرقة، ولا يوجد نظام واحد يجمعها مع عزل بيانات كل مكتب عن الآخر.

**الحل:** منصة واحدة بثلاثة مستويات:

- **مدير المنصة (Super Admin):** إدارة كل المكاتب المشتركة، خطط الاشتراك ودورات الفوترة، وتقارير على مستوى النظام.
- **المكتب / المحامي (Tenant):** إدارة القضايا والمستندات، الموظفين وأدوارهم، الحضور اليومي، وتقارير مهنية، مع لوحة تحكم خاصة بكل مكتب.
- **عزل كامل بين المستأجرين:** بيانات كل مكتب مستقلة تمامًا عن غيره.

**Problem:** law firms manage cases, staff, attendance and billing across scattered files, with no single system that also isolates each firm's data.

**Solution:** one platform with three levels: a Super Admin managing all tenant firms, subscription plans and system-wide reports; firm workspaces for case and document management, staff roles, daily attendance and professional reports; and complete tenant data isolation.

---

## التقنيات | Tech Stack

- **Next.js (App Router) + React + TypeScript**
- **Tailwind CSS** styling
- Tenant-aware routing: `(tenant)` route groups
- Backend API in a separate private repository

## التشغيل محليًا | Run Locally

```bash
npm install
npm run dev
```

---

> هذا المستودع هو الواجهة الأمامية للمنصة. الخادم الخلفي خاص (Private).
> This repository holds the platform front-end. The backend is private.
