The state management and prop drilling problem can be seen in the repository's "state" section.

## The Problem

We have a 5-level component hierarchy where:
- Top component (`AccountDashboard`) manages user state
- Bottom component (`EmailToggle`) needs to use that state
- 3 middle components just pass props through without using them

## Component Structure

```
AccountDashboard (has state)
└── AccountSettingsPanel (passes props)
    └── SettingsContainer (passes props)
        └── NotificationPreferences (passes props)
            └── EmailToggle (uses props)
```

## Task #1

Choose an approach to eliminate prop drilling.

- **Context API** - Built-in React solution
- **Redux** - Popular external library
- **Zustand** - Lightweight alternative
- **Other** - Or choose your own tool!