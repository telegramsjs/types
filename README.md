[![Bot API](https://img.shields.io/badge/Bot%20API-v.10.5-00aced.svg?style=flat-square&logo=telegram)](https://core.telegram.org/bots/api)
[![NPM Version](https://img.shields.io/npm/v/@telegram.ts/types.svg?maxAge=3600)](https://www.npmjs.com/package/@telegram.ts/types)
[![NPM Downloads](https://img.shields.io/npm/dt/@telegram.ts/types.svg?maxAge=3600)](https://www.npmjs.com/package/@telegram.ts/types)

# @telegram.ts/types: Type Declarations for Telegram Bot API

The `@telegram.ts/types` package provides comprehensive type declarations for the Telegram Bot API, specifically tailored for use with `telegramsjs`.

This package is designed to simplify the development of Telegram bots using `telegramsjs` by providing accurate type annotations for all API methods and objects. It does not contain any executable code.

Key Features:

- Type annotations for all API methods and objects
- Consistent with the Telegram Bot API documentation
- Simplifies handling of JSON-serialized objects
- Customization support for InputFile handling
- Maintained and updated in sync with the Telegram Bot API

Join the `telegramsjs` community and make building Telegram bots even easier with `@telegram.ts/types`!

## Installation

```bash
npm install @telegram.ts/types
```

Deno ([JSR](https://jsr.io/@telegramts/types)):

```bash
deno add jsr:@telegramts/types
```

```ts
import type { Message, Update } from "jsr:@telegramts/types";
```

`@telegram.ts/types` is based on the source code of [@grammyjs/types](https://www.npmjs.com/package/@grammyjs/types?activeTab=readme), with proper attribution and adherence to the original author's licensing terms.
