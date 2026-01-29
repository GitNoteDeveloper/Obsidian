# React Native Development Tips

## Performance Optimization

### 1. Use FlatList for Long Lists
Instead of mapping over arrays, use `FlatList` for better performance:

```jsx
<FlatList
  data={items}
  renderItem={({ item }) => <Item data={item} />}
  keyExtractor={item => item.id}
/>
```

### 2. Memoization
Use `React.memo` to prevent unnecessary re-renders:

```jsx
const ExpensiveComponent = React.memo(({ data }) => {
  return <View>{/* ... */}</View>;
});
```

### 3. Image Optimization
- Use appropriate image sizes
- Implement lazy loading
- Cache images properly

## Common Patterns

### State Management
- **Small apps**: useState, useContext
- **Medium apps**: Zustand, MobX
- **Large apps**: Redux Toolkit

### Navigation
- Expo Router (file-based routing)
- React Navigation (component-based)

## Debugging Tips

1. **React Native Debugger**
   - Network inspection
   - Redux DevTools
   - Element inspector

2. **Console Logging**
   ```javascript
   console.log('Debug:', { variable });
   ```

3. **Error Boundaries**
   Catch errors gracefully in production

## Useful Libraries

| Library | Purpose |
|---------|---------|
| NativeWind | Tailwind CSS for RN |
| React Query | Data fetching |
| Reanimated | Animations |
| Gesture Handler | Touch gestures |

---

**Last Updated**: 2026-01-29
**Tags**: #react-native #mobile #development
