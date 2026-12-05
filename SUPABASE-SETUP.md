# 接入 Supabase Auth

目标：用户名/密码由 Supabase 托管（真正的账号），密钥仍由前端解封档案并决定等级。

## 1. 建项目

1. 打开 https://supabase.com 注册（免费档够用），New project。
2. 项目建好后进 **Project Settings → API**，抄两个值：
   - `Project URL`（形如 `https://xxxx.supabase.co`）
   - `anon public` key

## 2. 关闭邮箱确认

**Authentication → Providers → Email**：把 *Confirm email* 关掉。
（我们用「用户名 → 合成邮箱」的方式登录，收不到确认邮件。）

## 3. 建表与策略

SQL Editor 里整段执行：

```sql
create table public.profiles (
  id uuid primary key references auth.users(id) on delete cascade,
  username text not null,
  display text,
  tier_max text not null default 'L1',
  created_at timestamptz not null default now()
);

-- 用户名不区分大小写唯一
create unique index profiles_username_uniq on public.profiles (lower(username));

alter table public.profiles enable row level security;

create policy "profiles are public readable" on public.profiles
  for select using (true);

create policy "insert own profile" on public.profiles
  for insert with check (auth.uid() = id);

create policy "update own profile" on public.profiles
  for update using (auth.uid() = id);

-- 表权限（必须单独授权，否则 REST 会报 42501 permission denied）
grant usage on schema public to anon, authenticated;
grant select on public.profiles to anon;
grant select, insert, update on public.profiles to authenticated;
```

> 新版项目给的是 `sb_publishable_...` 开头的 publishable key（不是 JWT），照样放在 `apikey` 头里用；`config.js` 已经按这个格式填好。

### 电报室（聊天）表

```sql
create table if not exists public.messages (
  id bigint generated always as identity primary key,
  user_id uuid not null references auth.users(id) on delete cascade,
  username text not null,
  body text not null check (char_length(body) between 1 and 400),
  created_at timestamptz not null default now()
);

alter table public.messages enable row level security;

create policy "messages readable" on public.messages
  for select using (true);

create policy "insert own message" on public.messages
  for insert with check (auth.uid() = user_id);

grant select on public.messages to anon;
grant select, insert on public.messages to authenticated;
```

策略写死 `auth.uid() = user_id`：**访客（anon）没有 insert 权限，客户端也拿不到可用 token，所以发不出消息**；读是全公开的。

### 编辑权限（可选，建议开）

档案编辑器只对 `can_edit = true` 的账号开放。在 SQL Editor 追加：

```sql
alter table public.profiles add column if not exists can_edit boolean not null default false;

-- 关键：删掉「自己改自己」的策略，否则用户能给自己提权
drop policy if exists "update own profile" on public.profiles;

-- 授权给站长
update public.profiles set can_edit = true where username = 'mulinov';
```

之后要授权别人，就在 Supabase **Table Editor → profiles** 里把那行的 `can_edit` 勾上（或再跑一条 update）。该列客户端只读不写，提权只能由后台完成。

## 4. 填配置

编辑站点根目录的 `config.js`：

```js
window.NK3_SUPABASE = {
  url: "https://xxxx.supabase.co",
  anonKey: "eyJhbGciOi......"
};
```

提交后推上去，页面加载即启用；留空则继续用本机注册。

## 5. 它怎么工作

- **注册**：先查 `profiles` 有没有同名（不区分大小写）→ 用 `用户名@nk3.local` 这个合成邮箱调 `/auth/v1/signup` → 拿到会话后插入 `profiles`（id = auth.uid）。
- **登录**：`/auth/v1/token?grant_type=password` 换 access_token → 读自己的 profile → 再用访问密钥试解密文包定等级。
- **唯一性**：由 `profiles_username_uniq` 这个唯一索引兜底，两人同时抢一个名字时，后到的插入会 409。

## 6. 注意

- `anon key` 是公开的、设计上就可进前端；真正的门是 RLS 策略。
- 合成邮箱不需要真实存在，但**同一个用户名注销后就再也拿不回**（Supabase 不允许重复邮箱注册）——要留后路，可以改成真实邮箱注册。
- 密钥体系没变：Supabase 管身份，`.gkarc` 仍只认密钥。
