<div align="center">

# 🥜 Groundnut Agency

**A clean, fast portfolio website for a design & development studio from Nepal 🇳🇵**

![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=nextdotjs)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)

🌐 **Live site:** 
https://www.groundnutagency.com/

</div>

---

## 📖 Description

Groundnut Agency is a design and development studio based in Nepal. This website is its public home: a fast, responsive portfolio that presents the agency's services and projects, with a working contact form so potential clients can reach out directly. ✨

## 🛠️ Tech Stack

| Area | Technology |
| --- | --- |
| ⚡ Framework | [Next.js 16] |
| ⚛️ UI library | [React 19] |
| 🟦 Language | [TypeScript] |
| 🎨 Styling | [Tailwind CSS v4] |
| 📝 Forms | [React Hook Form] |
| 📧 Email | [Resend] |
| 🎬 Animation | [lottie-react] |
| 🖼️ Icons | [Phosphor Icons] |
| 🌐 HTTP | [Axios] |
| 🧹 Linting | ESLint |

## 🚀 Key Features

- 📱 **Responsive, mobile-first design** that works on phones, tablets, and desktops
- 💌 **Contact form** with client-side validation (React Hook Form + Zod) and email delivery through Resend
- 🎞️ **Smooth animations** using Lottie for lightweight, scalable motion graphics
- 🎯 **Clean icon set** from Phosphor for a consistent look
- ⚡ **Fast page loads** thanks to Next.js server rendering and optimized assets
- 🔒 **Fully typed** codebase with TypeScript

## 🧩 Process

I built the site with Next.js and Tailwind CSS v4, starting with the layout and design system (colors, typography, spacing) before building out each section as its own component. Keeping components small and organized by responsibility made the code easier to maintain. 🧱

For the contact form, I defined a Zod schema once and used it for validation, so the rules stay consistent and simple. Submissions are sent through Resend from a server-side route, which keeps the API key off the client. 🔐

**💪 Challenges I worked through:**

- 📐 Getting the layout to feel right on every screen size using a mobile-first approach
- 🎨 Setting up Tailwind CSS v4's new configuration style
- 🧪 Handling form validation and error states cleanly
- 📬 Making sure email sending is secure and reliable

## 🧠 What I Learned

- 🧭 Using the Next.js App Router and the newest React 19 features
- 🎨 Configuring Tailwind CSS v4 (CSS-first setup)
- ✅ Validating forms with Zod and wiring them to React Hook Form
- 📧 Sending transactional email with Resend
- 🖌️ Designing a portfolio with clear visual hierarchy and consistent typography

## 🔮 Future Improvements

- 📝 Add a blog or case studies section
- 🗂️ Build a dedicated page for each project with detailed write-ups
- 🌙 Add dark mode
- 🌏 Add multi-language support (English and Nepali)
- 🔍 Improve SEO with richer metadata and Open Graph images
- 📊 Add analytics to understand how visitors use the site

## ▶️ How to Run the Project

### 📋 Prerequisites

- 🟢 [Node.js](https://nodejs.org/) 20 or newer
- 📦 [pnpm](https://pnpm.io/) (or npm / yarn)
- 🔑 A [Resend](https://resend.com/) account and API key (for the contact form)

### 🪜 Steps

1. **📥 Clone the repository**

   ```bash
   git clone https://github.com/<your-username>/groundnut-agency.git
   cd groundnut-agency
   ```

2. **📦 Install dependencies**

   ```bash
   pnpm install
   ```

3. **🔐 Set up environment variables**

   Create a `.env.local` file in the project root:

   ```env
   RESEND_API_KEY=your_resend_api_key_here
   ```

   > Adjust the variable names if your code uses different ones.

4. **🏃 Start the development server**

   ```bash
   pnpm dev
   ```

5. **🎉 Open the site**

   Visit [http://localhost:3000](http://localhost:3000) in your browser.

### 🧰 Other scripts

| Command | What it does |
| --- | --- |
| `pnpm dev` | 🏃 Starts the development server |
| `pnpm build` | 🏗️ Creates an optimized production build |
| `pnpm start` | 🚀 Runs the production build |
| `pnpm lint` | 🧹 Checks the code with ESLint |

---

<div align="center">

Built with ❤️ by Unchhohang · 🥜 Groundnut Agency

</div>
