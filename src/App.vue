<template>
  <div class="bg-gradient-to-b from-gray-900 via-gray-800 to-black text-white scroll-smooth">

    <!-- Navbar -->
    <nav class="fixed w-full bg-black/70 backdrop-blur-md shadow-lg z-50">
      <div class="max-w-7xl mx-auto px-6 py-4 flex justify-between items-center">
        <h1 class="text-2xl font-bold text-yellow-400 tracking-wider">
          🚗 Elite Auto Detail
        </h1>

        <div class="space-x-6 hidden md:flex">
          <a href="#home" class="nav-link">Home</a>
          <a href="#about" class="hover:text-yellow-400 transition">About</a>
          <a href="#services" class="nav-link">Services</a>
          <a href="#pricing" class="nav-link">Pricing</a>
          <a href="#gallery" class="nav-link">Gallery</a>
          <a href="#contact" class="nav-link">Contact</a>
          <a href="#feedback" class="nav-link">Feedback</a>

        </div>

        <button @click="toggleMenu" class="md:hidden text-yellow-400 text-2xl">
          ☰
        </button>
      </div>

      <!-- Mobile -->
      <div v-if="menuOpen" class="md:hidden bg-black px-6 pb-4 space-y-3 cursor-pointer">
        <a href="#home" class="block nav-link">Home</a>
        <a href="#about" class="block">About</a>
        <a href="#services" class="block nav-link">Services</a>
        <a href="#pricing" class="block nav-link">Pricing</a>
        <a href="#gallery" class="block nav-link">Gallery</a>
        <a href="#contact" class="block nav-link">Contact</a>
      </div>
      <!-- <a href="#about" @click="toggleMenu" class="block">About</a> -->
    </nav>

    <!-- Hero -->
    <section id="home" class="h-screen bg-cover bg-center flex items-center justify-center text-center"
      style="background-image: url('https://images.unsplash.com/photo-1492144534655-ae79c964c9d7');">

      <div class="bg-black/70 p-12 rounded-3xl backdrop-blur-md shadow-2xl">
        <h2 class="text-5xl md:text-7xl font-extrabold mb-6 text-yellow-400">
          Premium Car Detailing
        </h2>

        <p class="mb-8 text-lg text-gray-300">
          Restore • Protect • Shine
        </p>

        <div class="flex flex-wrap justify-center gap-4">
          <a href="#contact"
            class="bg-yellow-500 hover:bg-yellow-400 text-black px-8 py-3 rounded-full font-bold transition">
            Book Now
          </a>

          <a href="#services"
            class="border-2 border-yellow-400 px-8 py-3 rounded-full hover:bg-yellow-400 hover:text-black transition">
            View Services
          </a>
        </div>
      </div>
    </section>

    <!-- About Section -->
    <section id="about" class="animate-on-scroll py-16 sm:py-20 bg-black px-6">
      <section id="about" class="py-16 sm:py-20 bg-black px-6">

        <div class="max-w-4xl mx-auto text-center">

          <h2 class="text-2xl sm:text-3xl md:text-4xl font-bold text-yellow-400 mb-8">
            About Elite Auto Detail
          </h2>

          <p class="text-gray-300 text-sm sm:text-base md:text-lg leading-relaxed">
            Founded with a passion for automotive excellence, Elite Auto Detail
            specializes in precision interior and exterior detailing.
            We combine professional-grade products with meticulous craftsmanship
            to deliver showroom-quality results for every vehicle.
          </p>

        </div>
      </section>
    </section>

    <!-- Services -->
    <section id="services" class="animate-on-scroll py-20 bg-gradient-to-b from-black to-gray-900">
      <section id="services" class="py-20 bg-gradient-to-b from-black to-gray-900">
        <div class="max-w-7xl mx-auto px-6 text-center">
          <h2 class="text-4xl font-bold text-yellow-400">Our Services</h2>

          <div class="grid md:grid-cols-3 gap-8 mt-12">
            <div v-for="service in services" :key="service.title"
              class="bg-gray-800 p-8 rounded-2xl shadow-lg hover:scale-105 transition">

              <h3 class="text-2xl font-bold mb-4">{{ service.title }}</h3>
              <p class="text-gray-400 mb-6">
                {{ service.description }}
              </p>

              <button
                class="bg-yellow-500 px-6 py-2 rounded-full text-black font-semibold hover:bg-yellow-400 cursor-pointer">
                Get Quote
              </button>
            </div>
          </div>
        </div>
      </section>
    </section>

    <!-- Pricing -->
    <section id="pricing" class="animate-on-scroll py-20 bg-black">
      <section id="pricing" class="py-20 bg-black">
        <div class="max-w-6xl mx-auto px-6 text-center">
          <h2 class="text-4xl font-bold text-yellow-400 mb-12">Pricing Packages</h2>

          <div class="grid md:grid-cols-3 gap-8">
            <div v-for="plan in pricing" :key="plan.name"
              class="bg-gray-900 border border-gray-700 rounded-3xl p-10 hover:border-yellow-400 transition">

              <h3 class="text-2xl font-bold mb-4">{{ plan.name }}</h3>
              <p class="text-5xl font-light mb-6">${{ plan.price }}</p>

              <ul class="text-gray-400 space-y-2 mb-8 text-sm">
                <li v-for="feature in plan.features" :key="feature">
                  ✔ {{ feature }}
                </li>
              </ul>

              <button
                class="w-full border font-bold border-yellow-400 py-3 rounded-full hover:bg-yellow-400 hover:text-black transition cursor-pointer">
                Book Now
              </button>
            </div>
          </div>
        </div>
      </section>
    </section>

    <!-- Gallery -->
    <!-- <section id="gallery" class="animate-on-scroll py-20 bg-gray-900">
      <section id="gallery" class="py-20 bg-gray-900">
        <div class="max-w-7xl mx-auto px-6">
          <h2 class="text-4xl font-bold text-center text-yellow-400">Gallery</h2>

          <div class="grid md:grid-cols-3 gap-6 mt-12 cursor-pointer">
            <div v-for="img in gallery" :key="img.id"
              class="overflow-hidden rounded-xl shadow-lg hover:shadow-yellow-500/40 transition">
              <img :src="img.image" class="hover:scale-110 transition duration-500" />
            </div>
          </div>
        </div>
      </section>
    </section> -->
    <!-- Luxury Animated Gallery -->
    <!-- <section id="gallery" class="animate-on-scroll py-20 bg-gray-900 px-4">
      <div class="max-w-7xl mx-auto">
        <h2 class="text-3xl md:text-4xl font-bold text-center text-yellow-400 mb-14">
          Gallery
        </h2>

        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-8 perspective">
          <div v-for="(img, index) in gallery" :key="img.id" class="gallery-card"
            :style="{ animationDelay: `${index * 120}ms` }">
            <div class="image-wrapper">
              <img :src="img.image" class="gallery-img" />
              <div class="shine"></div>
            </div>
          </div>
        </div>
      </div>
    </section> -->
    <!-- Luxury Glass Carousel Gallery -->
    <section id="gallery" class="py-24 bg-gradient-to-b from-gray-900 to-black px-4 overflow-hidden">
      <div class="max-w-7xl mx-auto">
        <h2 class="text-4xl font-bold text-center text-yellow-400 mb-16 tracking-wide">
          Luxury Showcase
        </h2>

        <div class="relative">

          <!-- Carousel Track -->
          <div class="flex transition-transform duration-1000 ease-[cubic-bezier(.22,1,.36,1)]"
            :style="{ transform: `translateX(-${currentIndex * 100}%)` }">
            <div v-for="img in gallery" :key="img.id" class="min-w-full flex justify-center px-6">
              <div class="glass-card">
                <img :src="img.image" class="carousel-img" />
              </div>
            </div>
          </div>

          <!-- Arrows -->
          <button @click="prevSlide" class="carousel-btn left-6">
            ‹
          </button>

          <button @click="nextSlide" class="carousel-btn right-6">
            ›
          </button>

          <!-- Dots -->
          <div class="flex justify-center mt-10 space-x-3">
            <span v-for="(img, index) in gallery" :key="index" @click="goToSlide(index)"
              :class="currentIndex === index ? 'bg-yellow-400 scale-125' : 'bg-gray-600'"
              class="w-3 h-3 rounded-full cursor-pointer transition-all duration-300"></span>
          </div>

        </div>
      </div>
    </section>

    <!-- Google Map -->
    <section class="animate-on-scroll py-20 bg-black text-center">
      <section class="py-20 bg-black text-center">
        <h2 class="text-4xl font-bold text-yellow-400 mb-8">Visit Us</h2>

        <div class="max-w-5xl mx-auto rounded-3xl overflow-hidden border border-gray-800 shadow-2xl">
          <iframe src="https://www.google.com/maps?q=Los+Angeles&output=embed" width="100%" height="400"
            style="border:0;" loading="lazy">
          </iframe>
        </div>
      </section>
    </section>

    <!-- Contact -->
    <section id="contact" class="animate-on-scroll py-20 bg-gray-900">
      <section id="contact" class="py-20 bg-gray-900">
        <div class="max-w-4xl mx-auto px-6">
          <h2 class="text-4xl text-center font-bold text-yellow-400">Contact Us</h2>

          <form @submit.prevent="submitForm" class="mt-10 grid gap-6">
            <input v-model="form.name" type="text" placeholder="Your Name"
              class="bg-gray-800 p-4 rounded-lg focus:ring-2 focus:ring-yellow-500 outline-none" />

            <input v-model="form.email" type="email" placeholder="Your Email"
              class="bg-gray-800 p-4 rounded-lg focus:ring-2 focus:ring-yellow-500 outline-none" />

            <textarea v-model="form.message" rows="5" placeholder="Your Message"
              class="bg-gray-800 p-4 rounded-lg focus:ring-2 focus:ring-yellow-500 outline-none"></textarea>

            <button type="submit"
              class="bg-yellow-500 py-3 rounded-lg text-black font-bold hover:bg-yellow-400 transition">
              Send Message
            </button>
          </form>
        </div>
      </section>
    </section>

    <!-- Feedback Section -->
    <section id="feedback" class="animate-on-scroll py-24 bg-gradient-to-b from-gray-900 to-black">
      <section id="feedback" class="py-24 bg-gradient-to-b from-gray-900 to-black">
        <div class="max-w-6xl mx-auto px-6">

          <h2 class="text-4xl font-bold text-center text-yellow-400 mb-16">
            Client Feedback
          </h2>

          <!-- Testimonials Grid -->
          <div class="grid md:grid-cols-3 gap-8 mb-16">
            <div v-for="review in reviews" :key="review.id"
              class="bg-gray-800 p-8 rounded-2xl border border-gray-700 hover:border-yellow-400 transition">

              <!-- Stars -->
              <div class="flex mb-4">
                <span v-for="star in 5" :key="star"
                  :class="star <= review.rating ? 'text-yellow-400' : 'text-gray-600'">
                  ★
                </span>
              </div>

              <p class="text-gray-300 mb-6 italic">
                "{{ review.message }}"
              </p>

              <h4 class="font-semibold text-white">
                - {{ review.name }}
              </h4>
            </div>
          </div>

          <!-- Add Review Form -->
          <div class="bg-gray-900 p-10 rounded-3xl border border-gray-700 max-w-3xl mx-auto">
            <h3 class="text-2xl font-bold text-yellow-400 mb-6 text-center">
              Leave a Review
            </h3>

            <form @submit.prevent="addReview" class="grid gap-6">

              <input v-model="newReview.name" type="text" placeholder="Your Name"
                class="bg-gray-800 p-4 rounded-lg focus:ring-2 focus:ring-yellow-500 outline-none" required />

              <textarea v-model="newReview.message" rows="4" placeholder="Your Feedback"
                class="bg-gray-800 p-4 rounded-lg focus:ring-2 focus:ring-yellow-500 outline-none" required>
        </textarea>

              <!-- Rating Select -->
              <select v-model="newReview.rating"
                class="bg-gray-800 p-4 rounded-lg focus:ring-2 focus:ring-yellow-500 outline-none">
                <option disabled value="">Select Rating</option>
                <option :value="5">★★★★★ (5)</option>
                <option :value="4">★★★★☆ (4)</option>
                <option :value="3">★★★☆☆ (3)</option>
                <option :value="2">★★☆☆☆ (2)</option>
                <option :value="1">★☆☆☆☆ (1)</option>
              </select>

              <button type="submit"
                class="bg-yellow-500 text-black py-3 rounded-lg font-bold hover:bg-yellow-400 transition">
                Submit Review
              </button>

            </form>
          </div>

        </div>
      </section>
    </section>

    <!-- Footer -->
    <footer class="bg-black text-gray-400 text-center py-6 border-t border-gray-800">
      © 2026 Elite Auto Detail. All rights reserved.
    </footer>

  </div>
