# AI-SQL-generator

Unlock the power of AI to effortlessly generate, optimize, and validate your SQL queries.

[![npm version](https://img.shields.io/npm/v/ai-sql-generator?style=flat-square)](https://www.npmjs.com/package/ai-sql-generator)
[![License](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)
[![Build Status](https://img.shields.io/github/actions/workflow/status/your-org/ai-sql-generator/main.yml?branch=main&style=flat-square)](https://github.com/your-org/ai-sql-generator/actions)
[![Bundle Size](https://img.shields.io/bundlephobia/minzip/ai-sql-generator?style=flat-square)](https://bundlephobia.com/package/ai-sql-generator)
[![Coverage](https://img.shields.io/codecov/c/github/your-org/ai-sql-generator?style=flat-square)](https://codecov.io/gh/your-org/ai-sql-generator)
[![Discord](https://img.shields.io/discord/123456789012345678?label=Discord&logo=discord&style=flat-square)](https://discord.gg/yourcommunity)

AI SQL Query Generator is a cutting-edge full-stack SaaS web application designed to revolutionize how developers and data professionals interact with databases. By leveraging advanced artificial intelligence, this platform transforms natural language inputs into accurate, optimized, and validated SQL queries, significantly reducing the need for deep SQL expertise and accelerating development workflows. It's your intelligent assistant for all things SQL, empowering you to focus on logic, not syntax.

## ✨ Key Features

*   🗣️ **Natural Language to SQL Conversion**: Seamlessly convert plain English descriptions into precise SQL queries, making database interaction accessible to everyone.
*   🚀 **AI-Powered Optimization**: Automatically analyze and suggest improvements for existing SQL queries to enhance performance and efficiency.
*   ✅ **Real-time Query Validation**: Instantly check the syntax and potential issues of your SQL queries before execution, preventing errors and saving debugging time.
*   🧠 **SQL Query Understanding & Explanation**: Gain deeper insights into complex queries with AI-generated explanations of their logic and intended operations.
*   🛡️ **Enhanced Accuracy**: Benefit from AI models trained to deliver highly accurate and contextually relevant SQL outputs.
*   🌐 **Full-Stack SaaS Platform**: Access a robust web application with a user-friendly interface for all your SQL generation and management needs.

## 📦 Installation

To integrate the AI SQL Generator SDK into your project, use your preferred package manager:

**npm**
```bash
npm install ai-sql-generator

**yarn**
```bash
yarn add ai-sql-generator

**pnpm**
```bash
pnpm add ai-sql-generator
```

## ⚡ Quick Start

Generate your first SQL query from natural language in just a few lines of code:

```typescript
import { AISQLGenerator } from 'ai-sql-generator';

const generator = new AISQLGenerator({ apiKey: 'YOUR_API_KEY' });

async function generateBasicQuery() {
  const naturalLanguageInput = "Select all users named 'Alice' from the 'users' table";
  try {
    const result = await generator.generateQuery(naturalLanguageInput);
    console.log('Generated SQL:', result.sql);
    // Expected output: SELECT * FROM users WHERE name = 'Alice';
  } catch (error) {
    console.error('Error generating query:', error);
  }
}

generateBasicQuery();
```

## 🛠️ Usage & Hooks

The `ai-sql-generator` SDK provides several powerful methods to interact with the AI SQL generation and analysis capabilities.

### Generating SQL from Natural Language

Convert user-friendly descriptions into executable SQL.

```typescript
import { AISQLGenerator, GenerateOptions } from 'ai-sql-generator';

const generator = new AISQLGenerator({ apiKey: 'YOUR_API_KEY' });

async function generateAdvancedQuery() {
  const naturalLanguageInput = "Find the total number of orders placed by customers in 'New York' last month, grouped by customer ID.";
  const options: GenerateOptions = {
    databaseSchema: {
      tables: [
        { name: 'customers', columns: ['id', 'name', 'city'] },
        { name: 'orders', columns: ['id', 'customer_id', 'order_date', 'amount'] }
      ]
    },
    dialect: 'PostgreSQL',
    maxTokens: 150
  };

  try {
    const result = await generator.generateQuery(naturalLanguageInput, options);
    console.log('Generated SQL:', result.sql);
    console.log('Explanation:', result.explanation);
  } catch (error) {
    console.error('Error generating advanced query:', error);
  }
}

generateAdvancedQuery();
```

### Optimizing Existing SQL Queries

Improve the performance and readability of your SQL statements.

```typescript
import { AISQLGenerator } from 'ai-sql-generator';

const generator = new AISQLGenerator({ apiKey: 'YOUR_API_KEY' });

async function optimizeSQL() {
  const inefficientQuery = "SELECT users.name, orders.total FROM users JOIN orders ON users.id = orders.user_id WHERE users.city = 'London' ORDER BY orders.total DESC LIMIT 10;";
  try {
    const optimizationResult = await generator.optimizeQuery(inefficientQuery);
    console.log('Original SQL:', inefficientQuery);
    console.log('Optimized SQL:', optimizationResult.optimizedSql);
    console.log('Suggestions:', optimizationResult.suggestions);
  } catch (error) {
    console.error('Error optimizing query:', error);
  }
}

optimizeSQL();
```

### Validating SQL Syntax

Ensure your SQL is syntactically correct before deployment.

```typescript
import { AISQLGenerator } from 'ai-sql-generator';

const generator = new AISQLGenerator({ apiKey: 'YOUR_API_KEY' });

async function validateSQL() {
  const validQuery = "SELECT id, name FROM products WHERE price > 100;";
  const invalidQuery = "SELECT id, name FROM products WHERE price > 100 AND;"; // Syntax error

  // Valid query
  try {
    const validationResult = await generator.validateQuery(validQuery);
    console.log(`Query "${validQuery}" is valid:`, validationResult.isValid);
  } catch (error) {
    console.error('Error validating valid query:', error);
  }

  // Invalid query
  try {
    const validationResult = await generator.validateQuery(invalidQuery);
    console.log(`Query "${invalidQuery}" is valid:`, validationResult.isValid);
    if (!validationResult.isValid) {
      console.log('Validation Errors:', validationResult.errors);
    }
  } catch (error) {
    console.error('Error validating invalid query:', error);
  }
}

validateSQL();
```

### Explaining SQL Query Logic

Understand the function and purpose of complex SQL queries.

```typescript
import { AISQLGenerator } from 'ai-sql-generator';

const generator = new AISQLGenerator({ apiKey: 'YOUR_API_KEY' });

async function explainComplexQuery() {
  const complexQuery = `
    SELECT c.name AS customer_name, COUNT(o.id) AS total_orders, SUM(o.amount) AS total_spent
    FROM customers c
    JOIN orders o ON c.id = o.customer_id
    WHERE o.order_date >= DATE_TRUNC('month', CURRENT_DATE - INTERVAL '1 month')
      AND o.order_date < DATE_TRUNC('month', CURRENT_DATE)
    GROUP BY c.name
    HAVING COUNT(o.id) > 5
    ORDER BY total_spent DESC;
  `;

  try {
    const explanationResult = await generator.explainQuery(complexQuery);
    console.log('SQL Query:', complexQuery);
    console.log('Explanation:', explanationResult.explanation);
    console.log('Key Operations:', explanationResult.keyOperations);
  } catch (error) {
    console.error('Error explaining query:', error);
  }
}

explainComplexQuery();
```

## 🚀 SSR & TypeScript Support

`ai-sql-generator` is built with modern web applications in mind, offering full **Server-Side Rendering (SSR)** compatibility. This ensures seamless integration with frameworks like Next.js, Nuxt.js, and SvelteKit, allowing you to fetch and generate SQL queries on the server for improved performance and SEO.

The project is entirely written in **TypeScript**, providing robust type definitions for a superior developer experience.

### Exported Types & Interfaces

```typescript
/**
 * Configuration options for the AISQLGenerator instance.
 */
export interface AISQLGeneratorOptions {
  apiKey: string;
  baseUrl?: string;
  timeout?: number;
}

/**
 * Represents a database table schema.
 */
export interface TableSchema {
  name: string;
  columns: string[]; // List of column names
  primaryKey?: string;
  foreignKeys?: { column: string; references: string }[];
}

/**
 * Options for generating a SQL query.
 */
export interface GenerateOptions {
  databaseSchema?: {
    tables: TableSchema[];
  };
  dialect?: 'MySQL' | 'PostgreSQL' | 'SQLite' | 'SQLServer' | 'Oracle';
  maxTokens?: number;
  temperature?: number;
}

/**
 * The result structure for a generated SQL query.
 */
export interface GeneratedQueryResponse {
  sql: string;
  explanation: string;
  confidenceScore?: number;
}

/**
 * The result structure for SQL query optimization.
 */
export interface OptimizationResult {
  optimizedSql: string;
  suggestions: string[];
  performanceImprovementEstimate?: string;
}

/**
 * The result structure for SQL query validation.
 */
export interface ValidationResult {
  isValid: boolean;
  errors: { message: string; line?: number; column?: number }[];
}

/**
 * The result structure for SQL query explanation.
 */
export interface ExplanationResult {
  explanation: string;
  keyOperations: string[];
  impactAnalysis?: string;
}
```

## 🤝 Contributing

We welcome contributions! If you'd like to contribute, please fork the repository and use a feature branch. Pull requests are warmly welcomed.

1.  Fork the repository.
2.  Create a new branch (`git checkout -b feature/your-feature-name`).
3.  Make your changes.
4.  Commit your changes (`git commit -m 'feat: Add new feature'`).
5.  Push to the branch (`git push origin feature/your-feature-name`).
6.  Open a Pull Request.

Please ensure your code adheres to our coding standards and includes appropriate tests.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
