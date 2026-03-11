# React Schema Based Form Fields

This project was bootstrapped with Create React App.
It includes additional packages and a more structured project layout for building schema-driven React form fields.

## TODO

- Testing

## Features

- **TypeScript**: Adds static typing, interfaces, and stronger editor support.
- **Storybook**: Supports isolated UI component development.
- **Bootstrap**: Provides responsive, mobile-first styling utilities.

## Utility Functions

- `updateObjectValueByPath`
- `getFormValues`

## Folder Structure

```text
- assets
  - fonts
  - styles
    - bootstrap
    - _variables.scss
    - base.scss

- components
  - Button
  - Form
    - FieldWrapper
    - SectionLabel
    - Select
    - Switch
    - fieldsMap.ts
    - Form.module.scss
    - Form.stories.tsx
    - Form.tsx
    - index.ts
    - Types.ts
  - index.ts

Each component follows this structure:

- ComponentName
  - ComponentName.tsx
  - ComponentName.module.scss
  - ComponentName.stories.tsx
  - index.ts

- containers
  - App

- lib
  - helpers.ts

- schemas
  - formSchema.json
```

## Added Dependencies

### Production

- `bootstrap`
- `lodash`

### Development

- `@storybook`
- `node-sass`

## Getting Started

Install Node.js, open a terminal in the project folder, and run:

```bash
npm install
```

### Development Environment

```bash
npm start
```

This starts the app in development mode on the default local development server.
The page reloads when files change, and lint errors appear in the console.

### Production Build

```bash
npm run build
```

This creates an optimized production build in the `build` folder.

### Testing

```bash
npm run test
```

This launches the test runner in watch mode.

### Eject

```bash
npm run eject
```

This is a one-way operation. It copies the build configuration and dependencies into the project so they can be customized directly.

## Learn More

For more details, refer to the Create React App documentation and the React documentation.
