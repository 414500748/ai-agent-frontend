<template>
  <div class="home-container">
    <div class="header">
      <h1>AI智能体应用中心</h1>
      <p>选择您想要使用的AI应用</p>
    </div>
    
    <div class="app-grid">
      <div class="app-card" @click="goToApp('/love-app')">
        <div class="app-icon">💕</div>
        <h3>AI恋爱大师</h3>
        <p>专业的恋爱咨询和情感建议</p>
      </div>
      
      <div class="app-card" @click="goToApp('/manus-app')">
        <div class="app-icon">🤖</div>
        <h3>AI超级智能体</h3>
        <p>全能AI助手，解答各种问题</p>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Home',
  methods: {
    goToApp(path) {
      this.$router.push(path)
    }
  }
}
</script>

<style scoped>
.home-container {
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 20px;
}

.header {
  text-align: center;
  color: white;
  margin-bottom: 60px;
}

.header h1 {
  font-size: 3rem;
  margin-bottom: 10px;
  font-weight: 300;
}

.header p {
  font-size: 1.2rem;
  opacity: 0.9;
}

.app-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 30px;
  max-width: 800px;
  width: 100%;
}

.app-card {
  background: white;
  border-radius: 20px;
  padding: 40px 30px;
  text-align: center;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
}

.app-card:hover {
  transform: translateY(-10px);
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.2);
}

.app-icon {
  font-size: 4rem;
  margin-bottom: 20px;
}

.app-card h3 {
  font-size: 1.5rem;
  margin-bottom: 15px;
  color: #333;
}

.app-card p {
  color: #666;
  line-height: 1.6;
}
</style>