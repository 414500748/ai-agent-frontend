<template>
  <div class="chat-container">
    <div class="chat-header">
      <el-button @click="goBack" type="primary" :icon="ArrowLeft">返回主页</el-button>
      <h2>💕 AI恋爱大师</h2>
      <div class="chat-id">会话ID: {{ chatId }}</div>
    </div>
    
    <div class="chat-messages" ref="messagesContainer">
      <div v-for="(message, index) in messages" :key="index" 
           :class="['message', message.type === 'user' ? 'user-message' : 'ai-message']">
        <div class="message-content">
          <div class="message-text">{{ message.content }}</div>
          <div class="message-time">{{ message.time }}</div>
        </div>
      </div>
      <div v-if="isLoading" class="message ai-message">
        <div class="message-content">
          <div class="typing-indicator">
            <span></span>
            <span></span>
            <span></span>
          </div>
        </div>
      </div>
    </div>
    
    <div class="chat-input">
      <div class="selectors-container">
        <div class="selector-item">
          <label class="selector-label">💬 聊天阶段</label>
          <el-select 
            v-model="selectedStage" 
            placeholder="选择聊天阶段" 
            size="large"
            class="custom-select"
          >
            <el-option
              v-for="stage in stages"
              :key="stage.value"
              :label="stage.label"
              :value="stage.value"
            />
          </el-select>
        </div>
        
        <div class="selector-item">
          <label class="selector-label">🎭 回复风格</label>
          <el-select 
            v-model="selectedStyle" 
            placeholder="选择风格" 
            size="large"
            class="custom-select"
          >
            <el-option
              v-for="style in styleOptions"
              :key="style.value"
              :label="style.label"
              :value="style.value"
            />
          </el-select>
        </div>
      </div>
      <el-input
        v-model="inputMessage"
        placeholder="请输入您想说的话..."
        @keyup.enter="sendMessage"
        :disabled="isLoading"
        size="large"
      >
        <template #append>
          <el-button @click="sendMessage" :disabled="isLoading || !inputMessage.trim()">
            发送
          </el-button>
        </template>
      </el-input>
    </div>
  </div>
</template>

<script>
import { ArrowLeft } from '@element-plus/icons-vue'

export default {
  name: 'LoveApp',
  components: {
    ArrowLeft
  },
  data() {
    return {
      chatId: '',
      messages: [],
      inputMessage: '',
      isLoading: false,
      ArrowLeft,
      selectedStage: 'loveApp-oneStage',
      stages: [
        { value: 'loveApp-oneStage', label: '刚认识 - 开放式提问、轻松话题' },
        { value: 'loveApp-twoStage', label: '初步熟悉 - 适当调侃、分享日常' },
        { value: 'loveApp-threeStage', label: '逐渐升温 - 含蓄关心、轻微暧昧' },
        { value: 'loveApp-fourStage', label: '亲密阶段 - 亲昵称呼、直球表达' }
      ],
      selectedStyle: 'high-EQ',
      styleOptions: [
        { value: 'high-EQ', label: '高情商风格' },
        { value: 'humorous-funny', label: '幽默搞笑风格' },
        { value: 'gentle-considerate', label: '温柔体贴风格' },
        { value: 'ambiguous-tussle', label: '暧昧拉扯风格' }
      ]
    }
  },
  mounted() {
    this.generateChatId()
    this.addWelcomeMessage()
  },
  methods: {
    generateChatId() {
      this.chatId = 'love_' + Date.now() + '_' + Math.random().toString(36).substr(2, 9)
    },
    
    addWelcomeMessage() {
      this.messages.push({
        type: 'ai',
        content: '你好！我是AI恋爱大师，我会根据您的问题，给出不同风格的回复，助您早日脱单～',
        time: this.getCurrentTime()
      })
    },
    
    getCurrentTime() {
      return new Date().toLocaleTimeString('zh-CN', { 
        hour: '2-digit', 
        minute: '2-digit' 
      })
    },
    
    async sendMessage() {
      if (!this.inputMessage.trim() || this.isLoading) return
      
      const userMessage = this.inputMessage.trim()
      this.messages.push({
        type: 'user',
        content: userMessage,
        time: this.getCurrentTime()
      })
      
      this.inputMessage = ''
      this.isLoading = true
      this.scrollToBottom()
      
      // 创建AI消息对象
      let aiMessage = {
        type: 'ai',
        content: '',
        time: this.getCurrentTime()
      }
      this.messages.push(aiMessage)
      this.isLoading = false
      
      try {
        const response = await fetch(
          `http://localhost:8123/api/ai/love_app/chat/sse?message=${encodeURIComponent(userMessage)}&chatId=${this.chatId}&stage=${this.selectedStage}&style=${this.selectedStyle}`,
          {
            method: 'GET',
            headers: {
              'Accept': 'text/event-stream',
              'Cache-Control': 'no-cache'
            }
          }
        )
        
        if (!response.ok) {
          throw new Error('网络请求失败')
        }
        
        const reader = response.body.getReader()
        const decoder = new TextDecoder()
        let buffer = '' // 添加缓冲区处理不完整的数据块
        
        while (true) {
          const { done, value } = await reader.read()
          if (done) break
          
          const chunk = decoder.decode(value, { stream: true })
          buffer += chunk // 将新数据添加到缓冲区
          console.log('收到数据块:', chunk)
          
          // 按行分割处理完整的行
          const lines = buffer.split('\n')
          buffer = lines.pop() || '' // 保留最后一个可能不完整的行
          
          for (const line of lines) {
            const trimmedLine = line.trim()
            
            // 解析 data: 格式的数据
            if (trimmedLine.startsWith('data:')) {
              const data = trimmedLine.slice(5).trim() // 移除 'data:' 前缀并去除首尾空格
              
              // 跳过空数据和结束标记
              if (data && data !== '[DONE]') {
                aiMessage.content += data
                this.$forceUpdate()
                this.scrollToBottom()
              }
            }
          }
        }
        
        // 处理缓冲区中剩余的数据
        if (buffer.trim()) {
          const trimmedLine = buffer.trim()
          if (trimmedLine.startsWith('data:')) {
            const data = trimmedLine.slice(5).trim()
            if (data && data !== '[DONE]') {
              aiMessage.content += data
              this.$forceUpdate()
              this.scrollToBottom()
            }
          }
        }
      } catch (error) {
        console.error('发送消息失败:', error)
        aiMessage.content = '抱歉，发生了错误，请稍后重试。'
        this.$forceUpdate()
      }
      
      this.scrollToBottom()
    },
    
    scrollToBottom() {
      this.$nextTick(() => {
        const container = this.$refs.messagesContainer
        if (container) {
          container.scrollTop = container.scrollHeight
        }
      })
    },
    
    goBack() {
      this.$router.push('/')
    }
  }
}
</script>

