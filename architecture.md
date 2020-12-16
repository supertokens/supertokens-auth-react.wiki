# Architecture


## High Level hierarchy
```
.
├── components
│   └── superTokensRoute.tsx // Routing component using `react-router-dom`
├── recipe
│   ├── components
│   │   ├── errorBoundary.tsx // Called by featureWrapper, it is responsible for showing error message in the console and not in the page directly.
│   │   └── featureWrapper.tsx // Component that must wrap all other components in any recipe features. It is responsible for creating the shadow root dom.
│   ├── emailpassword
│   ├── session
│   └── recipeModule.ts // All recipes must extend this class which defines routes.
├── superTokens.tsx
├── index.ts // Functions exposed to the developers (API Wrapper around superTokens.tsx)
└── version.ts
```

## Email Password Recipe

```
.
├── assets
│   └── error.tsx // Error icon (svg) displayed on the left of error field messages.
│   │
│   │
│   │
├── components
│   │  /*
│   │   *  Feature components, it's a bridge between any theme (UI) and the Backend API.
│   │   *  
│   │   */
│   ├── features
│   │   ├── resetPasswordUsingToken
│   │   │   ├── api.ts
│   │   │   └── resetPasswordUsingToken.tsx // Will render its children if any (Custom theme), or default theme `resetPasswordUsingTokenTheme`
│   │   └── signInAndUp
│   │       ├── SignInAndUp.tsx
│   │       └── api.ts
│   │
│   │
│   │
│   ├── library
│   │   |
│   │   |
│   │   |
│   │   |
│   │   |
│   │   |
│   │   |
│   │   ├── FormBase.tsx
│   │   ├── button.tsx
│   │   ├── formRow.tsx
│   │   ├── index.ts
│   │   ├── input.tsx
│   │   ├── inputError.tsx
│   │   └── label.tsx
│   ├── styles
│   │   └── styleContext.tsx
│   └── themes
│       └── default
│           ├── resetPasswordUsingToken
│           │   ├── enterEmail.tsx
│           │   ├── index.tsx
│           │   └── submitNewPassword.tsx
│           ├── signInAndUp
│           │   ├── SignIn.tsx
│           │   ├── SignUp.tsx
│           │   ├── SignUpFooter.tsx
│           │   └── index.tsx
│           ├── styles
│           │   └── styles.ts
│           ├── ThemeBase.tsx
│           ├── constants.ts
│           └── types.ts
├── constants.ts
├── emailPassword.ts
├── index.ts
├── types.ts
├── utils.ts
└── validators.ts
```


## Themes