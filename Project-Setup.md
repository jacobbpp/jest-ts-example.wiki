This section outlines how to initialise a TypeScript project and prepare it for testing with Jest. By the end of this setup, you will have a working development environment with automated tests ready to run locally and in GitHub Actions.

---

## Initialising the Project

Begin by creating a new project directory and initialising it with `npm`:

```
mkdir jest-ts-example && cd jest-ts-example
```

## Installing Dependencies

```
npm install --save-dev typescript jest ts-jest @types/jest ts-node
```

These packages provide:

- TypeScript: for static typing and compilation
- Jest: the testing framework
- ts-jest: a Jest transformer for TypeScript
- @types/jest: TypeScript definitions for Jest
- ts-node: runtime support for TypeScript files (required for jest.config.ts)

## Creating the TypeScript Configuration

Create a tsconfig.json file in the root of your project:
```json
{
  "compilerOptions": {
    "target": "ES6",
    "module": "commonjs",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "outDir": "./dist"
  },
  "include": ["src"]
}
```
This configuration ensures compatibility with Jest and GitHub Actions, and compiles your source files into the dist directory.

## Setting Up the Project Structure

Create the following folders:
```
mkdir src
mkdir src/__tests__
```

This structure separates your source code and test files, making it easier to manage and scale.

## Next Steps
Now that your project is set up, proceed to the Jest Configuration section to configure your test runner and write your first test.