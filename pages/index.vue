<template>
  <div class="bg-gray-50 text-gray-900 font-serif">
    <Navbar />

    <section 
      id="intro" 
      class="min-h-[calc(60vh-4rem)] flex items-center justify-center 
            py-20 bg-gradient-to-bl from-[#1E3A8A] to-[#2563EB] text-center"
    >
      <div class="bg-white/90 backdrop-blur-md 
                  max-w-3xl w-[90%] 
                  rounded-2xl shadow-xl 
                  p-10 md:p-14">

        <h1 class="text-3xl md:text-4xl font-bold text-gray-900 mb-6 ">
          More Than Three Ways To Survive In a Digital Ethics World
        </h1>

        <p class="text-gray-700 text-lg leading-relaxed">
          The ISTA 161 course explored ethics in the contemporary world, with a particular 
          focus on the data life cycle. We examined how data is collected, processed, stored, 
          shared, and ultimately discarded.
        </p>

        <p class="text-gray-700 text-lg leading-relaxed mt-4">
         One of the main insights is that data is never neutral. Consequently, we analyzed the 
         responsibilities and risks associated with data systems. We reflected on new knowledge alongside 
         our own experiences during weekly primary and secondary posts.
        </p>

        <p class="text-gray-900 font-medium mt-6">
          This portfolio presents my primary posts.
        </p>

      </div>
    </section>

    <section id="weeks" class="py-20">
      <div class="max-w-6xl mx-auto px-6 space-y-12 gap-8">

      <WeekCard
        v-for="week in weeks"
        :key="week.id"
        :title="week.title"
        :summary="week.summary"
        :previewImage="week.previewImage"
        @open="openModal(week)"
      />

      <Modal
        v-if="selectedWeek"
        :isOpen="!!selectedWeek"
        :title="selectedWeek.title"
        :image="selectedWeek.full"
        @close="selectedWeek = null"
      />

    </div>
    </section>

    <section id="conclusion"  class="min-h-[calc(60vh-4rem)] flex justify-center items-center py-20 bg-gradient-to-bl from-[#2563EB] to-[#1E3A8A] text-center">
      <div class="bg-white/90 backdrop-blur-md 
                  max-w-3xl w-[90%] 
                  rounded-2xl shadow-xl 
                  p-10 md:p-14">

        <p class="text-gray-700 text-lg leading-relaxed">
          The ISTA 161 course provides essential ethical foundations for navigating the complexities of the information age.
          Ethical awareness empowers us to act thoughtfully within these systems.
          The more consciously we engage with data systems, the more responsibly we shape the world around us.
        </p>

        <p class="text-gray-900 font-medium mt-6">
          Learn ethics. Act responsibly. Shape the future.
        </p>

      </div>
    </section>
    <footer class="w-full sticky bottom-0 bg-white/90 opacity-90 h-[10%] flex items-center justify-start flex-cols-2">
      <div class="text-gray-700 text-sm leading-relaxed ml-5">
        <p>Sofiya Sinitsina</p>
        <p>sofiyasinitsina@arizona.edu</p>
      </div>
      <div class="flex flex-col ml-5">
        <a href="https://github.com/Sofiya-Sinitsina" target="_blank"><img src="/img/github-logo.png"></a>
      </div>
    </footer>
  </div>
</template>

<script setup lang="ts">
import type { Week } from '~/types/week';
import { ref } from 'vue';

const weeks = ref <Week[]>([
  {
    id: 1,
    title: "Week 1 — Course Introduction; Basics of Ethics and a Digital World ",
    summary: "We discussed two important terms: digitization and digitalization. The first one refers to the convertation of analogue signals to digital. Digitaloization is a global process of shifting from currents systems to digital.",
    previewImage: "/img/w1_pr.png",
    full: "/img/w1.jpg"
  },
  {
    id: 2,
    title: "Week 2 — Introduction to the Data Life Cycle; Acquisition",
    summary: "You cannot start data collection once you think you want to research something. Data collection requires a good planning and strategies for successful result. Be clever, learn more!",
    previewImage: "/img/w2_pr.png",
    full: "/img/w2.jpg"
  },
  {
    id: 3,
    title: "Week 3 — Data Life Cycle: Cleaning",
    summary: "You have collected a fabulous data set and you are on fire by thoughts about future analysis. Unfortunately, you noticed weird patterns and duplicates. Sad, isn't it? Look at my infographics to know more about data cleaning!",
    previewImage: "/img/w3_pr.png",
    full: "/img/w3_info.png"
  },
  {
    id: 4,
    title: "Week 4 — Data Life Cycle: Use/Reuse",
    summary: "Collecting and cleanning data is not enough. Explore some features of Use and Reuse stage of the data life cycle.",
    previewImage: "/img/w4_pr.png",
    full: "/img/w4.jpg"
  },
  {
    id: 5,
    title: "Week 5 — Data Life Cycle: Publish",
    summary: "There are rules for publication to make your results accessible and readable too. I have illustrated in this infographic.",
    previewImage: "/img/w5_pr.png",
    full: "/img/w5_info.png"
  },
  {
    id: 6,
    title: "Week 6 — Data Life Cycle: Preserve & Destroy",
    summary: "Do not forget about last but not less significant stage! Sanitize your resources correctly!",
    previewImage: "/img/w6_pr.png",
    full: "/img/w6.jpg"
  },
])

const selectedWeek = ref<Week | null>(null)

const openModal = (week: Week) => {
  selectedWeek.value = week
}
</script>