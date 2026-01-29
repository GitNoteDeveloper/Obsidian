# GitNote App Project

## Overview

A mobile app for viewing Obsidian vaults stored in GitHub repositories.

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Framework | React Native |
| Navigation | Expo Router |
| State Management | Zustand |
| Styling | NativeWind |
| Backend | GitHub API |

## Features

### Core Features
- ✅ GitHub OAuth integration
- ✅ Repository browsing
- ✅ Markdown rendering
- ✅ Dark mode support
- ✅ Folder navigation

### Planned Features
- 🔄 Offline mode
- 🔄 Search functionality
- 🔄 Markdown editing
- 🔄 Image support
- 🔄 Sync indicator

## Development Timeline

```
Week 1: Planning & Design
Week 2: Core functionality
Week 3: UI/UX polish
Week 4: Testing & deployment
```

## Code Example

```javascript
const loadNote = async (path) => {
  const content = await fetchFromGitHub(path);
  return renderMarkdown(content);
};
```

## Resources

- [React Native Docs](https://reactnative.dev)
- [Expo Documentation](https://docs.expo.dev)
- [GitHub API](https://docs.github.com)

---

**Status**: 🚀 Ready for Launch
**Version**: 1.0.0
