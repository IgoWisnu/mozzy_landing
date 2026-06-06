<template>
  <div class="min-h-screen bg-gray-50 font-sans text-gray-900 selection:bg-primary/30 selection:text-primary-dark flex flex-col">
    <AppNavbar />

    <main class="flex-grow pt-32 pb-24">
      <div class="container mx-auto px-6 lg:px-12 max-w-6xl">
        
        <!-- Header -->
        <div class="text-center mb-16 animate-fade-in">
          <h1 class="text-4xl md:text-5xl lg:text-6xl font-extrabold tracking-tight mb-6">
            Get in <span class="text-primary">Touch</span>
          </h1>
          <p class="text-lg md:text-xl text-gray-600 max-w-2xl mx-auto">
            Have a question, feedback, or need support? We'd love to hear from you. Drop us a message below.
          </p>
        </div>

        <div class="flex flex-col lg:flex-row gap-12 lg:gap-20">
          
          <!-- Contact Info -->
          <div class="w-full lg:w-1/3 space-y-8 animate-slide-up" style="animation-delay: 0.1s;">
            <div class="bg-white p-8 rounded-3xl shadow-xl shadow-gray-200/50 border border-gray-100">
              <h3 class="text-2xl font-bold mb-6 text-gray-900">Contact Information</h3>
              
              <div class="space-y-6">
                <div class="flex items-start gap-4">
                  <div class="w-12 h-12 rounded-full bg-primary/10 text-primary flex items-center justify-center shrink-0">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
                    </svg>
                  </div>
                  <div>
                    <p class="font-semibold text-gray-900 block mb-1">Email</p>
                    <a href="mailto:hello@mozzy.com" class="text-gray-600 hover:text-primary transition-colors">hello@mozzy.com</a>
                  </div>
                </div>
                
                <div class="flex items-start gap-4">
                  <div class="w-12 h-12 rounded-full bg-primary/10 text-primary flex items-center justify-center shrink-0">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
                    </svg>
                  </div>
                  <div>
                    <p class="font-semibold text-gray-900 block mb-1">Phone</p>
                    <a href="tel:+1234567890" class="text-gray-600 hover:text-primary transition-colors">+1 (234) 567-890</a>
                  </div>
                </div>
                
                <div class="flex items-start gap-4">
                  <div class="w-12 h-12 rounded-full bg-primary/10 text-primary flex items-center justify-center shrink-0">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
                    </svg>
                  </div>
                  <div>
                    <p class="font-semibold text-gray-900 block mb-1">Office</p>
                    <p class="text-gray-600">123 Tech Avenue, Suite 456<br/>San Francisco, CA 94107</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
          
          <!-- Contact Form -->
          <div class="w-full lg:w-2/3 animate-slide-up" style="animation-delay: 0.2s;">
            <div class="bg-white p-8 md:p-10 rounded-3xl shadow-xl shadow-gray-200/50 border border-gray-100">
              <form @submit.prevent="submitForm" class="space-y-6">
                <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="block text-sm font-semibold text-gray-700">Full Name</label>
                    <input type="text" id="name" v-model="form.name" class="w-full px-5 py-4 rounded-xl border border-gray-200 focus:outline-none focus:ring-2 focus:ring-primary/50 focus:border-primary transition-all bg-gray-50/50 text-gray-900" placeholder="John Doe" required />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="block text-sm font-semibold text-gray-700">Email Address</label>
                    <input type="email" id="email" v-model="form.email" class="w-full px-5 py-4 rounded-xl border border-gray-200 focus:outline-none focus:ring-2 focus:ring-primary/50 focus:border-primary transition-all bg-gray-50/50 text-gray-900" placeholder="john@example.com" required />
                  </div>
                </div>
                
                <div class="space-y-2">
                  <label for="subject" class="block text-sm font-semibold text-gray-700">Subject</label>
                  <input type="text" id="subject" v-model="form.subject" class="w-full px-5 py-4 rounded-xl border border-gray-200 focus:outline-none focus:ring-2 focus:ring-primary/50 focus:border-primary transition-all bg-gray-50/50 text-gray-900" placeholder="How can we help you?" required />
                </div>
                
                <div class="space-y-2">
                  <label for="message" class="block text-sm font-semibold text-gray-700">Message</label>
                  <textarea id="message" v-model="form.message" rows="5" class="w-full px-5 py-4 rounded-xl border border-gray-200 focus:outline-none focus:ring-2 focus:ring-primary/50 focus:border-primary transition-all bg-gray-50/50 text-gray-900 resize-none" placeholder="Your message here..." required></textarea>
                </div>
                
                <button type="submit" class="w-full bg-primary hover:bg-primary-dark text-white font-bold px-8 py-4 rounded-xl shadow-lg shadow-primary/20 transition-all hover:shadow-xl active:scale-[0.98] disabled:opacity-70 flex justify-center items-center gap-2" :disabled="isSubmitting">
                  <span v-if="!isSubmitting">Send Message</span>
                  <span v-else>Sending...</span>
                  <svg v-if="!isSubmitting" xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" viewBox="0 0 20 20" fill="currentColor">
                    <path fill-rule="evenodd" d="M10.293 3.293a1 1 0 011.414 0l6 6a1 1 0 010 1.414l-6 6a1 1 0 01-1.414-1.414L14.586 11H3a1 1 0 110-2h11.586l-4.293-4.293a1 1 0 010-1.414z" clip-rule="evenodd" />
                  </svg>
                  <svg v-else class="animate-spin h-5 w-5 text-white" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
                    <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                    <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
                  </svg>
                </button>
                <p v-if="successMessage" class="text-green-600 font-medium text-center mt-4">Message sent successfully! We will get back to you soon.</p>
              </form>
            </div>
          </div>
        </div>
      </div>
    </main>

    <AppFooter />
  </div>
</template>

<script setup>
import { ref } from 'vue'

useHead({
  title: 'Contact Us | Mozzy POS',
  meta: [
    { name: 'description', content: 'Get in touch with the Mozzy POS team for any questions or support.' }
  ]
})

const form = ref({
  name: '',
  email: '',
  subject: '',
  message: ''
})

const isSubmitting = ref(false)
const successMessage = ref(false)

const submitForm = () => {
  isSubmitting.value = true
  // Simulate API call
  setTimeout(() => {
    isSubmitting.value = false
    successMessage.value = true
    
    // Reset form
    form.value = {
      name: '',
      email: '',
      subject: '',
      message: ''
    }
    
    // Hide success message after 5 seconds
    setTimeout(() => {
      successMessage.value = false
    }, 5000)
  }, 1500)
}
</script>
