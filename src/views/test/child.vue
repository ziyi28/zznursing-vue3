<template>
  <button @click="sendMessage">给父组件发消息</button>
</template>

<script setup>
const emit = defineEmits(['message-sent']);
function sendMessage() {
  emit('message-sent', '来自子组件的消息');
}
</script>