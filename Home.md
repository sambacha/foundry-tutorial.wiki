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