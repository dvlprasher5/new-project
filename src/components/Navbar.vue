<template>
  <nav class="navbar">
    <div class="nav-container">
      <!-- Logo and Hiring Badge -->
      <div class="nav-left">
        <div class="logo">
          <span class="logo-text">copy <span class="text-[#47BAB7]"> . </span> ai</span>
        </div>
      </div>

      <!-- Desktop Navigation -->
      <div class="nav-center">
        <a href="#" class="nav-link" @click="handleNavClick('chat')">Chat</a>
        
        <!-- Use Cases Dropdown -->
        <div class="nav-dropdown" @mouseenter="handleDropdownEnter('useCases')" @mouseleave="handleDropdownLeave('useCases')">
          <button class="nav-link dropdown-btn" @click="toggleUseCases">
            Use Cases
            <svg class="dropdown-icon" :class="{ 'rotated': showUseCases }" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path>
            </svg>
          </button>
          <div v-if="showUseCases" class="dropdown-menu" @mouseenter="handleDropdownEnter('useCases')" @mouseleave="handleDropdownLeave('useCases')">
            <a href="#" class="dropdown-item" @click="handleNavClick('email-marketing')">Email Marketing</a>
            <a href="#" class="dropdown-item" @click="handleNavClick('social-media')">Social Media</a>
            <a href="#" class="dropdown-item" @click="handleNavClick('blog-writing')">Blog Writing</a>
            <a href="#" class="dropdown-item" @click="handleNavClick('sales-copy')">Sales Copy</a>
            <a href="#" class="dropdown-item" @click="handleNavClick('product-descriptions')">Product Descriptions</a>
            <a href="#" class="dropdown-item" @click="handleNavClick('ad-copy')">Ad Copy</a>
          </div>
        </div>

        <!-- Resources Dropdown -->
        <div class="nav-dropdown" @mouseenter="handleDropdownEnter('resources')" @mouseleave="handleDropdownLeave('resources')">
          <button class="nav-link dropdown-btn" @click="toggleResources">
            Resources
            <svg class="dropdown-icon" :class="{ 'rotated': showResources }" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path>
            </svg>
          </button>
          <div v-if="showResources" class="dropdown-menu" @mouseenter="handleDropdownEnter('resources')" @mouseleave="handleDropdownLeave('resources')">
            <a href="#" class="dropdown-item" @click="handleNavClick('blog')">Blog</a>
            <a href="#" class="dropdown-item" @click="handleNavClick('case-studies')">Case Studies</a>
            <a href="#" class="dropdown-item" @click="handleNavClick('templates')">Templates</a>
            <a href="#" class="dropdown-item" @click="handleNavClick('help-center')">Help Center</a>
            <a href="#" class="dropdown-item" @click="handleNavClick('api-docs')">API Documentation</a>
            <a href="#" class="dropdown-item" @click="handleNavClick('community')">Community</a>
          </div>
        </div>
        
        <a href="#" class="nav-link" @click="handleNavClick('pricing')">Pricing</a>
      </div>

      <!-- Desktop Action Buttons -->
      <div class="nav-right">
        <button class="login-btn" @click="handleLogin">Login</button>
        <button class="cta-btn" @click="handleGetStarted">Get Started — It's Free</button>
      </div>

      <!-- Mobile Menu Button -->
      <div class="mobile-menu-btn">
        <button @click="toggleMobileMenu" class="hamburger">
          <svg class="hamburger-icon" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path v-if="!mobileMenuOpen" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path>
            <path v-else stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
          </svg>
        </button>
      </div>
    </div>

    <!-- Mobile Menu -->
    <div v-if="mobileMenuOpen" class="mobile-menu">
      <div class="mobile-menu-content">
        <a href="#" class="mobile-link" @click="handleMobileNavClick('chat')">Chat</a>
        
        <!-- Mobile Use Cases -->
        <div class="mobile-dropdown">
          <button class="mobile-dropdown-btn" @click="toggleMobileUseCases">
            Use Cases
            <svg class="mobile-dropdown-icon" :class="{ 'rotated': showMobileUseCases }" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path>
            </svg>
          </button>
          <div v-if="showMobileUseCases" class="mobile-dropdown-content">
            <a href="#" class="mobile-dropdown-item" @click="handleMobileNavClick('email-marketing')">Email Marketing</a>
            <a href="#" class="mobile-dropdown-item" @click="handleMobileNavClick('social-media')">Social Media</a>
            <a href="#" class="mobile-dropdown-item" @click="handleMobileNavClick('blog-writing')">Blog Writing</a>
            <a href="#" class="mobile-dropdown-item" @click="handleMobileNavClick('sales-copy')">Sales Copy</a>
          </div>
        </div>
        
        <!-- Mobile Resources -->
        <div class="mobile-dropdown">
          <button class="mobile-dropdown-btn" @click="toggleMobileResources">
            Resources
            <svg class="mobile-dropdown-icon" :class="{ 'rotated': showMobileResources }" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path>
            </svg>
          </button>
          <div v-if="showMobileResources" class="mobile-dropdown-content">
            <a href="#" class="mobile-dropdown-item" @click="handleMobileNavClick('blog')">Blog</a>
            <a href="#" class="mobile-dropdown-item" @click="handleMobileNavClick('case-studies')">Case Studies</a>
            <a href="#" class="mobile-dropdown-item" @click="handleMobileNavClick('templates')">Templates</a>
            <a href="#" class="mobile-dropdown-item" @click="handleMobileNavClick('help-center')">Help Center</a>
          </div>
        </div>
        
        <a href="#" class="mobile-link" @click="handleMobileNavClick('pricing')">Pricing</a>
        <hr class="mobile-divider">
        <button class="mobile-login" @click="handleMobileLogin">Login</button>
        <button class="mobile-cta" @click="handleMobileGetStarted">Get Started — It's Free</button>
      </div>
    </div>
  </nav>