<style scoped>
.chat-container {
  height: 100vh;
  display: flex;
  flex-direction: column;
  background-color: #f8f9fa;
}

.chat-header {
  background: linear-gradient(135deg, #ff6b9d, #ff8e8e);
  color: white;
  padding: 20px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}

.chat-header h2 {
  margin: 0;
  font-size: 1.5rem;
}

.chat-id {
  font-size: 0.9rem;
  opacity: 0.8;
}

.chat-messages {
  flex: 1;
  overflow-y: auto;
  padding: 20px;
  background: linear-gradient(to bottom, #ffeef0, #fff5f5);
}

.message {
  margin-bottom: 20px;
  display: flex;
}

.user-message {
  justify-content: flex-end;
}

.ai-message {
  justify-content: flex-start;
}

.message-content {
  max-width: 70%;
  padding: 15px 20px;
  border-radius: 20px;
  position: relative;
}

.user-message .message-content {
  background: linear-gradient(135deg, #667eea, #764ba2);
  color: white;
  border-bottom-right-radius: 5px;
}

.ai-message .message-content {
  background: white;
  color: #333;
  border-bottom-left-radius: 5px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}

.message-text {
  line-height: 1.6;
  word-wrap: break-word;
  white-space: pre-wrap;
}

.message-time {
  font-size: 0.8rem;
  opacity: 0.7;
  margin-top: 8px;
  text-align: right;
}

.ai-message .message-time {
  text-align: left;
}

.typing-indicator {
  display: flex;
  align-items: center;
  gap: 4px;
}

.typing-indicator span {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background-color: #ccc;
  animation: typing 1.4s infinite ease-in-out;
}

.typing-indicator span:nth-child(1) { animation-delay: -0.32s; }
.typing-indicator span:nth-child(2) { animation-delay: -0.16s; }

@keyframes typing {
  0%, 80%, 100% { transform: scale(0); }
  40% { transform: scale(1); }
}

.chat-input {
  padding: 20px;
  background: white;
  border-top: 1px solid #eee;
}

.selectors-container {
  display: flex;
  gap: 20px;
  margin-bottom: 15px;
  flex-wrap: wrap;
}

.selector-item {
  flex: 1;
  min-width: 200px;
}

.selector-label {
  display: block;
  font-size: 14px;
  font-weight: 600;
  color: #333;
  margin-bottom: 8px;
  background: linear-gradient(135deg, #ff6b9d, #ff8e8e);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.custom-select {
  width: 100%;
}

.custom-select :deep(.el-input__wrapper) {
  border-radius: 12px;
  border: 2px solid #f0f0f0;
  transition: all 0.3s ease;
  background: linear-gradient(135deg, #ffeef0, #fff5f5);
  box-shadow: 0 2px 8px rgba(255, 107, 157, 0.1);
}

.custom-select :deep(.el-input__wrapper:hover) {
  border-color: #ff8e8e;
  box-shadow: 0 4px 12px rgba(255, 107, 157, 0.2);
}

.custom-select :deep(.el-input__wrapper.is-focus) {
  border-color: #ff6b9d;
  box-shadow: 0 0 0 3px rgba(255, 107, 157, 0.1);
}

.custom-select :deep(.el-input__inner) {
  color: #333;
  font-weight: 500;
}

.custom-select :deep(.el-select__placeholder) {
  color: #999;
  font-style: italic;
}

@media (max-width: 768px) {
  .selectors-container {
    flex-direction: column;
    gap: 15px;
  }
  
  .selector-item {
    min-width: unset;
  }
}
</style>
