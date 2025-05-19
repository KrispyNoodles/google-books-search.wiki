# Introduction
This section discusses on the installation and the options avaialble when used `Next.js`.

# Installing the Tools

Go to this [link](https://nodejs.org/en) and install the LTS Version.

Verify in a terminal if the installation is done properly by entering the commands below, the versions will be displayed if it is installed correctly:

```bash
node -v
npm -v
```

# 🛠️ Next.js Project Setup — Option Guide

When you run:

```bash
npx create-next-app@latest
```

There will be several setup questions. Here’s a breakdown of what they mean and what’s recommended based on your needs.

1. 🟨 Would you like to use TypeScript?
TypeScript is a superset of JavaScript that adds type safety.

 - ✅ Yes → Adds .ts / .tsx files and type support.
 - ❌ No → Keeps the project in JavaScript (.js / .jsx).

**Recommendation:**
❌ No (unless you're already familiar with TypeScript or want strict typing)

2. 📁 Would you like to use a src/ directory?
This determines whether your code files (like app, components, etc.) go inside a src/ folder.

- ✅ Yes → Uses structure like /src/app/page.js
- ❌ No → Keeps structure in the root directory like /app/page.js

**Recommendation:** 
✅ Yes — good practice for organization and scalability

3. ⚡ Would you like to use Turbopack for next dev?
Turbopack is a new, fast bundler (experimental) developed by Vercel.

- ✅ Yes → Faster refresh in development
- ❌ No → Use the more stable Webpack instead

**Recommendation:** ❌ No — stick with Webpack unless you want to experiment

4. 🧭 Would you like to customize the import alias (@/* by default)?
This controls how you import internal files.

- ✅ Yes → You define your own alias (like ~ or src)
- ❌ No → Keeps the default @/ alias (e.g., @/components/Header)

**Recommendation:** ❌ No — the default alias works well for most cases

5. 🎨 Would you like to use Tailwind CSS?
Tailwind CSS is a utility-first CSS framework for building custom UIs quickly.

- ✅ Yes → Installs and configures Tailwind automatically
- ❌ No → You’ll need to use raw CSS or your own framework

**Recommendation:** ✅ Yes — highly recommended for modern UI development

# Settings used for this project
<img width="542" alt="installation" src="https://github.com/user-attachments/assets/7ae1446c-8422-44c9-80b3-393ba5868556" />