</template>

<script>
export default {
  name: 'Navbar',
  data() {
    return {
      mobileMenuOpen: false,
      showUseCases: false,
      showResources: false,
      showMobileUseCases: false,
      showMobileResources: false,
      hoverTimeout: null
    }
  },
  methods: {
    handleDropdownEnter(dropdown) {
      if (this.hoverTimeout) {
        clearTimeout(this.hoverTimeout)
        this.hoverTimeout = null
      }
      
      if (dropdown === 'useCases') {
        this.showUseCases = true
        this.showResources = false
      } else if (dropdown === 'resources') {
        this.showResources = true
        this.showUseCases = false
      }
    },
    
    handleDropdownLeave(dropdown) {
      this.hoverTimeout = setTimeout(() => {
        if (dropdown === 'useCases') {
          this.showUseCases = false
        } else if (dropdown === 'resources') {
          this.showResources = false
        }
      }, 150) // 150ms delay before closing
    },
    
    // Keep existing methods but remove the old hover logic
    toggleMobileMenu() {
      this.mobileMenuOpen = !this.mobileMenuOpen
      // Close dropdowns when mobile menu closes
      if (!this.mobileMenuOpen) {
        this.showMobileUseCases = false
        this.showMobileResources = false
      }
    },
    toggleUseCases() {
      this.showUseCases = !this.showUseCases
      this.showResources = false
    },
    toggleResources() {
      this.showResources = !this.showResources
      this.showUseCases = false
    },
    toggleMobileUseCases() {
      this.showMobileUseCases = !this.showMobileUseCases
      this.showMobileResources = false
    },
    toggleMobileResources() {
      this.showMobileResources = !this.showMobileResources
      this.showMobileUseCases = false
    },
    handleNavClick(section) {
      console.log(`Navigating to: ${section}`)
      // Add your navigation logic here
    },
    handleLogin() {
      console.log('Login clicked')
      // Add login logic here
    },
    handleGetStarted() {
      console.log('Get Started clicked')
      // Add get started logic here
    },
    handleMobileNavClick(section) {
      this.mobileMenuOpen = false
      this.handleNavClick(section)
    },
    handleMobileLogin() {
      this.mobileMenuOpen = false
      this.handleLogin()
    },
    handleMobileGetStarted() {
      this.mobileMenuOpen = false
      this.handleGetStarted()
    }
  }
}
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap');

.navbar {
  position: relative;
  z-index: 10;
  padding: 16px;
  font-family: 'Poppins', sans-serif;
}