</template>

<script setup>
import { ref } from 'vue'
import { onMounted, onUnmounted } from 'vue'

const currentIndex = ref(0)
let autoSlide = null

const nextSlide = () => {
  currentIndex.value =
    (currentIndex.value + 1) % gallery.length
}

const prevSlide = () => {
  currentIndex.value =
    (currentIndex.value - 1 + gallery.length) % gallery.length
}

const goToSlide = (index) => {
  currentIndex.value = index
}

onMounted(() => {
  autoSlide = setInterval(nextSlide, 4000)
})

onUnmounted(() => {
  clearInterval(autoSlide)
})

/* Mobile Menu */
const menuOpen = ref(false)
const toggleMenu = () => {
  menuOpen.value = !menuOpen.value
}

/* Scroll Reveal Animation */
onMounted(() => {
  const observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          entry.target.classList.add('animate-show')
        }
      })
    },
    { threshold: 0.15 }
  )

  document.querySelectorAll('.animate-on-scroll').forEach((el) => {
    observer.observe(el)
  })
})

/* Services */
const services = [
  {
    title: "Exterior Detail",
    description: "Deep wash, polish, wax & ceramic protection."
  },
  {
    title: "Interior Detail",
    description: "Steam cleaning, shampoo, leather conditioning."
  },
  {
    title: "Full Package",
    description: "Complete interior & exterior premium treatment."
  }
]

