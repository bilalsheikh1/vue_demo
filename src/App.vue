<template>
  <div id="app">
    <!-- Header -->
    <header class="header">
      <div class="logo">
        <div class="logo-icon">B</div>
        <span>BimmerTech</span>
      </div>
      
      <div class="search-container">
        <i class="fas fa-search search-icon"></i>
        <input 
          type="text" 
          class="search-input" 
          placeholder="Enter VIN or Search for/by thing"
          v-model="searchQuery"
          @keyup.enter="handleSearch"
        >
      </div>
      
      <nav class="nav-links">
        <a href="#" class="nav-link">
          <i class="fas fa-car"></i>
          VIN
        </a>
        <a href="#" class="nav-link">
          <i class="fas fa-wrench"></i>
          INSTALLATION
        </a>
        <button class="btn-primary">BUY NOW</button>
        <a href="#" class="nav-link">
          ALL PRODUCTS
          <i class="fas fa-chevron-down"></i>
        </a>
      </nav>
    </header>

    <!-- Hero Section -->
    <section class="hero">
      <div class="hero-content">
        <div class="hero-text">
          <h1>Unlock the full array of comfort features in your BMW</h1>
          <p>All from the comfort of your home via USB drive or a Coding Cable. Decode your VIN to see the compatible options.</p>
          
          <div class="vin-section">
            <input 
              type="text" 
              class="vin-input" 
              placeholder="Enter your VIN"
              v-model="vinInput"
              @keyup.enter="decodeVIN"
            >
            <button class="btn-primary" @click="decodeVIN">Decode</button>
          </div>
        </div>
        
        <div class="hero-image">
          <img src="https://images.unsplash.com/photo-1555215695-3004980ad54e?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2070&q=80" alt="BMW Dashboard">
          <div class="image-overlay"></div>
        </div>
      </div>
    </section>

    <!-- Product Cards Section -->
    <section class="product-cards-section">
      <h2 class="section-title">What areas in your BMW can you improve?</h2>
      
      <div class="cards-container">
        <div 
          v-for="(card, index) in productCards" 
          :key="index"
          class="product-card"
        >
          <div class="card-icon">
            <i :class="card.icon"></i>
          </div>
          <h3 class="card-title">{{ card.title }}</h3>
          <p class="card-description">{{ card.description }}</p>
          <button class="btn-primary card-button" @click="filterByCategory(card.category)">
            See more
          </button>
        </div>
      </div>
    </section>

    <!-- Product Grid Section -->
    <section class="product-grid-section">
      <div class="grid-header">
        <h2 class="section-title">Available Products</h2>
        <div class="filter-controls">
          <select v-model="selectedCategory" class="filter-select" @change="filterProducts">
            <option value="">All Categories</option>
            <option v-for="category in categories" :key="category" :value="category">
              {{ category }}
            </option>
          </select>
          <select v-model="sortBy" class="filter-select" @change="sortProducts">
            <option value="name">Sort by Name</option>
            <option value="price">Sort by Price</option>
            <option value="category">Sort by Category</option>
          </select>
        </div>
      </div>

      <div class="product-grid">
        <div 
          v-for="product in filteredProducts" 
          :key="product.id"
          class="product-item"
        >
          <h3 class="product-name">{{ product.name }}</h3>
          <p class="product-description">{{ product.description }}</p>
          <div class="product-price">${{ product.price }}</div>
          <div class="product-actions">
            <button 
              v-if="!isInCart(product.id)"
              class="btn-add-cart"
              @click="addToCart(product)"
              :disabled="!vinProvided"
            >
              Add to Cart
            </button>
            <button 
              v-else
              class="btn-remove-cart"
              @click="removeFromCart(product.id)"
            >
              Remove
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- Cart Section -->
    <div class="cart-section" :class="{ open: cartOpen }">
      <div class="cart-header">
        <h3 class="cart-title">Shopping Cart</h3>
        <button class="cart-close" @click="cartOpen = false">
          <i class="fas fa-times"></i>
        </button>
      </div>
      
      <div class="cart-items">
        <div v-for="item in cart" :key="item.id" class="cart-item">
          <span class="cart-item-name">{{ item.name }}</span>
          <span class="cart-item-price">${{ item.price }}</span>
          <button class="btn-remove-cart" @click="removeFromCart(item.id)">
            <i class="fas fa-trash"></i>
          </button>
        </div>
      </div>
      
      <div class="cart-total">
        Total: ${{ cartTotal }}
      </div>
      
      <button 
        class="cart-checkout"
        @click="proceedToCheckout"
        :disabled="cartTotal < 70"
      >
        Proceed to Checkout
      </button>
    </div>

    <!-- Cart Toggle Button -->
    <button class="cart-toggle" @click="cartOpen = true">
      <i class="fas fa-shopping-cart"></i>
      <span v-if="cart.length > 0" class="cart-badge">{{ cart.length }}</span>
    </button>
  </div>
</template>

<script>
import { ref, computed, onMounted } from 'vue'

