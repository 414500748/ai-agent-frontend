<template>
  <div class="chat-container">
    <div class="chat-header">
      <el-button @click="goBack" type="primary" :icon="ArrowLeft">返回主页</el-button>
      <h2>🤖 AI超级智能体</h2>
      <div class="status">智能助手在线</div>
    </div>
    
    <div class="chat-messages" ref="messagesContainer">
      <div v-for="(message, index) in messages" :key="index" 
           :class="['message', message.type === 'user' ? 'user-message' : message.type === 'thinking' ? 'thinking-message' : 'ai-message', message.isError ? 'error-message' : '']">
        <div class="message-content">
          <div v-if="message.type === 'ai' && message.outputIndex" class="output-header">
            <span class="output-label">输出 {{ message.outputIndex }}</span>
          </div>
          <div v-if="message.type === 'thinking' && message.outputIndex" class="output-header">
            <span class="output-label thinking-label">思考 {{ message.outputIndex }} →</span>
          </div>
          <div v-if="message.type === 'ai' && message.outputIndex > 0 && messages[index-1] && messages[index-1].type === 'thinking' && messages[index-1].outputIndex === message.outputIndex" class="thinking-connector">
             <span class="connector-arrow">↓</span>
           </div>
          <div class="message-text" v-if="message.type === 'ai' || message.type === 'thinking'" v-html="renderMarkdown(message.content)"></div>
          <div class="message-text" v-else>{{ message.content }}</div>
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
      <el-input
        v-model="inputMessage"
        placeholder="请输入您的问题..."
        @keyup.enter="sendMessage"
        :disabled="isLoading"
        size="large"
      >
        <template #append>
          <el-button 
            v-if="isLoading" 
            @click="stopChat" 
            type="danger"
            :icon="VideoPause"
          >
            停止
          </el-button>
          <el-button 
            v-else 
            @click="sendMessage" 
            :disabled="!inputMessage.trim()"
          >
            发送
          </el-button>
        </template>
      </el-input>
    </div>
  </div>
</template>

<script>
import { ArrowLeft, VideoPause } from '@element-plus/icons-vue'

