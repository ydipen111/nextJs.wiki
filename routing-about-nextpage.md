
### **Next.js Routing**

Next.js uses **file-based routing**, meaning the structure of your files inside the `pages/` directory determines the routes in your application. It’s simple and intuitive, and it helps you avoid having to set up a separate router configuration like you might in other React applications.

#### **Basic Routing**

Each JavaScript file inside the `pages/` folder corresponds to a route in the app.

- `pages/index.js`: This is the default route (`/`).
- `pages/about.js`: This will correspond to the `/about` route.
- `pages/contact.js`: This will correspond to the `/contact` route.

When you run your Next.js application, Next.js automatically handles the routing based on this file structure.

#### **Nested Routes**

You can create nested routes by organizing your files inside subdirectories within the `pages/` folder.

Example:

```plaintext
pages/
  about/
    index.js  <-- accessible via /about
  blog/
    index.js  <-- accessible via /blog
    [id].js   <-- accessible via /blog/:id
```

- `pages/about/index.js` will correspond to the `/about` route.
- `pages/blog/index.js` will correspond to the `/blog` route.
- `pages/blog/[id].js` will correspond to the dynamic route `/blog/:id`.

#### **Dynamic Routes**

In Next.js, you can create dynamic routes by using **square brackets** (`[ ]`) to represent dynamic parts of the URL.

For example:
```plaintext
pages/
  blog/
    [id].js  <-- accessible via /blog/1, /blog/2, etc.
```

Here, `id` is a dynamic placeholder. When you visit `/blog/1`, the `id` parameter will be passed to the component, and you can use it to fetch data for that specific blog post.

#### **How to Access Dynamic Route Parameters**

Inside a dynamic route, you can access the dynamic parameters via **`useRouter`** from `next/router`:

```javascript
import { useRouter } from 'next/router';

const Post = () => {
  const router = useRouter();
  const { id } = router.query; // Get the dynamic "id" from the URL

  return <p>Post ID: {id}</p>;
}

export default Post;
```

#### **Catch-All Routes**

Sometimes, you may want to match multiple segments of a URL. In this case, you can use a **catch-all route**.

To create a catch-all route:
```plaintext
pages/
  blog/
    [...slug].js
```
This will match URLs like `/blog/first-post`, `/blog/second-post/extra-info`, etc. The `slug` parameter will be an array containing all the path segments.

Example:
```javascript
import { useRouter } from 'next/router';

const Post = () => {
  const router = useRouter();
  const { slug } = router.query; // "slug" will be an array

  return <p>Post Slug: {slug.join('/')}</p>;
};

export default Post;
```

#### **Linking Between Pages**

In Next.js, you can link between pages using the `Link` component from `next/link`. It’s similar to using `<a>` in regular HTML, but it provides client-side navigation for faster transitions.

```javascript
import Link from 'next/link';

const HomePage = () => (
  <div>
    <h1>Welcome to the Home Page</h1>
    <Link href="/about">Go to About</Link>
  </div>
);

export default HomePage;
```

#### **Programmatic Navigation**

If you need to navigate to another page programmatically (e.g., after a form submission), you can use the `useRouter` hook:

```javascript
import { useRouter } from 'next/router';

const SubmitButton = () => {
  const router = useRouter();

  const handleClick = () => {
    router.push('/thank-you');
  };

  return <button onClick={handleClick}>Submit</button>;
};

export default SubmitButton;
```

#### **Pre-fetching Routes**

Next.js automatically pre-fetches linked pages in the background when they are visible in the viewport, improving navigation performance.

To disable pre-fetching on a specific link, you can set the `prefetch` prop to `false`:

```javascript
<Link href="/about" prefetch={false}>Go to About</Link>
```

#### **Redirects and Rewrites**

You can configure **redirects** and **rewrites** in your `next.config.js` file.

**Redirects**: Automatically redirect from one route to another.

Example of a redirect:
```javascript
module.exports = {
  async redirects() {
    return [
      {
        source: '/old-page',
        destination: '/new-page',
        permanent: true,
      },
    ];
  },
};
```

**Rewrites**: Serve content from one URL path but keep the URL visible in the browser’s address bar.

Example of a rewrite:
```javascript
module.exports = {
  async rewrites() {
    return [
      {
        source: '/old-page',
        destination: '/new-page',
      },
    ];
  },
};
```

---