---
name: stage5_frontend
description: 阶段5 - 前端开发。基于UI Spec和API文档生成React前端代码。
---

# Stage 5：前端开发（Frontend Development）

## 负责人

**Frontend Agent**

## 输入

- `ui_spec.json`（阶段3输出）
- `api_spec.md`（阶段2输出）
- `backend/`（阶段4输出）

## 输出

- `frontend/` — 完整 React 前端项目代码

## 技术栈

| 技术 | 版本 | 用途 |
|------|------|------|
| React | 18.x | UI 框架 |
| TypeScript | 5.x | 类型系统 |
| Tailwind CSS | 3.x | 样式 |
| React Router | 6.x | 路由 |
| Zustand | 4.x | 状态管理 |
| Vite | 5.x | 构建工具 |
| Axios | 1.x | HTTP 客户端 |

## 开发流程

### 5.1 项目初始化

```bash
npm create vite@latest frontend -- --template react-ts
cd frontend
npm install
npm install tailwindcss postcss autoprefixer
npx tailwindcss init -p
npm install react-router-dom zustand axios
npm install -D @types/node
```

### 5.2 Tailwind 配置

```javascript
// tailwind.config.js
export default {
  content: ['./index.html', './src/**/*.{js,ts,jsx,tsx}'],
  theme: {
    extend: {
      colors: {
        primary: '#3B82F6',
        secondary: '#6366F1',
        // 从 ui_spec.design_system.colors 映射
      },
    },
  },
};
```

### 5.3 基于 UI Spec 生成代码

#### 基础 UI 组件

```tsx
// components/ui/Button.tsx
import React from 'react';
import { cn } from '@/lib/utils';

interface ButtonProps {
  label: string;
  variant?: 'primary' | 'secondary' | 'outline' | 'ghost' | 'danger';
  size?: 'small' | 'medium' | 'large';
  disabled?: boolean;
  loading?: boolean;
  onClick?: () => void;
  className?: string;
}

const variantClasses = {
  primary: 'bg-blue-600 text-white hover:bg-blue-700',
  secondary: 'bg-gray-100 text-gray-900 hover:bg-gray-200',
  outline: 'border border-gray-300 bg-white hover:bg-gray-50',
  ghost: 'text-gray-700 hover:bg-gray-100',
  danger: 'bg-red-600 text-white hover:bg-red-700',
};

export const Button: React.FC<ButtonProps> = ({
  label,
  variant = 'primary',
  size = 'medium',
  disabled = false,
  loading = false,
  onClick,
  className,
}) => {
  const sizeClasses = {
    small: 'px-3 py-1.5 text-sm',
    medium: 'px-4 py-2 text-base',
    large: 'px-6 py-3 text-lg',
  };

  return (
    <button
      className={cn(
        'rounded-lg font-medium transition-colors',
        variantClasses[variant],
        sizeClasses[size],
        (disabled || loading) && 'opacity-50 cursor-not-allowed',
        className
      )}
      disabled={disabled || loading}
      onClick={onClick}
    >
      {loading ? 'Loading...' : label}
    </button>
  );
};
```

#### 页面组件

```tsx
// pages/HomePage.tsx
import React, { useEffect, useState } from 'react';
import { MainLayout } from '@/components/layout/MainLayout';
import { ArticleCard } from '@/components/ui/ArticleCard';
import { Button } from '@/components/ui/Button';
import { Input } from '@/components/ui/Input';
import { Pagination } from '@/components/ui/Pagination';
import { api } from '@/lib/api';

interface Article {
  id: string;
  title: string;
  excerpt: string;
  author: string;
  created_at: string;
}

export const HomePage: React.FC = () => {
  const [articles, setArticles] = useState<Article[]>([]);
  const [loading, setLoading] = useState(true);
  const [page, setPage] = useState(1);

  useEffect(() => {
    fetchArticles();
  }, [page]);

  const fetchArticles = async () => {
    try {
      setLoading(true);
      const response = await api.get('/notes', { params: { page, page_size: 10 } });
      setArticles(response.data.data.items);
    } catch (error) {
      console.error('Failed to fetch articles:', error);
    } finally {
      setLoading(false);
    }
  };

  return (
    <MainLayout>
      <div className="max-w-4xl mx-auto py-8">
        <h1 className="text-3xl font-bold text-gray-900 mb-6">我的博客</h1>

        <div className="flex gap-4 mb-6">
          <Input placeholder="搜索文章..." className="flex-1" />
          <Button variant="primary">搜索</Button>
        </div>

        {loading ? (
          <div className="text-center py-12">加载中...</div>
        ) : (
          <div className="space-y-4">
            {articles.map((article) => (
              <ArticleCard key={article.id} article={article} />
            ))}
          </div>
        )}

        <Pagination
          totalPages={10}
          currentPage={page}
          onPageChange={setPage}
          className="mt-8"
        />
      </div>
    </MainLayout>
  );
};
```

