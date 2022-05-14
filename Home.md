Welcome to the foundry-tutorial wiki!

```typescript
a ? (x) : b => (c) : d => e
```
which either means

```typescript
a ? ((x): b => c) : (d => e)
```
or
```typescript
a ? x : (b => ((c): d => e))
```

```typescript
interface Foo<T> {
fn <U extends Partial<T>>(m:U): T extends U ? 1 : 0;
}

//quad quad quad n < U extends Partial<T>>(m:U): T extends U ? 1: 0_{i}

declare const f: Foo<{ m: boolean }>;
let k = f.fn({m: false });
```