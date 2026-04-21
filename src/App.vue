<template>
  <div id="app">
    <header class="topbar">
      <div class="brand">
        <div class="logo-box">BEST BUY</div>
        <div class="brand-text">
          <h1>Best Buy Store</h1>
          <p>Tech for every room, every setup, every day.</p>
        </div>
      </div>
    </header>

    <section class="hero">
      <div class="hero-overlay">
        <h2>Deals on laptops, monitors, accessories, and more</h2>
        <p>Browse products and place an order through our cloud-native demo store.</p>
      </div>
    </section>

    <main class="content">
      <section class="status-banner" v-if="message">
        {{ message }}
      </section>

      <section class="section-heading">
        <h2>Featured Products</h2>
        <p>Connected to Product-Service and Order-Service</p>
      </section>

      <div v-if="loading" class="loading-state">Loading products...</div>
      <div v-else-if="error" class="error-state">{{ error }}</div>

      <section v-else class="product-grid">
        <article v-for="product in products" :key="product.id" class="product-card">
          <div class="product-image">
            <span>{{ product.category }}</span>
          </div>

          <div class="product-body">
            <p class="brand-name">{{ product.brand }}</p>
            <h3>{{ product.name }}</h3>
            <p class="stock">In stock: {{ product.stock }}</p>
            <p class="price">${{ Number(product.price).toFixed(2) }}</p>

            <div class="qty-row">
              <label :for="product.id">Qty</label>
              <input
                :id="product.id"
                type="number"
                min="1"
                :max="product.stock"
                v-model.number="quantities[product.id]"
              />
            </div>

            <button class="buy-btn" @click="placeOrder(product)">
              Place Order
            </button>
          </div>
        </article>
      </section>
    </main>
  </div>
</template>

<script>
export default {
  name: "App",
  data() {
    return {
      products: [],
      quantities: {},
      loading: true,
      error: "",
      message: ""
    };
  },
  methods: {
    async fetchProducts() {
      try {
        const response = await fetch(
          `${process.env.VUE_APP_PRODUCT_SERVICE_URL}/products`
        );

        if (!response.ok) {
          throw new Error("Failed to fetch products");
        }

        const data = await response.json();
        this.products = data;

        data.forEach((product) => {
          this.quantities[product.id] = 1;
        });
      } catch (err) {
        this.error = err.message;
      } finally {
        this.loading = false;
      }
    },

    async placeOrder(product) {
      const quantity = this.quantities[product.id] || 1;

      const order = {
        customerName: "Guest Customer",
        items: [
          {
            productId: product.id,
            name: product.name,
            price: product.price,
            quantity: quantity
          }
        ],
        total: product.price * quantity
      };

      try {
        const response = await fetch(
          `${process.env.VUE_APP_ORDER_SERVICE_URL}/orders`,
          {
            method: "POST",
            headers: {
              "Content-Type": "application/json"
            },
            body: JSON.stringify(order)
          }
        );

        if (!response.ok) {
          throw new Error("Failed to place order");
        }

        const text = await response.text();
        this.message = `${text}: ${product.name} x${quantity}`;
      } catch (err) {
        this.message = `Error: ${err.message}`;
      }
    }
  },
  mounted() {
    this.fetchProducts();
  }
};
</script>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, Helvetica, sans-serif;
  background: #f3f4f6;
  color: #111827;
}

#app {
  min-height: 100vh;
}

.topbar {
  background: #003b64;
  color: white;
  padding: 18px 32px;
  border-bottom: 5px solid #ffe000;
}

.brand {
  max-width: 1200px;
  margin: 0 auto;
  display: flex;
  align-items: center;
  gap: 18px;
}

.logo-box {
  background: #ffe000;
  color: #111;
  font-weight: 800;
  padding: 14px 18px;
  border-radius: 4px;
  transform: rotate(-8deg);
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.18);
}

.brand-text h1 {
  margin: 0;
  font-size: 2rem;
}

.brand-text p {
  margin: 4px 0 0;
  opacity: 0.92;
}

.hero {
  height: 280px;
  background:
    linear-gradient(rgba(0, 30, 60, 0.55), rgba(0, 30, 60, 0.55)),
    url("https://images.unsplash.com/photo-1519389950473-47ba0277781c?auto=format&fit=crop&w=1400&q=80");
  background-size: cover;
  background-position: center;
  display: flex;
  align-items: center;
}

.hero-overlay {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 32px;
  color: white;
}

.hero-overlay h2 {
  font-size: 2.2rem;
  margin: 0 0 10px;
  max-width: 700px;
}

.hero-overlay p {
  margin: 0;
  font-size: 1.05rem;
  max-width: 650px;
}

.content {
  max-width: 1200px;
  margin: 0 auto;
  padding: 28px 32px 48px;
}

.status-banner {
  background: #e8f7ea;
  border: 1px solid #9ed8aa;
  color: #14532d;
  padding: 14px 16px;
  border-radius: 8px;
  margin-bottom: 24px;
  font-weight: 600;
}

.section-heading {
  margin-bottom: 24px;
}

.section-heading h2 {
  margin: 0 0 6px;
  font-size: 1.8rem;
}

.section-heading p {
  margin: 0;
  color: #4b5563;
}

.loading-state,
.error-state {
  background: white;
  border-radius: 10px;
  padding: 24px;
  box-shadow: 0 4px 14px rgba(0, 0, 0, 0.08);
}

.error-state {
  color: #b91c1c;
}

.product-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(255px, 1fr));
  gap: 24px;
}

.product-card {
  background: white;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 5px 18px rgba(0, 0, 0, 0.08);
  transition: transform 0.18s ease, box-shadow 0.18s ease;
}

.product-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 10px 22px rgba(0, 0, 0, 0.12);
}

.product-image {
  height: 150px;
  background: linear-gradient(135deg, #0a4f85, #003b64);
  display: flex;
  align-items: center;
  justify-content: center;
  color: #ffe000;
  font-weight: 700;
  letter-spacing: 0.4px;
}

.product-body {
  padding: 18px;
}

.brand-name {
  margin: 0 0 8px;
  color: #2563eb;
  font-size: 0.9rem;
  font-weight: 700;
}

.product-body h3 {
  margin: 0 0 12px;
  font-size: 1.2rem;
  min-height: 48px;
}

.stock {
  margin: 0 0 8px;
  color: #4b5563;
}

.price {
  margin: 0 0 16px;
  font-size: 1.5rem;
  font-weight: 800;
  color: #111827;
}

.qty-row {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 16px;
}

.qty-row label {
  font-weight: 600;
}

.qty-row input {
  width: 75px;
  padding: 8px;
  border: 1px solid #cbd5e1;
  border-radius: 6px;
}

.buy-btn {
  width: 100%;
  border: none;
  background: #ffe000;
  color: #111;
  font-weight: 800;
  padding: 12px 14px;
  border-radius: 8px;
  cursor: pointer;
  transition: filter 0.18s ease;
}

.buy-btn:hover {
  filter: brightness(0.95);
}

@media (max-width: 700px) {
  .brand {
    flex-direction: column;
    align-items: flex-start;
  }

  .hero {
    height: 220px;
  }

  .hero-overlay h2 {
    font-size: 1.6rem;
  }

  .content,
  .hero-overlay,
  .topbar {
    padding-left: 20px;
    padding-right: 20px;
  }
}
</style>