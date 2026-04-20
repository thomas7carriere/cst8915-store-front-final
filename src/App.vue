<template>
  <div id="app">
    <h1>Best Buy Store</h1>
    <p>Browse products and place an order.</p>

    <div v-if="loading">Loading products...</div>
    <div v-else-if="error">{{ error }}</div>

    <div v-else class="product-list">
      <div v-for="product in products" :key="product.id" class="product-card">
        <h2>{{ product.name }}</h2>
        <p><strong>Brand:</strong> {{ product.brand }}</p>
        <p><strong>Category:</strong> {{ product.category }}</p>
        <p><strong>Price:</strong> ${{ product.price }}</p>
        <p><strong>Stock:</strong> {{ product.stock }}</p>

        <label>
          Quantity:
          <input
            type="number"
            min="1"
            :max="product.stock"
            v-model.number="quantities[product.id]"
          />
        </label>

        <button @click="placeOrder(product)">Place Order</button>
      </div>
    </div>

    <p v-if="message" class="message">{{ message }}</p>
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
        this.message = `${text}: ${product.name}`;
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
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f5f5f5;
}

#app {
  max-width: 1000px;
  margin: 0 auto;
  padding: 20px;
}

h1 {
  margin-bottom: 10px;
}

.product-list {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
}

.product-card {
  background: white;
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 16px;
}

input {
  width: 60px;
  margin-left: 8px;
}

button {
  display: block;
  margin-top: 12px;
  padding: 8px 12px;
  cursor: pointer;
}

.message {
  margin-top: 20px;
  font-weight: bold;
}
</style>