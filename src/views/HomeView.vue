<script>
import TheWelcome from '../components/TheWelcome.vue'
// Import Swiper Vue.js components
  import { Swiper, SwiperSlide } from 'swiper/vue';

  // Import Swiper styles
  import 'swiper/css';

  import 'swiper/css/pagination';
  import 'swiper/css/navigation';

  // import required modules
  import { Autoplay, Pagination, Navigation } from 'swiper/modules';

  export default {
    components: {
      Swiper,
      SwiperSlide,
    },
    setup() {
      return {
        modules: [Autoplay, Pagination, Navigation],
      };
    },
  };
</script>


<template>
<nav class="w-[100%] h-[40px] bg-[#f0f2f5]">
  <div class="flex items-centr justify-between">
    <div class="flex items-centr gap-[20px] pl-[142px]">
      <div>
      <i class="fa-solid fa-location-dot"></i>
      <span>Poytug</span>
      <i class="fa-solid fa-chevron-down"></i>
      </div>
      <span>Topshirish funksiyalari</span>
    </div>
 <div class="flex items-centr gap-[10px] pr-[350px]">
  <span class="text-[#7f4dff]">Sotuv bo'lish</span>
  <div class="w-[2px] h-[20px] bg-[#dee0e5]">

  </div>
  <span class="text-[#7f4dff] text-[14px]">Topshirish Punkitlari ochish</span>
  <span class="">Savol-javob</span>
  <span>Buyurtmalarim</span>
  <div class=""></div>
  <span>O'zbekcha</span>
 </div>
 </div>
</nav>
<div class="p-[50px] ml-[95px] rounded-none-[50px]"><img src="/public/Uzum-Market-Logo.png" alt="" width="215" height="32">
  <img class="ml-[280px] mt-[-40px]" src="/public/Screenshot 2026-12-15 164606.png" alt="">
    <img class="ml-[800px] mt-[-40px]" src="/public/Screenshot 2026-12-15 164828.png" alt="">
    <div class="flex">
    <img src="/public/Screenshot 2026-12-15 165225.png" alt="">
    <img class="ml-[40px]" src="/public/Screenshot 2026-12-15 165300.png" alt="">
    <img src="/public/Screenshot 2026-12-15 165442.png" alt="">
    <img src="/public/Screenshot 2026-12-15 165452.png" alt="">
    <img src="/public/Screenshot 2026-12-15 165512.png" alt="">
    <img src="/public/Screenshot 2026-12-15 165523.png" alt="">
    <img src="/public/Screenshot 2026-12-15 165627.png" alt="">
    </div>
</div>
<div>
  <span></span>
</div>
<swiper
    :spaceBetween="30"
    :centeredSlides="true"
    :autoplay="{
      delay: 2500,
      disableOnInteraction: false,
    }"
    :pagination="{
      clickable: true,
    }"
    :navigation="true"
    :modules="modules"
    class="mySwiper"
  >
    <swiper-slide><img src="/public/original (5).webp" alt=""></swiper-slide>
    <swiper-slide><img src="/public/original (6).webp" alt=""></swiper-slide><swiper-slide><img src="/public/cvm_creative_1920.webp" alt=""></swiper-slide>
    <swiper-slide><img src="/public/original.webp" alt=""></swiper-slide><swiper-slide><img src="/public/original (1).webp" alt=""></swiper-slide>
    <swiper-slide><img src="/public/original (2).webp" alt=""></swiper-slide><swiper-slide><img src="/public/original (3).webp" alt=""></swiper-slide>
    <swiper-slide><img src="/public/original (4).webp" alt=""></swiper-slide><swiper-slide><img src="/public/Screenshot 2026-12-10 171805.png" alt=""></swiper-slide>
  </swiper>
  <div class="bg-[#efefef] w-[238px] h-[60px]"><img src="/public/39b72f71-784c-4a23-94b5-827adbf2e6b7.png" alt=""><span>Elektronika</span></div>
  <div class="bg-[#efefef] w-[238px] h-[60px]"><img src="/public/2562a877-f555-4b00-b99d-dc8d262268ce.png" alt=""><span>Har kuni uchun</span></div>
  <div class="bg-[#efefef] w-[238px] h-[60px]"><img src="/public/61312fa1aa6ce-61312fa1aa6d0-61312fa1aa6d1-61312fa1aa6d2.jpg" alt=""><span>Moda</span></div>
  <div class="bg-[#efefef] w-[238px] h-[60px]"><img src="/public/b405dd7a-18e4-4f42-9b9e-ba2cf60394c2.png" alt=""><span>Yangi yil chegirmalari</span></div>
  <div class="bg-[#efefef] w-[238px] h-[60px]"><img src="/public/b3858ca3-ae2a-4fda-930f-5fbb0c68f70c.png" alt=""><span>Bolalar uchun</span></div>
</template>
<style>
#app {
  height: 100%;
}
html,
body {
  position: relative;
  height: 100%;
}

body {

  font-family:
    Helvetica Neue,
    Helvetica,
    Arial,
    sans-serif;
  font-size: 14px;
  color: #fff;
  margin: 0;
  padding: 0;
}

.swiper {
  width: 85%;
  height: 60%;
}

.swiper-slide {
  text-align: center;
  font-size: 18px;
  background: #444;

  /* Center slide text vertically */
  display: flex;
  justify-content: center;
  align-items: center;
}

.swiper-slide img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
}

</style> -->