export default {
  name: 'ManusApp',
  components: {
    ArrowLeft
  },
  data() {
    return {
      messages: [],
      inputMessage: '',
      isLoading: false,
      ArrowLeft,
      VideoPause,
      abortController: null,
      currentSessionId: null,
      currentThinkingIndex: 0 // 添加当前思考索引到data中
    }
  },
  mounted() {
    this.addWelcomeMessage()
  },
  methods: {
    addWelcomeMessage() {
      this.messages.push({
        type: 'ai',
        content: '你好！我是AI超级智能体，可以帮助您解答各种问题，处理多种任务。请告诉我您需要什么帮助？',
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
      
      // 创建新的 AbortController 用于中断请求
      this.abortController = new AbortController()
      
      // 生成会话ID
      this.currentSessionId = Date.now().toString()
      
      let outputIndex = 1
      let currentThinkingIndex = 0 // 跟踪当前思考消息的索引
      
      try {
        const response = await fetch(
          `http://localhost:8123/api/ai/manus/chat?message=${encodeURIComponent(userMessage)}`,
          {
            method: 'GET',
            headers: {
              'Accept': 'text/event-stream',
              'Cache-Control': 'no-cache'
            },
            signal: this.abortController.signal
          }
        )
        
        if (!response.ok) {
          throw new Error('网络请求失败')
        }
        
        const reader = response.body.getReader()
        const decoder = new TextDecoder()
        let buffer = '' // 用于缓存数据
        
        while (true) {
          const { done, value } = await reader.read()
          if (done) break
          
          const chunk = decoder.decode(value, { stream: true })
          buffer += chunk
          
          // 按双换行符分割完整的SSE消息
          const messages = buffer.split('\n\n')
          
          // 保留最后一个可能不完整的消息
          buffer = messages.pop() || ''
          
          // 处理完整的消息
          for (const message of messages) {
            if (message.trim()) {
              const lines = message.split('\n')
              let messageData = ''
              
              for (const line of lines) {
                const trimmedLine = line.trim()
                
                // 解析 data: 格式的数据
                if (trimmedLine.startsWith('data:')) {
                  const data = trimmedLine.slice(5).trim()
                  if (data && data !== '') {
                    messageData += data
                  }
                }
              }
              
              // 如果有完整的消息数据，创建AI消息
              if (messageData) {
                
                // 尝试解析 BaseResponse 格式
                let content = messageData
                let isError = false
                let messageType = 'ai' // 默认AI回复类型
                let isThinking = false // 是否是思考过程
                
                try {
                  const response = JSON.parse(messageData)
                  
                  // 检查是否是 BaseResponse 格式
                  if (response && typeof response === 'object' && 'code' in response) {
                    if (response.code === 0) {
                      // 成功响应，使用 data 字段的内容
                      content = response.data || response.message || '操作成功'
                      
                      // 根据type字段判断是AI回复还是思考过程
                      if (response.type === 1) {
                        messageType = 'thinking'
                        isThinking = true
                      }
                    } else {
                      // 错误响应，显示错误信息
                      content = `❌ 错误 (${response.code}): ${response.message || '未知错误'}`
                      isError = true
                    }
                  } else {
                    // 不是标准的 BaseResponse 格式，直接使用原始数据
                    content = messageData
                  }
                } catch (e) {
                  // JSON 解析失败，直接使用原始数据
                  content = messageData
                }
                
                let messageOutputIndex = 0
                
                // 根据消息类型设置输出索引
                if (messageType === 'thinking') {
                  // 思考消息使用当前的outputIndex，但不递增
                  messageOutputIndex = outputIndex
                  currentThinkingIndex = outputIndex
                } else if (messageType === 'ai') {
                  // AI输出消息，如果前面有思考消息，使用相同的索引
                  if (currentThinkingIndex > 0) {
                    messageOutputIndex = currentThinkingIndex
                    currentThinkingIndex = 0 // 重置思考索引
                  } else {
                    messageOutputIndex = outputIndex
                  }
                  outputIndex++ // 只有AI输出消息才递增主索引
                }
                
                const aiMessage = {
                  type: messageType,
                  content: content,
                  time: this.getCurrentTime(),
                  outputIndex: messageOutputIndex,
                  isError: isError,
                  isThinking: isThinking
                }
                this.messages.push(aiMessage)
                this.$forceUpdate()
                this.scrollToBottom()
              }
            }
          }
        }
        
        // 处理最后剩余的数据
        if (buffer.trim()) {
          const lines = buffer.split('\n')
          let messageData = ''
          
          for (const line of lines) {
            const trimmedLine = line.trim()
            if (trimmedLine.startsWith('data:')) {
              const data = trimmedLine.slice(5).trim()
              if (data && data !== '') {
                messageData += data
              }
            }
          }
          
          if (messageData) {
            
            // 尝试解析 BaseResponse 格式
            let content = messageData
            let isError = false
            let messageType = 'ai' // 默认AI回复类型
            let isThinking = false // 是否是思考过程
            
            try {
              const response = JSON.parse(messageData)
              
              // 检查是否是 BaseResponse 格式
              if (response && typeof response === 'object' && 'code' in response) {
                if (response.code === 0) {
                  // 成功响应，使用 data 字段的内容
                  content = response.data || response.message || '操作成功'
                  
                  // 根据type字段判断是AI回复还是思考过程
                  if (response.type === 1) {
                    messageType = 'thinking'
                    isThinking = true
                  }
                } else {
                  // 错误响应，显示错误信息
                  content = `❌ 错误 (${response.code}): ${response.message || '未知错误'}`
                  isError = true
                }
              } else {
                // 不是标准的 BaseResponse 格式，直接使用原始数据
                content = messageData
              }
            } catch (e) {
              // JSON 解析失败，直接使用原始数据
              content = messageData
            }
            
            let messageOutputIndex = 0
            
            // 根据消息类型设置输出索引
            if (messageType === 'thinking') {
              // 思考消息使用当前的outputIndex，但不递增
              messageOutputIndex = outputIndex
              currentThinkingIndex = outputIndex
            } else if (messageType === 'ai') {
              // AI输出消息，如果前面有思考消息，使用相同的索引
              if (currentThinkingIndex > 0) {
                messageOutputIndex = currentThinkingIndex
                currentThinkingIndex = 0 // 重置思考索引
              } else {
                messageOutputIndex = outputIndex
              }
              outputIndex++ // 只有AI输出消息才递增主索引
            }
            
            const aiMessage = {
              type: messageType,
              content: content,
              time: this.getCurrentTime(),
              outputIndex: messageOutputIndex,
              isError: isError,
              isThinking: isThinking
            }
            this.messages.push(aiMessage)
            this.$forceUpdate()
            this.scrollToBottom()
          }
        }
      } catch (error) {
        console.error('发送消息失败:', error)
        // 如果是用户主动中断，不显示错误消息
        if (error.name !== 'AbortError') {
          const errorMessage = {
            type: 'ai',
            content: '抱歉，发生了错误，请稍后重试。',
            time: this.getCurrentTime(),
            outputIndex: 1
          }
          this.messages.push(errorMessage)
          this.$forceUpdate()
        }
      } finally {
        this.isLoading = false
        this.abortController = null
      }
      
      this.scrollToBottom()
    },
    
    async stopChat() {
      if (!this.isLoading || !this.currentSessionId) return
      
      try {
        // 1. 中断当前的 fetch 请求
        if (this.abortController) {
          this.abortController.abort()
        }
        
        // 2. 调用后端停止接口
        const response = await fetch(
          `http://localhost:8123/api/ai/manus/chat/stop?sessionId=${this.currentSessionId}`,
          {
            method: 'GET',
            headers: {
              'Accept': 'application/json'
            }
          }
        )
        
        if (response.ok) {
          const result = await response.json()
        }
        
      } catch (error) {
        console.error('停止AI输出失败:', error)
      } finally {
        this.isLoading = false
        this.abortController = null
        this.currentSessionId = null
      }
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
    },
    
    renderMarkdown(text) {
      if (!text) return ''
      
      let html = text
        // 首先处理各种换行符格式
        .replace(/\\\\n/g, '\n')  // 处理双反斜杠换行符 \\n -> \n
        .replace(/\\n/g, '\n')    // 处理转义的换行符 \n -> \n
        .replace(/\r\n/g, '\n')   // 处理Windows换行符
        .replace(/\r/g, '\n')     // 处理Mac换行符
        
        // 处理JSON格式化（简单处理大括号内容）
        .replace(/(\{[^}]*\})/g, (match) => {
          try {
            const obj = JSON.parse(match)
            return '<pre class="json-block">' + JSON.stringify(obj, null, 2) + '</pre>'
          } catch (e) {
            return '<code class="json-raw">' + match + '</code>'
          }
        })
        
        // 处理标题
        .replace(/^### (.*$)/gm, '<h3 class="md-h3">$1</h3>')
        .replace(/^## (.*$)/gm, '<h2 class="md-h2">$1</h2>')
        .replace(/^# (.*$)/gm, '<h1 class="md-h1">$1</h1>')
        
        // 处理粗体
        .replace(/\*\*(.*?)\*\*/g, '<strong class="md-bold">$1</strong>')
        
        // 处理Markdown链接 [文本](URL) - 只显示文本，点击文本跳转
        .replace(/\[([^\]]+)\]\(([^)]+)\)/g, '<a href="$2" target="_blank" class="md-link">$1</a>')
        
        // 处理纯文本URL，但排除已经在HTML标签内的URL
        .replace(/(?<!href=["'])(https?:\/\/[^\s<>"']+)(?!["'][^>]*>)/g, '<a href="$1" target="_blank" class="md-link">$1</a>')
        
        // 处理列表项
        .replace(/^- (.*$)/gm, '<li class="md-li">$1</li>')
        .replace(/^  - (.*$)/gm, '<li class="md-li-sub">$1</li>')
        
        // 处理数字列表 - 保持原始序号
        .replace(/^(\d+\. .*$)/gm, '<div class="md-ol-li">$1</div>')
        
        // 处理段落分隔（双换行）
        .replace(/\n\n/g, '</p><p class="md-p">')
        
        // 处理单个换行
        .replace(/\n/g, '<br>')
      
      // 包装段落
      if (html.includes('<p class="md-p">')) {
        html = '<p class="md-p">' + html + '</p>'
      }
      
      // 包装列表项
      html = html.replace(/((<li class="md-li">.*?<\/li>\s*)+)/g, '<ul class="md-ul">$1</ul>')
      html = html.replace(/((<li class="md-li-sub">.*?<\/li>\s*)+)/g, '<ul class="md-ul-sub">$1</ul>')
      // 数字列表不需要包装，因为已经是独立的div
      
      return html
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
  background: linear-gradient(135deg, #4facfe, #00f2fe);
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

.status {
  font-size: 0.9rem;
  opacity: 0.8;
}

.chat-messages {
  flex: 1;
  overflow-y: auto;
  padding: 20px;
  background: linear-gradient(to bottom, #e8f4fd, #f0f8ff);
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
  overflow-wrap: break-word;
  word-break: break-word;
  overflow: auto;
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

/* 当有思考消息后的输出消息样式 */
.message:has(+ .message .thinking-message) .ai-message .message-content {
  border-top-left-radius: 0;
}

.thinking-message .message-content {
  background: linear-gradient(135deg, #f8f9fa, #e9ecef);
  color: #495057;
  border-bottom-left-radius: 5px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  border-left: 4px solid #ffc107;
  margin-bottom: 5px; /* 减少与输出消息之间的间距 */
}

.error-message .message-content {
  background: #fee;
  border-left: 4px solid #e74c3c;
  color: #c0392b;
}

.error-message .output-label {
  background-color: #ffeaea;
  color: #e74c3c;
  border-color: #f5b7b1;
}

.message-text {
  line-height: 1.6;
  word-wrap: break-word;
  word-break: break-word;
  white-space: pre-wrap;
  overflow-wrap: break-word;
  max-width: 100%;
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

/* JSON 格式化样式 */
.json-block {
  background-color: #f4f4f4;
  border: 1px solid #ddd;
  border-radius: 4px;
  padding: 10px;
  margin: 8px 0;
  font-family: 'Courier New', monospace;
  font-size: 0.9rem;
  overflow-x: auto;
  white-space: pre;
  max-width: 100%;
}

.json-raw {
  background-color: #f8f8f8;
  border: 1px solid #e0e0e0;
  border-radius: 3px;
  padding: 2px 4px;
  font-family: 'Courier New', monospace;
  font-size: 0.9rem;
}

/* Markdown 样式 */
.message-text .md-h1 {
  font-size: 1.6rem;
  font-weight: bold;
  margin: 16px 0 12px 0;
  color: #2c3e50;
  border-bottom: 2px solid #3498db;
  padding: 8px 0;
  text-align: left;
  border-left: 4px solid #3498db;
  padding-left: 12px;
}

.message-text .md-h2 {
  font-size: 1.4rem;
  font-weight: bold;
  margin: 14px 0 10px 0;
  color: #34495e;
  border-bottom: 1px solid #bdc3c7;
  padding: 6px 0;
  text-align: left;
  border-left: 3px solid #6c757d;
  padding-left: 10px;
}

.message-text .md-h3 {
  font-size: 1.2rem;
  font-weight: bold;
  margin: 12px 0 8px 0;
  color: #2c3e50;
  padding: 4px 0;
  text-align: left;
  border-left: 2px solid #95a5a6;
  padding-left: 8px;
}

.message-text .md-bold {
  font-weight: bold;
  color: #2c3e50;
}

.message-text .md-link {
  color: #3498db;
  text-decoration: none;
  border-bottom: 1px solid #3498db;
  transition: all 0.3s ease;
}

.message-text .md-link:hover {
  color: #2980b9;
  border-bottom-color: #2980b9;
  background-color: rgba(52, 152, 219, 0.1);
}

.message-text .md-ul {
  margin: 12px 0;
  padding-left: 0;
  list-style: none;
}

.message-text .md-ul-sub {
  margin: 8px 0;
  padding-left: 20px;
  list-style: none;
}

.message-text .md-ol {
  margin: 12px 0;
  padding-left: 0;
  counter-reset: item;
}

.message-text .md-li {
  margin: 8px 0;
  padding-left: 20px;
  position: relative;
  line-height: 1.6;
}

.message-text .md-li::before {
  content: "•";
  color: #3498db;
  font-weight: bold;
  position: absolute;
  left: 0;
  top: 0;
  font-size: 1.2em;
  line-height: 1.6;
}

.message-text .md-li-sub {
  margin: 6px 0;
  padding-left: 20px;
  position: relative;
  font-size: 0.95rem;
  line-height: 1.5;
}

.message-text .md-li-sub::before {
  content: "◦";
  color: #7f8c8d;
  position: absolute;
  left: 0;
  top: 0;
  line-height: 1.5;
}

.message-text .md-ol-li {
  margin: 8px 0;
  line-height: 1.6;
  padding-left: 0;
  text-align: left;
}

.message-text .md-p {
  margin: 10px 0;
  line-height: 1.7;
  text-align: left;
  padding: 0;
}

/* 用户消息中的Markdown样式调整 */
.user-message .message-text .md-h1,
.user-message .message-text .md-h2,
.user-message .message-text .md-h3,
.user-message .message-text .md-bold {
  color: white;
}

.user-message .message-text .md-h1 {
  border-bottom-color: rgba(255, 255, 255, 0.3);
}

.user-message .message-text .md-h2 {
  border-bottom-color: rgba(255, 255, 255, 0.2);
}

.user-message .message-text .md-link {
  color: rgba(255, 255, 255, 0.9);
  border-bottom-color: rgba(255, 255, 255, 0.5);
}

.user-message .message-text .md-link:hover {
  color: white;
  border-bottom-color: white;
  background-color: rgba(255, 255, 255, 0.1);
}

.user-message .message-text .md-li::before {
  color: rgba(255, 255, 255, 0.8);
}

.user-message .message-text .md-li-sub::before {
  color: rgba(255, 255, 255, 0.6);
}

.user-message .message-text .md-ol-li::before {
  color: rgba(255, 255, 255, 0.8);
}

/* 输出标签样式 */
.output-header {
  margin-bottom: 8px;
  padding-bottom: 5px;
  border-bottom: 1px solid #e0e0e0;
}

.output-label {
  font-size: 0.85rem;
  font-weight: bold;
  color: #3498db;
  background-color: #f8f9fa;
  padding: 2px 8px;
  border-radius: 12px;
  border: 1px solid #e0e0e0;
}

.thinking-label {
  color: #856404;
  background-color: #fff3cd;
  border-color: #ffeaa7;
}

/* 思考到输出的连接符 */
.thinking-connector {
  text-align: center;
  margin: -5px 0 5px 0;
  height: 20px;
  position: relative;
}

.connector-arrow {
  color: #ffc107;
  font-size: 1.2rem;
  font-weight: bold;
  display: inline-block;
  animation: bounce 1s infinite;
}

@keyframes bounce {
  0%, 20%, 50%, 80%, 100% {
    transform: translateY(0);
  }
  40% {
    transform: translateY(-3px);
  }
  60% {
    transform: translateY(-2px);
  }
}
</style>
