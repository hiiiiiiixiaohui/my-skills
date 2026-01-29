---
name: react-best-practices
description: React 最佳实践开发规范指南，包含组件设计、状态管理、性能优化、代码规范等。当用户开发 React 应用、编写组件、或需要 React 代码审查时使用。
---

# React 最佳实践开发规范

## 组件设计原则

### 1. 组件职责单一

每个组件应该只负责一个功能或 UI 部分：

```tsx
// ✅ 好的实践
const UserProfile = ({ user }) => (
  <div>
    <UserAvatar src={user.avatar} />
    <UserInfo name={user.name} email={user.email} />
  </div>
);

// ❌ 避免
const UserProfile = ({ user, onEdit, products, cart }) => {
  // 组件承担了太多职责
};
```

### 2. Props 设计

- 使用 TypeScript 定义清晰的 Props 接口
- 避免传递过多的 props（建议不超过 7 个）
- 优先使用组合而非配置

```tsx
// ✅ 使用 TypeScript 接口
interface ButtonProps {
  variant?: 'primary' | 'secondary';
  size?: 'small' | 'medium' | 'large';
  disabled?: boolean;
  onClick?: () => void;
  children: React.ReactNode;
}

const Button: React.FC<ButtonProps> = ({ 
  variant = 'primary',
  size = 'medium',
  disabled = false,
  onClick,
  children 
}) => {
  return <button className={`btn-${variant} btn-${size}`}>{children}</button>;
};
```

### 3. 组件命名规范

- 使用 PascalCase 命名组件
- 文件名与组件名保持一致
- 使用描述性的名称

```
✅ UserProfile.tsx
✅ ProductCard.tsx
✅ NavigationBar.tsx

❌ user-profile.tsx
❌ card.tsx
❌ nav.tsx
```

## Hooks 使用规范

### 1. Hooks 调用顺序

- 只在顶层调用 Hooks
- 只在 React 函数组件或自定义 Hooks 中调用

```tsx
// ✅ 正确
const Component = () => {
  const [state, setState] = useState(0);
  useEffect(() => {}, []);
  
  if (condition) {
    return <div>Loading</div>;
  }
  return <div>{state}</div>;
};

// ❌ 错误
const Component = () => {
  if (condition) {
    const [state, setState] = useState(0); // 条件语句中调用
  }
};
```

### 2. useEffect 依赖管理

- 准确声明依赖项
- 避免遗漏依赖或使用不必要的依赖
- 避免组件层面多个循环嵌套的依赖，导致额外的副作用频繁触发更新

```tsx
// ✅ 正确
useEffect(() => {
  fetchUser(userId);
}, [userId]); // userId 是依赖项

// ❌ 避免
useEffect(() => {
  fetchUser(userId);
}, []); // 遗漏依赖
```

### 3. 自定义 Hooks

- 使用 `use` 前缀命名
- 提取可复用的逻辑
- 返回值使用数组或对象

```tsx
// ✅ 自定义 Hook 示例
const useLocalStorage = <T,>(key: string, initialValue: T) => {
  const [value, setValue] = useState<T>(() => {
    const stored = localStorage.getItem(key);
    return stored ? JSON.parse(stored) : initialValue;
  });

  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue] as const;
};
```

## 状态管理

### 1. 状态提升原则

- 将状态放在最近的共同父组件
- 避免 prop drilling，考虑使用 Context

```tsx
// ✅ 状态提升
const ParentComponent = () => {
  const [sharedState, setSharedState] = useState('');
  
  return (
    <>
      <ChildA value={sharedState} onChange={setSharedState} />
      <ChildB value={sharedState} />
    </>
  );
};
```

### 2. 复杂状态使用 useReducer

当状态逻辑复杂或有多个相关的状态更新时，使用 `useReducer`：

```tsx
type Action =
  | { type: 'increment' }
  | { type: 'decrement' }
  | { type: 'reset'; payload: number };

const reducer = (state: number, action: Action) => {
  switch (action.type) {
    case 'increment':
      return state + 1;
    case 'decrement':
      return state - 1;
    case 'reset':
      return action.payload;
    default:
      return state;
  }
};

const Counter = () => {
  const [count, dispatch] = useReducer(reducer, 0);
  
  return (
    <div>
      <button onClick={() => dispatch({ type: 'increment' })}>+</button>
      <span>{count}</span>
    </div>
  );
};
```

### 3. Context 使用规范

- 创建单独的 Context 文件
- 提供 Provider 组件和自定义 Hook