/* Pricing */
const pricing = [
  {
    name: "Basic",
    price: 99,
    features: ["Exterior Wash", "Tire Shine", "Interior Vacuum"]
  },
  {
    name: "Premium",
    price: 199,
    features: ["Everything in Basic", "Wax Protection", "Interior Shampoo"]
  },
  {
    name: "Ultimate",
    price: 349,
    features: ["Everything in Premium", "Paint Correction", "Ceramic Coating"]
  }
]

const gallery = [
  { id: 1, image: 'https://images.unsplash.com/photo-1503376780353-7e6692767b70?q=80&w=1170&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D' },
  { id: 2, image: 'https://images.unsplash.com/photo-1603584173870-7f23fdae1b7a?q=80&w=1169&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D' },
  { id: 3, image: 'https://images.unsplash.com/photo-1511919884226-fd3cad34687c?q=80&w=1170&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D' },
  { id: 4, image: 'https://images.unsplash.com/photo-1542362567-b07e54358753?q=80&w=1170&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D' },
  { id: 5, image: 'https://images.unsplash.com/photo-1494905998402-395d579af36f?q=80&w=1170&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D' },
  { id: 6, image: 'https://images.unsplash.com/photo-1469285994282-454ceb49e63c?q=80&w=1171&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D' }
]