export default {
  name: 'App',
  setup() {
    // Reactive data
    const searchQuery = ref('')
    const vinInput = ref('')
    const vinProvided = ref(false)
    const cartOpen = ref(false)
    const selectedCategory = ref('')
    const sortBy = ref('name')
    const cart = ref([])

    // Product cards data
    const productCards = ref([
      {
        title: 'Infotainment',
        description: 'Unlock hidden features in your iDrive system, customize displays, and enhance your multimedia experience.',
        icon: 'fas fa-music',
        category: 'Infotainment'
      },
      {
        title: 'Doors & Trunk',
        description: 'Enable comfort access, automatic trunk opening, and customize door lock behaviors for enhanced convenience.',
        icon: 'fas fa-car-side',
        category: 'Doors & Trunk'
      },
      {
        title: 'Navigation',
        description: 'Activate advanced navigation features, speed limit display, and traffic information for safer driving.',
        icon: 'fas fa-map-marked-alt',
        category: 'Navigation'
      },
      {
        title: 'Service & Diagnostic',
        description: 'Access service information, reset service intervals, and enable diagnostic features for maintenance.',
        icon: 'fas fa-cogs',
        category: 'Service & Diagnostic'
      },
      {
        title: 'Sound',
        description: 'Unlock audio coding options, enhance sound quality, and customize audio system settings.',
        icon: 'fas fa-volume-up',
        category: 'Sound'
      }
    ])

    // Sample products data
    const products = ref([
      {
        id: 1,
        name: 'iDrive Coding Package',
        description: 'Complete iDrive customization including hidden menus and display options.',
        price: 45,
        category: 'Infotainment'
      },
      {
        id: 2,
        name: 'Comfort Access Coding',
        description: 'Enable automatic door locking and unlock features.',
        price: 35,
        category: 'Doors & Trunk'
      },
      {
        id: 3,
        name: 'Navigation Plus',
        description: 'Advanced navigation features and speed limit display.',
        price: 55,
        category: 'Navigation'
      },
      {
        id: 4,
        name: 'Service Reset Tool',
        description: 'Reset service intervals and access diagnostic information.',
        price: 40,
        category: 'Service & Diagnostic'
      },
      {
        id: 5,
        name: 'Audio Enhancement',
        description: 'Unlock premium audio settings and sound customization.',
        price: 30,
        category: 'Sound'
      },
      {
        id: 6,
        name: 'Coding Cable',
        description: 'Professional coding cable for BMW vehicles.',
        price: 85,
        category: 'Hardware'
      },
      {
        id: 7,
        name: 'Ethernet Adapter Type A',
        description: 'USB Type A to Ethernet adapter for coding.',
        price: 25,
        category: 'Hardware'
      },
      {
        id: 8,
        name: 'Ethernet Adapter Type C',
        description: 'USB Type C to Ethernet adapter for coding.',
        price: 25,
        category: 'Hardware'
      }
    ])

    // Computed properties
    const categories = computed(() => {
      return [...new Set(products.value.map(p => p.category))]
    })

    const filteredProducts = computed(() => {
      let filtered = products.value

      // Filter by category
      if (selectedCategory.value) {
        filtered = filtered.filter(p => p.category === selectedCategory.value)
      }

      // Filter by search query
      if (searchQuery.value) {
        const query = searchQuery.value.toLowerCase()
        filtered = filtered.filter(p => 
          p.name.toLowerCase().includes(query) ||
          p.description.toLowerCase().includes(query) ||
          p.category.toLowerCase().includes(query)
        )
      }

      // Sort products
      filtered.sort((a, b) => {
        switch (sortBy.value) {
          case 'price':
            return a.price - b.price
          case 'category':
            return a.category.localeCompare(b.category)
          default:
            return a.name.localeCompare(b.name)
        }
      })

      return filtered
    })

    const cartTotal = computed(() => {
      return cart.value.reduce((total, item) => total + item.price, 0)
    })

    // Methods
    const handleSearch = () => {
      // Search functionality
      console.log('Searching for:', searchQuery.value)
    }

    const decodeVIN = () => {
      if (vinInput.value.length >= 17) {
        vinProvided.value = true
        console.log('VIN decoded:', vinInput.value)
        // Here you would typically make an API call to decode the VIN
      } else {
        alert('Please enter a valid 17-character VIN')
      }
    }

    const filterByCategory = (category) => {
      selectedCategory.value = category
    }

    const filterProducts = () => {
      // Filtering is handled by computed property
    }

    const sortProducts = () => {
      // Sorting is handled by computed property
    }

    const addToCart = (product) => {
      if (!vinProvided.value) {
        alert('Please provide your VIN first before adding products to cart')
        return
      }

      // Check if product is already in cart
      if (!isInCart(product.id)) {
        cart.value.push({ ...product })
        console.log('Added to cart:', product.name)
      }
    }

    const removeFromCart = (productId) => {
      const index = cart.value.findIndex(item => item.id === productId)
      if (index > -1) {
        cart.value.splice(index, 1)
        console.log('Removed from cart:', productId)
      }
    }

    const isInCart = (productId) => {
      return cart.value.some(item => item.id === productId)
    }

    const proceedToCheckout = () => {
      if (cartTotal.value < 70) {
        alert('Minimum order value is $70')
        return
      }

      // Here you would typically redirect to checkout or integrate with payment system
      console.log('Proceeding to checkout with cart:', cart.value)
      alert('Redirecting to checkout...')
    }

    // Lifecycle
    onMounted(() => {
      console.log('BimmerTech Vue App mounted')
    })

    return {
      searchQuery,
      vinInput,
      vinProvided,
      cartOpen,
      selectedCategory,
      sortBy,
      cart,
      productCards,
      products,
      categories,
      filteredProducts,
      cartTotal,
      handleSearch,
      decodeVIN,
      filterByCategory,
      filterProducts,
      sortProducts,
      addToCart,
      removeFromCart,
      isInCart,
      proceedToCheckout
    }
  }
}
</script>