```tsx
// contexts/ThemeContext.tsx
interface ThemeContextValue {
  theme: 'light' | 'dark';
  toggleTheme: () => void;
}

const ThemeContext = createContext<ThemeContextValue | undefined>(undefined);

export const ThemeProvider: React.FC<{ children: React.ReactNode }> = ({ children }) => {
  const [theme, setTheme] = useState<'light' | 'dark'>('light');
  
  const toggleTheme = () => {
    setTheme(prev => prev === 'light' ? 'dark' : 'light');
  };
  
  return (
    <ThemeContext.Provider value={{ theme, toggleTheme }}>
      {children}
    </ThemeContext.Provider>
  );
};

export const useTheme = () => {
  const context = useContext(ThemeContext);
  if (!context) {
    throw new Error('useTheme must be used within ThemeProvider');
  }
  return context;
};
```

## 性能优化

### 1. 使用 React.memo

对纯展示组件进行记忆化：

```tsx
// ✅ 使用 memo 避免不必要的重渲染
const UserCard = React.memo<UserCardProps>(({ name, email }) => (
  <div>
    <h3>{name}</h3>
    <p>{email}</p>
  </div>
));
```

### 2. useCallback 和 useMemo

- `useCallback` 用于缓存函数
- `useMemo` 用于缓存计算结果

```tsx
const ParentComponent = () => {
  const [count, setCount] = useState(0);
  
  // ✅ 缓存回调函数
  const handleClick = useCallback(() => {
    console.log('clicked');
  }, []);
  
  // ✅ 缓存计算结果
  const expensiveValue = useMemo(() => {
    return computeExpensiveValue(count);
  }, [count]);
  
  return <ChildComponent onClick={handleClick} value={expensiveValue} />;
};
```

### 3. 列表渲染优化

- 使用稳定且唯一的 key
- 避免使用索引作为 key（除非列表项不会变动）

```tsx
// ✅ 使用唯一 ID 作为 key
const UserList = ({ users }) => (
  <ul>
    {users.map(user => (
      <li key={user.id}>{user.name}</li>
    ))}
  </ul>
);

// ❌ 避免使用索引作为 key（当列表会变化时）
const UserList = ({ users }) => (
  <ul>
    {users.map((user, index) => (
      <li key={index}>{user.name}</li>
    ))}
  </ul>
);
```

### 4. 懒加载和代码分割

```tsx
// ✅ 使用 React.lazy 进行代码分割
const LazyComponent = React.lazy(() => import('./LazyComponent'));

const App = () => (
  <Suspense fallback={<div>Loading...</div>}>
    <LazyComponent />
  </Suspense>
);
```

## 代码组织

### 1. 文件结构

```
src/
├── components/         # 通用组件
│   ├── Button/
│   │   ├── index.tsx
│   │   ├── Button.tsx
│   │   ├── Button.test.tsx
│   │   └── Button.module.less
│   └── Input/
├── pages/             # 页面组件
│   ├── Home/
│   └── Profile/
├── hooks/             # 自定义 Hooks
│   ├── useAuth.ts
│   └── useLocalStorage.ts
├── contexts/          # Context 定义
│   └── ThemeContext.tsx
├── utils/             # 工具函数
├── services/          # API 服务
├── types/             # TypeScript 类型定义
└── constants/         # 常量定义
```

### 2. 导入顺序

```tsx
// 1. React 相关
import React, { useState, useEffect } from 'react';

// 2. 第三方库
import { Button } from 'antd';
import dayjs from 'dayjs';

// 3. 项目内部模块
import { fetchUser } from '@/services/user';
import { formatDate } from '@/utils/date';

// 4. 相对路径导入
import { UserCard } from './UserCard';
import styles from './index.module.less';
```

## 错误处理

### 1. Error Boundary

```tsx
class ErrorBoundary extends React.Component<
  { children: React.ReactNode },
  { hasError: boolean }
> {
  constructor(props) {
    super(props);
    this.state = { hasError: false };
  }

  static getDerivedStateFromError(error: Error) {
    return { hasError: true };
  }

  componentDidCatch(error: Error, errorInfo: React.ErrorInfo) {
    console.error('Error caught by boundary:', error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return <h1>Something went wrong.</h1>;
    }
    return this.props.children;
  }
}
```

### 2. 异步错误处理

```tsx
const UserProfile = ({ userId }) => {
  const [user, setUser] = useState(null);
  const [error, setError] = useState<Error | null>(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const fetchUser = async () => {
      try {
        setLoading(true);
        const data = await getUserById(userId);
        setUser(data);
        setError(null);
      } catch (err) {
        setError(err as Error);
      } finally {
        setLoading(false);
      }
    };
    
    fetchUser();
  }, [userId]);

  if (loading) return <div>Loading...</div>;
  if (error) return <div>Error: {error.message}</div>;
  if (!user) return <div>User not found</div>;
  
  return <div>{user.name}</div>;
};
```

## TypeScript 规范

### 1. 组件 Props 类型定义

