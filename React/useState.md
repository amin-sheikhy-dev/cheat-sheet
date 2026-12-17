```tsx
export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h1>{count}</h1>

      <button onClick={() => setCount((prev) => prev + 1)}>Increase</button>
    </div>
  );
}
```

```tsx
export default function Username() {
  const [username, setUsername] = useState('');

  return (
    <div>
      <input value={username} onChange={(event) => setUsername(event.target.value)} />

      <p>Hello {username}</p>
    </div>
  );
}
```

```tsx
const [showPassword, setShowPassword] = useState(false);

return <input type={showPassword ? 'text' : 'password'} />;

setShowPassword((prev) => !prev);
```

```tsx
const [user, setUser] = useState({
  name: 'Amin',
  age: 25,
});

setUser((prev) => ({
  ...prev,
  name: 'Ali',
}));
```

# Lazy Initialization

```tsx
const [users, setUsers] = useState(() => {
  console.log('Calculating initial state...');

  return Array.from({ length: 1000 }, (_, i) => ({
    id: i + 1,
    name: `User ${i + 1}`,
  }));
});
```

```tsx
const [theme, setTheme] = useState(() => {
  return localStorage.getItem('theme') || 'light';
});
```
