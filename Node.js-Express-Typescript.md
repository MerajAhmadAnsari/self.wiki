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
npm run build --> run TS compiler
```

* run code
```
npm run start
```

# Logging
## Morgan
* Use morhan request logger to log HTTP requests
```
npm i morgan
npm install --save @types/morgan
You can use either - 

     app.use(morgan('dev'));

or create morgan middle ware if you are using winston logger-

import morgan, { StreamOptions } from "morgan";

import logger from '../shared/logger';

// Override the stream method by telling
// Morgan to use our custom logger instead of the console.log.
const stream: StreamOptions = {
  // Use the http severity
  write: (message) => logger.http(message),
};

// Skip all the Morgan http log if the 
// application is not running in development mode.
// This method is not really needed here since 
// we already told to the logger that it should print
// only warning and error messages in production.
const skip = () => {
  const env = process.env.NODE_ENV || "development";
  return env !== "development";
};

// Build the morgan middleware
const morganMiddleware = morgan(
  // Define message format string (this is the default one).
  // The message format is made from tokens, and each token is
  // defined inside the Morgan library.
  // You can create your custom token to show what do you want from a request.
  ":method :url :status :res[content-length] - :response-time ms",
  // Options: in this case, I overwrote the stream and the skip logic.
  // See the methods above.
  { stream, skip }
);

export default morganMiddleware; 
```

## Winston
Use Winston for system wide logging
```
npm i winston

Create shared/logger.ts and add following-
import winston from 'winston'

// Define your severity levels. 
// With them, You can create log files, 
// see or hide levels based on the running ENV.
const levels = {
  error: 0,
  warn: 1,
  info: 2,
  http: 3,
  debug: 4,
}

// This method set the current severity based on 
// the current NODE_ENV: show all the log levels 
// if the server was run in development mode; otherwise, 
// if it was run in production, show only warn and error messages.
const level = () => {
  const env = process.env.NODE_ENV || 'development'
  const isDevelopment = env === 'development'
  return isDevelopment ? 'debug' : 'warn'
}

// Define different colors for each level. 
// Colors make the log message more visible,
// adding the ability to focus or ignore messages.
const colors = {
  error: 'red',
  warn: 'yellow',
  info: 'green',
  http: 'magenta',
  debug: 'white',
}

// Tell winston that you want to link the colors 
// defined above to the severity levels.
winston.addColors(colors)

// Chose the aspect of your log customizing the log format.
const format = winston.format.combine(
  // Add the message timestamp with the preferred format
  winston.format.timestamp({ format: 'YYYY-MM-DD HH:mm:ss:ms' }),
  // Tell Winston that the logs must be colored
  winston.format.colorize({ all: true }),
  // Define the format of the message showing the timestamp, the level and the message
  winston.format.printf(
    (info) => `${info.timestamp} ${info.level}: ${info.message}`,
  ),
)

// Define which transports the logger must use to print out messages. 
// In this example, we are using three different transports 
const transports = [
  // Allow the use the console to print the messages
  new winston.transports.Console(),
  // Allow to print all the error level messages inside the error.log file
  new winston.transports.File({
    filename: 'logs/error.log',
    level: 'error',
  }),
  // Allow to print all the error message inside the all.log file
  // (also the error log that are also printed inside the error.log(
  new winston.transports.File({ filename: 'logs/all.log' }),
]

// Create the logger instance that has to be exported 
// and used to log messages.
const logger = winston.createLogger({
  level: level(),
  levels,
  format,
  transports,
})

export default logger
```

# PostgresSQL
```
npm install pg
```

# TypeORM
```
npm install typeorm

import { createConnection } from "typeorm"
await createConnection ({
            type : 'postgres',
            host : 'localhost',
            port : 5432,
            username : 'postgres',
            password : 'postgres',
            database : 'user',
            entities : ['build/database/entities/**/*.js'],
            synchronize : true,
            name : 'ser_db_connection'
        });

import {Column, Entity, PrimaryGeneratedColumn} from 'typeorm'

@Entity('users')
export class UserEntity {
    @PrimaryGeneratedColumn()
    id! : number

    @Column()
    name! : string

    @Column()
    gender! : string

    @Column()
    age! : number

    @Column()
    mobileNum! : number

    @Column()
    emailId! : string

    @Column()
    address! : string

    @Column()
    city! : string

    @Column()
    state! : string  
    
    @Column()
    pincode! : number  

}
```

# Swagger integration
* npm i swagger-ui-express
* npm i --save-dev @types/swagger-ui-express
* add swagger.json at root of the project-
```
{
    "openapi": "3.0.0",
    "info": {
        "version": "1.0.0",
        "title": "Demo Product Service",
        "description": "Demo Product Service API specification"
    }
}
```

* Add below code in your router file-
```
import swaggerUi from 'swagger-ui-express'
import * as swaggerDocument from '../swagger.json'

this.app.use(SWAGGER_URL,  swaggerUi.serve, swaggerUi.setup(swaggerDocument))
```

* Note in case of json document resolution specfic error, use below -
```
Error - Cannot find module '../swagger.json'. Consider using '--resolveJsonModule' to import module with '.json' extension.
```