```tsx
// ✅ 使用 interface 定义 Props
interface UserCardProps {
  user: {
    id: string;
    name: string;
    email: string;
  };
  onEdit?: (id: string) => void;
  className?: string;
}

// 使用 React.FC 或函数声明
const UserCard: React.FC<UserCardProps> = ({ user, onEdit, className }) => {
  // ...
};

// 或者
const UserCard = ({ user, onEdit, className }: UserCardProps) => {
  // ...
};
```

### 2. 事件处理器类型

```tsx
const Component = () => {
  const handleClick = (e: React.MouseEvent<HTMLButtonElement>) => {
    e.preventDefault();
  };

  const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    console.log(e.target.value);
  };

  return (
    <>
      <button onClick={handleClick}>Click</button>
      <input onChange={handleChange} />
    </>
  );
};
```

### 3. 泛型组件

```tsx
interface ListProps<T> {
  items: T[];
  renderItem: (item: T) => React.ReactNode;
  keyExtractor: (item: T) => string;
}

function List<T>({ items, renderItem, keyExtractor }: ListProps<T>) {
  return (
    <ul>
      {items.map(item => (
        <li key={keyExtractor(item)}>{renderItem(item)}</li>
      ))}
    </ul>
  );
}
```

## 样式规范

### 1. CSS Modules

```tsx
// Button.module.less
.button {
  padding: 8px 16px;
  border-radius: 4px;
  
  &.primary {
    background: blue;
  }
  
  &.secondary {
    background: gray;
  }
}

// Button.tsx
import styles from './Button.module.less';

const Button = ({ variant = 'primary' }) => (
  <button className={`${styles.button} ${styles[variant]}`}>
    Click me
  </button>
);
```

### 2. 条件样式

```tsx
import classNames from 'classnames';

const Button = ({ variant, disabled }) => (
  <button 
    className={classNames(styles.button, {
      [styles.primary]: variant === 'primary',
      [styles.disabled]: disabled,
    })}
  >
    Click me
  </button>
);
```

## 测试规范

### 1. 组件测试

```tsx
// Button.test.tsx
import { render, screen, fireEvent } from '@testing-library/react';
import { Button } from './Button';

describe('Button', () => {
  it('renders with text', () => {
    render(<Button>Click me</Button>);
    expect(screen.getByText('Click me')).toBeInTheDocument();
  });

  it('calls onClick when clicked', () => {
    const handleClick = jest.fn();
    render(<Button onClick={handleClick}>Click</Button>);
    
    fireEvent.click(screen.getByText('Click'));
    expect(handleClick).toHaveBeenCalledTimes(1);
  });

  it('is disabled when disabled prop is true', () => {
    render(<Button disabled>Click</Button>);
    expect(screen.getByText('Click')).toBeDisabled();
  });
});
```

### 2. Hook 测试

```tsx
import { renderHook, act } from '@testing-library/react';
import { useCounter } from './useCounter';

describe('useCounter', () => {
  it('increments counter', () => {
    const { result } = renderHook(() => useCounter(0));
    
    act(() => {
      result.current.increment();
    });
    
    expect(result.current.count).toBe(1);
  });
});
```

## 代码审查清单

在进行 React 代码审查时，检查以下方面：

- [ ] 组件职责是否单一
- [ ] Props 类型定义是否完整
- [ ] Hooks 依赖项是否正确声明
- [ ] 是否有不必要的重渲染
- [ ] 列表项 key 是否使用唯一 ID
- [ ] 是否有内存泄漏（未清理的副作用）
- [ ] 错误边界是否正确处理
- [ ] TypeScript 类型是否准确
- [ ] 样式命名是否规范
- [ ] 是否有足够的测试覆盖

## 常见反模式

### 1. 直接修改 state

```tsx
// ❌ 错误
const [user, setUser] = useState({ name: 'John' });
user.name = 'Jane'; // 直接修改

// ✅ 正确
setUser({ ...user, name: 'Jane' });
```

### 2. useEffect 中没有清理副作用

```tsx
// ❌ 错误
useEffect(() => {
  const timer = setInterval(() => {
    console.log('tick');
  }, 1000);
}, []);

// ✅ 正确
useEffect(() => {
  const timer = setInterval(() => {
    console.log('tick');
  }, 1000);
  
  return () => clearInterval(timer);
}, []);
```

### 3. 过度使用 useCallback 和 useMemo

```tsx
// ❌ 过度优化
const Component = () => {
  const value = useMemo(() => 1 + 1, []); // 简单计算不需要 memo
  const onClick = useCallback(() => {
    console.log('click');
  }, []); // 如果子组件没有用 memo，不需要 callback
};

// ✅ 在需要时使用
const Component = () => {
  const value = 2; // 简单值直接使用
  const onClick = () => console.log('click'); // 简单函数直接定义
};
```

## 额外资源

更多 React 最佳实践，参考：
- [React 官方文档](https://react.dev/)
- [TypeScript React Cheatsheet](https://react-typescript-cheatsheet.netlify.app/)
- [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/)
