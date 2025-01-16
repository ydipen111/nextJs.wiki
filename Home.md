### **Next.js Introduction**

#### What is Next.js?
Next.js is a React framework that enables server-side rendering and static site generation for React-based web applications. It provides a great developer experience with built-in features such as:

- **Pre-rendering**: Next.js supports static generation (SSG) and server-side rendering (SSR).
- **Routing**: Based on the file system, routing in Next.js is simple and intuitive.
- **API routes**: You can build your API directly within your Next.js project.

#### Key Features of Next.js
1. **File-based Routing**: Pages are based on the file structure inside the `pages` directory.
2. **Static Site Generation (SSG)**: Pages can be pre-rendered at build time, improving performance.
3. **Server-side Rendering (SSR)**: Fetch data on the server on each request.
4. **API Routes**: Create API endpoints inside the same project without needing an external server.
5. **Built-in CSS and Sass support**: No need for configuration to use global styles.
6. **Image Optimization**: Automatically optimizes images served by Next.js for performance.

---

### **Getting Started with Next.js**

#### 1. **Setting Up Next.js**
You can quickly set up a Next.js application by running the following command in your terminal:
```bash
npx create-next-app@latest
```
This will create a new Next.js project with the required dependencies.

#### 2. **Basic Project Structure**
A basic Next.js project includes:
- `pages/`: Contains your pages and components.
- `public/`: Static assets like images and fonts.
- `styles/`: Global CSS files.
- `next.config.js`: Configuration file for Next.js features.

#### 3. **Running the Development Server**
Once you have created a Next.js project, you can start the development server by running:
```bash
npm run dev
```
Your app will be accessible at `http://localhost:3000`.

---

### **Routing in Next.js**

In Next.js, pages are automatically routed based on the file structure inside the `pages/` directory. For example:
- `pages/index.js` corresponds to the home page (`/`).
- `pages/about.js` corresponds to the `/about` route.

#### Dynamic Routing
To create dynamic routes, you can use **file-based dynamic routes** by using the bracket notation:
```bash
pages/posts/[id].js
```
This will match any route like `/posts/1`, `/posts/2`, etc.

---

### **Pre-rendering and Data Fetching**

Next.js supports two main forms of pre-rendering:
- **Static Generation (SSG)**: The page is pre-rendered at build time.
- **Server-side Rendering (SSR)**: The page is pre-rendered on each request.

You can fetch data for static pages using `getStaticProps()`:
```javascript
export async function getStaticProps() {
  const res = await fetch('https://api.example.com/posts');
  const posts = await res.json();
  return { props: { posts } };
}
```
For server-side rendering, you can use `getServerSideProps()`:
```javascript
export async function getServerSideProps() {
  const res = await fetch('https://api.example.com/posts');
  const posts = await res.json();
  return { props: { posts } };
}
```

---

### **Deploying a Next.js Application**

You can deploy a Next.js application on several platforms, with **Vercel** being the most popular option since it's created by the same team behind Next.js. To deploy on Vercel:

1. Sign up for a Vercel account.
2. Connect your GitHub repository to Vercel.
3. Vercel automatically deploys your project whenever you push changes to your GitHub repo.

---