/* Contact Form */
const form = ref({
  name: "",
  email: "",
  message: ""
})

const submitForm = () => {
  alert("Message sent successfully!")
  form.value = { name: "", email: "", message: "" }
}

/* Reviews Data */
const reviews = ref([
  {
    id: 1,
    name: "Michael R.",
    rating: 5,
    message: "Absolutely incredible work. My car looks brand new again!"
  },
  {
    id: 2,
    name: "Samantha L.",
    rating: 5,
    message: "Professional, detailed, and worth every dollar."
  },
  {
    id: 3,
    name: "James K.",
    rating: 4,
    message: "Great service and attention to detail. Highly recommend."
  }
])

/* New Review Form */
const newReview = ref({
  name: "",
  message: "",
  rating: ""
})

const addReview = () => {
  if (!newReview.value.name || !newReview.value.message || !newReview.value.rating) {
    alert("Please complete all fields.")
    return
  }

  reviews.value.unshift({
    id: Date.now(),
    name: newReview.value.name,
    message: newReview.value.message,
    rating: Number(newReview.value.rating)
  })

  newReview.value = {
    name: "",
    message: "",
    rating: ""
  }
}
</script>

<style>
html {
  scroll-behavior: smooth;
}

/* Scroll Animation Base */
.animate-on-scroll {
  opacity: 0;
  transform: translateY(50px);
  transition: all 0.9s ease;
}

