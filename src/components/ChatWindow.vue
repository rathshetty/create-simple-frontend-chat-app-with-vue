<template>
  <div class="chat-window">
    <div class="messages">
      <div v-for="(message, index) in messages" :key="index" class="message">
        {{ message }}
      </div>
    </div>
    <input v-model="newMessage" @keyup.enter="sendMessage" placeholder="Type a message..." />
  </div>
</template>

<script>
export default {
  name: 'ChatWindow',
  data() {
    return {
      messages: [],
      newMessage: ''
    };
  },
  methods: {
    sendMessage() {
      if (this.newMessage.trim() !== '') {
        this.messages.push(this.newMessage.trim());
        this.newMessage = '';
      }
    }
  }
};
</script>

<style scoped>
.chat-window {
  border: 1px solid #ccc;
  padding: 10px;
  width: 300px;
  margin: 0 auto;
}
.messages {
  height: 200px;
  overflow-y: auto;
  border-bottom: 1px solid #ccc;
  margin-bottom: 10px;
}
.message {
  padding: 5px;
  border-bottom: 1px solid #eee;
}
input {
  width: 100%;
  padding: 5px;
  box-sizing: border-box;
}
</style>