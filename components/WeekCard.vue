<template>
  <div class="bg-white rounded-2xl shadow-sm p-6">
    <div class="grid md:grid-cols-2 gap-6 item-center">

      <div>
        <h3 class="text-xl font-semibold mb-3">
          {{ title }}
        </h3>

        <p class="text-gray-700 text-sm/7">
          {{ summary }}
        </p>
      </div>

      <div class="flex flex-col items-center gap-4">
        <div class="relative w-full h-48 max-h-64 rounded-xl overflow-hidden cursor-pointer group"
        @click="$emit('open')">

          <img
            :src="previewImage"
            class="w-full h-full object-cover object-top transition duration-300 group-hover:scale-95"
          />

          <div class="absolute inset-0 bg-gradient-to-b 
                      from-transparent via-transparent to-white">
          </div>

        </div>

        <button
          class="bg-[#1E3A8A] text-white px-4 py-2 rounded-xl hover:bg-[#2563EB] transition"
          @click="$emit('open')"
        >
          Read full post
        </button>
      </div>

    </div>

  </div>
</template>

<script setup lang="ts">
defineProps<{
  title: string
  summary: string
  previewImage: string
}>()
</script>