.animate-show {
  opacity: 1;
  transform: translateY(0);
}

/* Hero Text Animation */
#home h2 {
  animation: fadeSlideDown 1s ease forwards;
}

#home p {
  animation: fadeSlideUp 1.2s ease forwards;
}

@keyframes fadeSlideDown {
  from {
    opacity: 0;
    transform: translateY(-40px);
  }

  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes fadeSlideUp {
  from {
    opacity: 0;
    transform: translateY(40px);
  }

  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Button Glow Effect */
button:hover,
a:hover {
  box-shadow: 0 0 20px rgba(250, 204, 21, 0.6);
  transition: all 0.3s ease;
}

/* Gallery Hover Zoom Smooth */
#gallery img {
  transition: transform 0.8s ease;
}

/* 3D Perspective */
.perspective {
  perspective: 1200px;
}

/* Card Base */
.gallery-card {
  opacity: 0;
  transform: translateY(60px) scale(0.95);
  animation: revealCard 0.9s ease forwards;
}

/* Reveal Animation */
@keyframes revealCard {
  to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

/* Image Container */
.image-wrapper {
  position: relative;
  overflow: hidden;
  border-radius: 20px;
  transform-style: preserve-3d;
  transition: transform 0.6s ease, box-shadow 0.6s ease;
}

/* Image */
.gallery-img {
  width: 100%;
  height: 260px;
  object-fit: cover;
  transition: transform 0.8s ease;
}

/* Hover 3D Tilt */
.gallery-card:hover .image-wrapper {
  transform: rotateY(8deg) rotateX(4deg) scale(1.03);
  box-shadow: 0 25px 50px rgba(250, 204, 21, 0.25);
}

.gallery-card:hover .gallery-img {
  transform: scale(1.12);
}

/* Shine Effect */
.shine {
  position: absolute;
  top: 0;
  left: -75%;
  width: 50%;
  height: 100%;
  background: linear-gradient(120deg,
      rgba(255, 255, 255, 0.1),
      rgba(255, 255, 255, 0.4),
      rgba(255, 255, 255, 0.1));
  transform: skewX(-20deg);
}

.gallery-card:hover .shine {
  animation: shineMove 0.9s ease forwards;
}

@keyframes shineMove {
  100% {
    left: 125%;
  }
}

/* Responsive Heights */
@media (min-width: 768px) {
  .gallery-img {
    height: 300px;
  }
}

@media (min-width: 1024px) {
  .gallery-img {
    height: 340px;
  }
}

/* ========================= */
/* Glassmorphism Carousel */
/* ========================= */

.glass-card {
  position: relative;
  width: 85%;
  max-width: 950px;
  border-radius: 30px;
  overflow: hidden;

  background: rgba(255, 255, 255, 0.05);
  backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.15);

  box-shadow:
    0 25px 60px rgba(0, 0, 0, 0.6),
    0 0 40px rgba(250, 204, 21, 0.15);

  transition: transform 0.6s ease, box-shadow 0.6s ease;
}

.glass-card:hover {
  transform: scale(1.02);
  box-shadow:
    0 35px 80px rgba(0, 0, 0, 0.7),
    0 0 60px rgba(250, 204, 21, 0.3);
}

.carousel-img {
  width: 100%;
  height: 500px;
  object-fit: cover;
  transition: transform 1.2s ease;
}

.glass-card:hover .carousel-img {
  transform: scale(1.08);
}

/* Arrow Buttons */
.carousel-btn {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  background: rgba(0, 0, 0, 0.4);
  backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 255, 255, 0.2);
  color: #facc15;
  font-size: 2.5rem;
  padding: 12px 18px;
  border-radius: 50%;
  cursor: pointer;
  transition: all 0.4s ease;
}

.carousel-btn:hover {
  background: rgba(250, 204, 21, 0.9);
  color: black;
  transform: translateY(-50%) scale(1.1);
  box-shadow: 0 0 25px rgba(250, 204, 21, 0.6);
}

/* Responsive */
@media (max-width: 768px) {
  .carousel-img {
    height: 320px;
  }
}
</style>