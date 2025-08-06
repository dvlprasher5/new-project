<template>
  <main class="main-content">
    <div class="content-container">
      <!-- Comparison Section with Image -->
      <div class="comparison-section">
        <img
          src="/public/ea752d592097238e6eb194ac42f78b03a28cb125.png"
          alt="Jasper vs copy.ai comparison"
          class="comparison-image"
        />
      </div>

      <!-- Main Headline -->
      <h1 class="main-headline">
        Finally, a Jasper.ai alternative
        <br />
        <span class="gradient-text">
          without ridiculous pricing or usage limits
        </span>
      </h1>

      <!-- Subheading -->
      <p class="subheading">
        Copy.ai helps you accomplish more while spending less. Generate unique
        emails, blogs, sales and social copy at lightning speeds and enjoy
        unlimited access to the Copy.ai platform.
      </p>

      <!-- Savings Text -->
      <p class="savings-text">
        All while saving a whopping
        <span class="savings-highlight">83-92% per month</span> compared to
        Jasper.ai.
      </p>

      <!-- CTA Buttons -->
      <div class="cta-buttons">
        <button class="google-btn">
            <svg xmlns="http://www.w3.org/2000/svg" x="0px" y="0px" width="28" height="28" viewBox="0 0 48 48">
<path fill="#FFC107" d="M43.611,20.083H42V20H24v8h11.303c-1.649,4.657-6.08,8-11.303,8c-6.627,0-12-5.373-12-12c0-6.627,5.373-12,12-12c3.059,0,5.842,1.154,7.961,3.039l5.657-5.657C34.046,6.053,29.268,4,24,4C12.955,4,4,12.955,4,24c0,11.045,8.955,20,20,20c11.045,0,20-8.955,20-20C44,22.659,43.862,21.35,43.611,20.083z"></path><path fill="#FF3D00" d="M6.306,14.691l6.571,4.819C14.655,15.108,18.961,12,24,12c3.059,0,5.842,1.154,7.961,3.039l5.657-5.657C34.046,6.053,29.268,4,24,4C16.318,4,9.656,8.337,6.306,14.691z"></path><path fill="#4CAF50" d="M24,44c5.166,0,9.86-1.977,13.409-5.192l-6.19-5.238C29.211,35.091,26.715,36,24,36c-5.202,0-9.619-3.317-11.283-7.946l-6.522,5.025C9.505,39.556,16.227,44,24,44z"></path><path fill="#1976D2" d="M43.611,20.083H42V20H24v8h11.303c-0.792,2.237-2.231,4.166-4.087,5.571c0.001-0.001,0.002-0.001,0.003-0.002l6.19,5.238C36.971,39.205,44,34,44,24C44,22.659,43.862,21.35,43.611,20.083z"></path>
</svg>
          <span>Sign up with Google</span>
        </button>

        <button class="email-btn">
            <svg xmlns="http://www.w3.org/2000/svg" x="0px" y="0px" width="28" height="28" viewBox="0 0 48 48">
<path fill="#4caf50" d="M45,16.2l-5,2.75l-5,4.75L35,40h7c1.657,0,3-1.343,3-3V16.2z"></path><path fill="#1e88e5" d="M3,16.2l3.614,1.71L13,23.7V40H6c-1.657,0-3-1.343-3-3V16.2z"></path><polygon fill="#e53935" points="35,11.2 24,19.45 13,11.2 12,17 13,23.7 24,31.95 35,23.7 36,17"></polygon><path fill="#c62828" d="M3,12.298V16.2l10,7.5V11.2L9.876,8.859C9.132,8.301,8.228,8,7.298,8h0C4.924,8,3,9.924,3,12.298z"></path><path fill="#fbc02d" d="M45,12.298V16.2l-10,7.5V11.2l3.124-2.341C38.868,8.301,39.772,8,40.702,8h0 C43.076,8,45,9.924,45,12.298z"></path>
</svg>
          <span>Sign up with email</span>
        </button>
      </div>

      <!-- No Credit Card Text -->
      <p class="no-card-text">No credit card required</p>
    </div>

    <!-- Floating Chat Button -->
    <div class="floating-chat">
      <button class="chat-btn">
        <span class="chat-icon">C</span>
      </button>
    </div>
  </main>
