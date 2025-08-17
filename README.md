![Alt Text](zevo.ai-ecommerce-website-master/website-demo-image/desktop.png)


## 🛒 Shopping Website

A responsive shopping website built using modern web technologies, featuring user-friendly design, product listings, and a simple cart system.
### 🚀 Features

* ✅ **Responsive UI** – Works seamlessly on desktop, tablet, and mobile.
* 🛍️ **Product Listing** – View all products with images, names, and prices.
* 🔍 **Search & Filter** – Easily find products by name or category.
* 🛒 **Add to Cart** – Add, remove, and update items in the cart.
* 💰 **Cart Summary** – Displays total price, quantity, and checkout button.
* 🔐 **Authentication** *(optional)* – Login/signup functionality for users.
* 📦 **Fake/Real API** – Fetch products from [FakeStoreAPI](https://fakestoreapi.com/) or your own backend.
* 🌙 **Dark Mode** *(optional)* – Toggle between light and dark themes.
### 🧑‍💻 Technologies Used

* HTML, CSS (Tailwind/Bootstrap)
* JavaScript / React.js (if used)
* Node.js + Express.js (for backend)
* MongoDB / JSON Server / FakeStoreAPI
* Git & GitHub
### 🌐 Live Demo

[👉 View Live Site](https://yourusername.github.io/your-repo-name)
### 🛠️ How to Deploy on GitHub Pages

#### 📁 For HTML/CSS/JS Projects:

1. Push your code to GitHub.
2. Go to **Settings** of your repo.
3. Scroll to **Pages** → Select branch `main` and folder `/root` (or `/docs` if you moved your files).
4. Click **Save** → Wait for the deployment link.

#### ⚛️ For React Projects (using `gh-pages`):

1. Install `gh-pages`:

   ```bash
   npm install gh-pages --save-dev
   ```

2. Add this in `package.json`:

   ```json
   "homepage": "https://yourusername.github.io/your-repo-name",
   ```

3. Add these scripts:

   ```json
   "predeploy": "npm run build",
   "deploy": "gh-pages -d build"
   ```

4. Deploy:

   ```bash
   npm run deploy
   ```

---

### 📸 Screenshots

```markdown
![Home Page](assets/homepage.png)
![Product Page](assets/product-page.png)


