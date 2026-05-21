<template>
  <div>
    <child @message-sent="handleMessage"></child>
  </div>
</template>

<script setup>
import child from './child.vue';

function handleMessage(message) {
  console.log('接收到了子组件的消息:', message);
}
</script>