#### API 层

```tsx
// lib/api.ts
import axios from 'axios';

export const api = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL || '/api/v1',
  timeout: 10000,
});

// 请求拦截器 - 添加 Token
api.interceptors.request.use((config) => {
  const token = localStorage.getItem('access_token');
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// 响应拦截器 - 处理错误
api.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      localStorage.removeItem('access_token');
      window.location.href = '/login';
    }
    return Promise.reject(error);
  }
);
```

#### 路由配置

```tsx
// App.tsx
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import { HomePage } from '@/pages/HomePage';
import { LoginPage } from '@/pages/LoginPage';
import { ArticleDetailPage } from '@/pages/ArticleDetailPage';
import { WritePage } from '@/pages/WritePage';
import { ProfilePage } from '@/pages/ProfilePage';
import { ProtectedRoute } from '@/components/ProtectedRoute';

export const App: React.FC = () => {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/login" element={<LoginPage />} />
        <Route path="/" element={<HomePage />} />
        <Route path="/article/:id" element={<ArticleDetailPage />} />
        <Route
          path="/write"
          element={
            <ProtectedRoute>
              <WritePage />
            </ProtectedRoute>
          }
        />
        <Route
          path="/profile"
          element={
            <ProtectedRoute>
              <ProfilePage />
            </ProtectedRoute>
          }
        />
      </Routes>
    </BrowserRouter>
  );
};
```

## 项目结构

```
frontend/
├── src/
│   ├── components/
│   │   ├── ui/                    # 基础UI组件（Button, Input, Card等）
│   │   │   ├── Button.tsx
│   │   │   ├── Button.types.ts
│   │   │   ├── Input.tsx
│   │   │   └── index.ts
│   │   ├── layout/               # 布局组件
│   │   │   ├── MainLayout.tsx
│   │   │   ├── Header.tsx
│   │   │   └── Sidebar.tsx
│   │   └── features/             # 业务组件
│   │       └── Article/
│   │           ├── ArticleCard.tsx
│   │           └── ArticleDetail.tsx
│   ├── pages/                    # 页面组件
│   │   ├── HomePage.tsx
│   │   ├── LoginPage.tsx
│   │   ├── ArticleDetailPage.tsx
│   │   ├── WritePage.tsx
│   │   └── ProfilePage.tsx
│   ├── hooks/                   # 自定义Hooks
│   │   ├── useAuth.ts
│   │   └── useToast.ts
│   ├── stores/                  # Zustand stores
│   │   ├── authStore.ts
│   │   └── noteStore.ts
│   ├── lib/                     # 工具库
│   │   ├── api.ts              # Axios 实例
│   │   └── utils.ts            # 工具函数
│   ├── types/                   # TypeScript类型
│   │   ├── api.ts
│   │   └── ui.spec.ts
│   ├── App.tsx
│   └── main.tsx
├── tailwind.config.js
├── vite.config.ts
└── package.json
```

## 构建验证门禁

```bash
npm run build
# 预期：TypeScript 编译成功，生成 dist/ 目录
```

## 验收标准

- [ ] 所有 UI Spec 中的页面已实现
- [ ] 所有组件 props/states/variants 与 UI Spec 一致
- [ ] API 调用与 api_spec.md 一致
- [ ] TypeScript 编译无错误
- [ ] 构建成功生成 dist/

## 阶段出口条件

- ✅ `npm run build` 成功
- ✅ 代码已 commit

## 负责 Agent

- Frontend Agent（`auto-ui-factory/agents/frontend_agent.md`）
