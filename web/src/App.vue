<script setup lang="ts">
import { onMounted, ref } from 'vue'
import HelloWorld from './components/HelloWorld.vue'
import { pb } from './lib/pocketbase'

const pbStatus = ref<'checking' | 'online' | 'offline'>('checking')

onMounted(async () => {
  try {
    await pb.health.check()
    pbStatus.value = 'online'
  } catch {
    pbStatus.value = 'offline'
  }
})
</script>

<template>
  <HelloWorld />
  <p class="pb-status" :data-status="pbStatus">
    PocketBase:
    {{ pbStatus === 'checking' ? 'memeriksa…' : pbStatus === 'online' ? 'terhubung' : 'tidak terhubung' }}
  </p>
</template>

<style scoped>
.pb-status {
  margin: 1rem 0 2rem;
  text-align: center;
  font-size: 0.9rem;
  color: #666;
}

.pb-status[data-status='online'] {
  color: #2e7d32;
}

.pb-status[data-status='offline'] {
  color: #c62828;
}
</style>
