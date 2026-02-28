<template>
  <transition name="fade">
    <div
      v-if="isOpen"
      class="fixed inset-0 bg-black/40 backdrop-blur-sm flex items-center justify-center z-50"
      @click.self="close"
    >
      <div
        class="bg-white rounded-2xl p-6 max-w-3xl w-full shadow-xl max-h-[80vh] flex flex-col"
      >
        <div class="sticky top-0 z-10 flex justify-between items-start p-6 border-b">
          <h2 class="text-xl font-semibold">{{ title }}</h2>
          <button
            class="text-gray-500 hover:text-gray-900 transition"
            @click="close"
          >
            ✕
          </button>
        </div>

        <div class="overflow-y-auto p-6">
          <img
            :src="image"
            alt="full post"
            class="w-full rounded-xl"
          />
        </div>

      </div>
    </div>
  </transition>
</template>

<script setup lang="ts">

defineProps<{
  isOpen: boolean;
  title?: string;
  image?: string;
}>();

const emit = defineEmits<{
  (e: "close"): void;
}>();

const close = () => {
  emit("close");
};
</script>

<style>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>