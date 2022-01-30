# Project setup
* create project folder
* npm init -y  --> package.json creation
* npm i -D typescript  --> TS developer dependency
* npm i express dotenv cors helmet
* npm i -D @types/node @types/express @types/dotenv @types/cors @types/helmet  --> TS type definitions for packages
* tsconfig.json creation-
```
npm tsc --init --> tsconfig.json creation
```
* tsconfig.json modification-
```
{
  "compilerOptions": {
    /* Language and Environment */
    "target": "es2016",                                  /* Set the JavaScript language version for emitted JavaScript and include compatible library declarations. */

    /* Modules */
    "module": "commonjs",                                /* Specify what module code is generated. */
    "moduleResolution": "node",                          /* Specify how TypeScript looks up a file from a given module specifier. */
    "baseUrl": "./",                                     /* Specify the base directory to resolve non-relative module names. */
    "paths": {
      "*": [
        "node_modules/*"
      ]
    },                                                 /* Specify a set of entries that re-map imports to additional lookup locations. */

    /* Emit */
    "outDir": "dist",                                    /* Specify an output folder for all emitted files. */
    "sourceMap": true,                                   /* Create source map files for emitted JavaScript files. */
    "esModuleInterop": true,                             /* Emit additional JavaScript to ease support for importing CommonJS modules. This enables `allowSyntheticDefaultImports` for type compatibility. */
    "forceConsistentCasingInFileNames": true,            /* Ensure that casing is correct in imports. */

    /* Type Checking */
    "strict": true,                                      /* Enable all strict type-checking options. */
    "noImplicitAny": true,                               /* Enable error reporting for expressions and declarations with an implied `any` type.. */

    /* Completeness */
    "skipLibCheck": true                                 /* Skip type checking all .d.ts files. */
  },
  "include": [
    "src/**/*"
  ]
}
```

* tslint.json handling(deprecated)
```
npm install --save-dev tslint  --> tslint dev dependency

touch tslint.json

Add following lines in tslint.json-

{
    "defaultSeverity": "error",
    "extends": [
        "tslint:recommended"
    ],
    "jsRules": {},
    "rules": {
        "trailing-comma": [ false ],
        "no-console": false
    },
    "rulesDirectory": []
}
```

* Modify package.json script to run code
```
"main": "dist/index.js",
  "scripts": {
    "prebuild": "tslint -c tslint.json -p tsconfig.json --fix",
    "build": "tsc",
    "prestart": "npm run build",
    "start": "node .",
    "test": "echo \"Error: no test specified\" && exit 1"
  },
```

* Eslint handling
```
npm install --save-dev eslint @typescript-eslint/parser @typescript-eslint/eslint-plugin

Create .eslintrc file on project root and add following-

{
 "root": true,
 "parser": "@typescript-eslint/parser",
 "plugins": [
   "@typescript-eslint"
 ],
 "extends": [
   "eslint:recommended",
   "plugin:@typescript-eslint/eslint-recommended",
   "plugin:@typescript-eslint/recommended"
 ]
}

Update package.json to manage eslint-

 "main": "dist/index.js",
  "scripts": {
    "build": "tsc",
    "prestart": "npm run build",
    "start": "node .",
    "dev": "ts-node-dev --respawn --pretty --transpile-only src/index.ts",
    "test": "echo \"Error: no test specified\" && exit 1",
    "lint": "eslint . --ext .ts"
  },
```
* Basic node program
```
touch src/index.ts

add following lines in src/index.ts-

import * as dotenv from "dotenv"
import express from "express"
import cors from "cors"
import helmet from "helmet"

dotenv.config()

const PORT: number = parseInt(process.env.PORT as string, 10)
const app = express()

app.use(express.json())
app.use(helmet())
app.use(cors())

app.listen(PORT, () => {
    console.log(`Server started at port ${PORT}`)
})
```

* code building
```
npm run build --> run tslint and TS compiler
```

* run code
```
npm run start
```