</template>

<script>
export default {
  name: "MainContent",
};
</script>

<style scoped>
@import url("https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&display=swap");

.main-content {
  position: relative;
  z-index: 2;
  padding: 32px 16px;
  min-height: calc(100vh - 80px);
  display: flex;
  align-items: center;
  font-family: "Inter", sans-serif;
}

.content-container {
  max-width: 1000px;
  margin: 0 auto;
  text-align: center;
  width: 100%;
}

.comparison-image {
  align-items: center;
  justify-content: center;
  display: flex;
}

.comparison-section {
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 32px;
}

.main-headline {
  font-size: 36px;
  font-weight: 800;
  color: #111827;
  margin-bottom: 32px;
  line-height: 1.2;
  font-family: "Poppins", sans-serif;
}

.gradient-text {
  background: linear-gradient(135deg, #14b8a6 0%, #10b981 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  font-weight: 800;
  font-family: "Poppins", sans-serif;
}

.subheading {
  font-size: 18px;
  color: #4b5563;
  margin-bottom: 32px;
  max-width: 800px;
  margin-left: auto;
  margin-right: auto;
  line-height: 1.6;
  font-family: "Inter", sans-serif;
  font-weight: 400;
}

.savings-text {
  font-size: 18px;
  color: #4b5563;
  margin-bottom: 48px;
  font-family: "Inter", sans-serif;
  font-weight: 400;
}

.savings-highlight {
  font-weight: 700;
  color: #111827;
  font-family: "Inter", sans-serif;
}

.cta-buttons {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 16px;
  margin-bottom: 24px;
}

.google-btn {
  width: 100%;
  max-width: 300px;
  background: #581c87;
  color: white;
  font-weight: 600;
  padding: 16px 32px;
  border-radius: 25px;
  border: none;
  cursor: pointer;
  transition: all 0.2s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  font-size: 16px;
  font-family: "Inter", sans-serif;
}

.google-btn:hover {
  background: #4c1d95;
  transform: translateY(-1px);
}

.google-icon {
  width: 20px;
  height: 20px;
}

.email-btn {
  width: 100%;
  max-width: 300px;
  background: #10b981;
  color: white;
  font-weight: 600;
  padding: 16px 32px;
  border-radius: 25px;
  border: none;
  cursor: pointer;
  transition: all 0.2s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  font-size: 16px;
  font-family: "Inter", sans-serif;
}

.email-btn:hover {
  background: #0d9488;
  transform: translateY(-1px);
}

.arrow-icon {
  width: 20px;
  height: 20px;
}

.no-card-text {
  color: #6b7280;
  font-size: 14px;
  font-family: "Inter", sans-serif;
  font-weight: 400;
}

.floating-chat {
  position: fixed;
  bottom: 24px;
  right: 24px;
  z-index: 20;
}

.chat-btn {
  background: #14b8a6;
  color: white;
  width: 48px;
  height: 48px;
  border-radius: 50%;
  border: none;
  cursor: pointer;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s ease;
}

.chat-btn:hover {
  background: #0d9488;
  transform: translateY(-2px);
  box-shadow: 0 6px 16px rgba(0, 0, 0, 0.2);
}

.chat-icon {
  font-weight: 700;
  font-size: 18px;
  font-family: "Inter", sans-serif;
}

/* Responsive */
@media (min-width: 640px) {
  .comparison-image {
    max-width: 500px;
    padding: 20px 40px;
  }

  .main-headline {
    font-size: 48px;
  }

  .subheading {
    font-size: 20px;
  }

  .savings-text {
    font-size: 20px;
  }

  .cta-buttons {
    flex-direction: row;
    justify-content: center;
  }
}

@media (min-width: 1024px) {
  .main-content {
    padding: 64px 32px;
  }

  .comparison-section {
    margin-bottom: 48px;
  }

  .comparison-image {
    max-width: 600px;
    padding: 24px 48px;
  }

  .main-headline {
    font-size: 60px;
    margin-bottom: 48px;
  }

  .subheading {
    margin-bottom: 48px;
  }

  .savings-text {
    margin-bottom: 64px;
  }
}
</style>