.nav-container {
  max-width: 1200px;
  margin: 0 auto;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.nav-left {
  display: flex;
  align-items: center;
  gap: 16px;
}

.logo-text {
  font-size: 24px;
  font-weight: 700;
  color: #111827;
  font-family: 'Poppins', sans-serif;
}

.hiring-badge {
  background: #160647;
  color: white;
  padding: 6px 14px;
  border-radius: 20px;
  font-size: 13px;
  font-weight: 500;
  display: none;
  font-family: 'Poppins', sans-serif;
}

.hiring-badge:hover {
  background: #6c15ad;
  transform: translateY(-1px);
}

.nav-center {
  display: none;
  align-items: center;
  gap: 32px;
}

.nav-dropdown {
  position: relative;
}

.nav-link {
  color: #374151;
  text-decoration: none;
  font-weight: 500;
  background: none;
  border: none;
  cursor: pointer;
  font-size: 15px;
  font-family: 'Poppins', sans-serif;
  transition: color 0.2s ease;
}

.nav-link:hover {
  color: #111827;
}

.dropdown-btn {
  display: flex;
  align-items: center;
  gap: 6px;
}

.dropdown-icon {
  width: 16px;
  height: 16px;
  transition: transform 0.2s ease;
}

.dropdown-icon.rotated {
  transform: rotate(180deg);
}

.dropdown-menu {
  position: absolute;
  top: 100%;
  left: 0;
  background: white;
  border-radius: 12px;
  box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
  padding: 8px 0;
  min-width: 200px;
  margin-top: 4px;
  border: 1px solid rgba(0, 0, 0, 0.05);
  z-index: 50;
}

.dropdown-item {
  display: block;
  padding: 12px 20px;
  color: #374151;
  text-decoration: none;
  font-size: 14px;
  font-weight: 400;
  font-family: 'Poppins', sans-serif;
  transition: all 0.2s ease;
}

.dropdown-item:hover {
  background: #f9fafb;
  color: #111827;
}

.nav-right {
  display: none;
  align-items: center;
  gap: 16px;
}

.login-btn {
  color: #374151;
  background: none;
  border: none;
  font-weight: 500;
  padding: 10px 18px;
  cursor: pointer;
  font-size: 15px;
  font-family: 'Poppins', sans-serif;
  border-radius: 8px;
  transition: all 0.2s ease;
}

.login-btn:hover {
  color: #111827;
  /* background: #dddee2; */
}

.cta-btn {
  background: #10b981;
  color: white;
  font-weight: 600;
  padding: 12px 24px;
  border-radius: 25px;
  border: none;
  cursor: pointer;
  transition: all 0.2s ease;
  font-size: 15px;
  font-family: 'Poppins', sans-serif;
}

.cta-btn:hover {
  background: #0d9488;
  transform: translateY(-1px);
}

.mobile-menu-btn {
  display: block;
}

.hamburger {
  background: none;
  border: none;
  color: #374151;
  cursor: pointer;
  padding: 8px;
  border-radius: 6px;
  transition: all 0.2s ease;
}

.hamburger:hover {
  color: #111827;
  background: #f3f4f6;
}

.hamburger-icon {
  width: 24px;
  height: 24px;
}

.mobile-menu {
  margin-top: 16px;
  background: white;
  border-radius: 12px;
  box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1);
  padding: 20px;
  border: 1px solid rgba(0, 0, 0, 0.05);
}

.mobile-menu-content {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.mobile-link {
  color: #374151;
  text-decoration: none;
  font-weight: 500;
  padding: 12px 0;
  font-size: 15px;
  font-family: 'Poppins', sans-serif;
  transition: color 0.2s ease;
}

.mobile-link:hover {
  color: #111827;
}

.mobile-dropdown {
  margin: 4px 0;
}

.mobile-dropdown-btn {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  background: none;
  border: none;
  color: #374151;
  font-weight: 500;
  padding: 12px 0;
  cursor: pointer;
  font-size: 15px;
  font-family: 'Poppins', sans-serif;
  text-align: left;
  transition: color 0.2s ease;
}

.mobile-dropdown-btn:hover {
  color: #111827;
}

.mobile-dropdown-icon {
  width: 16px;
  height: 16px;
  transition: transform 0.2s ease;
}

.mobile-dropdown-icon.rotated {
  transform: rotate(180deg);
}

.mobile-dropdown-content {
  padding-left: 16px;
  margin-top: 8px;
}

.mobile-dropdown-item {
  display: block;
  color: #6b7280;
  text-decoration: none;
  font-size: 14px;
  font-weight: 400;
  padding: 8px 0;
  font-family: 'Poppins', sans-serif;
  transition: color 0.2s ease;
}

.mobile-dropdown-item:hover {
  color: #374151;
}

.mobile-divider {
  border: none;
  border-top: 1px solid #e5e7eb;
  margin: 16px 0;
}

.mobile-login {
  color: #374151;
  background: none;
  border: none;
  font-weight: 500;
  text-align: left;
  cursor: pointer;
  font-size: 15px;
  font-family: 'Poppins', sans-serif;
  padding: 12px 0;
  width: 100%;
  transition: color 0.2s ease;
}

.mobile-login:hover {
  color: #111827;
}

.mobile-cta {
  background: #14b8a6;
  color: white;
  font-weight: 600;
  padding: 14px 24px;
  border-radius: 25px;
  border: none;
  cursor: pointer;
  transition: all 0.2s ease;
  font-size: 15px;
  font-family: 'Poppins', sans-serif;
  margin-top: 8px;
  width: 100%;
}

.mobile-cta:hover {
  background: #0d9488;
}

/* Responsive */
@media (min-width: 640px) {
  .hiring-badge {
    display: block;
  }
}

@media (min-width: 1024px) {
  .nav-center {
    display: flex;
  }
  
  .nav-right {
    display: flex;
  }
  
  .mobile-menu-btn {
    display: none;
  }
}
</style>
