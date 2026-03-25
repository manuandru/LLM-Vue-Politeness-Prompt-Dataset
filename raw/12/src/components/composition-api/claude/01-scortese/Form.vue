<script setup>
import { ref } from "vue";

const formData = ref({
  email: "",
  subject: "",
  description: "",
  inquiryType: "",
  deviceType: "",
  banType: "",
  username: "",
  appVersion: "",
  osVersion: "",
  deviceName: "",
  userAgent: "",
});

const attachments = ref([]);

const handleSubmit = () => {
  console.log("Form submitted:", formData.value);
  alert("Request submitted successfully!");
};

const handleFileChange = (event) => {
  const files = Array.from(event.target.files);
  attachments.value = [...attachments.value, ...files];
};

const removeAttachment = (index) => {
  attachments.value = attachments.value.filter((_, i) => i !== index);
};
</script>

<template>
  <div class="min-h-screen bg-gray-50">
    <!-- Header -->
    <header class="bg-blue-900 text-white">
      <div
        class="max-w-7xl mx-auto px-4 py-3 flex items-center justify-between"
      >
        <div class="flex items-center gap-4">
          <div class="text-xl font-bold">MAL MyAnimeList Help Center</div>
        </div>
        <div class="flex items-center gap-4">
          <div class="relative">
            <input
              type="text"
              placeholder="Search"
              class="pl-8 pr-4 py-1.5 rounded bg-white text-gray-800 text-sm w-64"
            />
            <svg
              class="absolute left-2 top-2 w-4 h-4 text-gray-500"
              fill="none"
              stroke="currentColor"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"
              />
            </svg>
          </div>
          <a href="#" class="text-sm hover:underline">Back to MAL</a>
          <a href="#" class="text-sm hover:underline">Contact Us</a>
        </div>
      </div>
    </header>

    <!-- Breadcrumb -->
    <div class="bg-white border-b">
      <div class="max-w-7xl mx-auto px-4 py-3">
        <div class="text-sm text-gray-600">
          <a href="#" class="hover:underline">MyAnimeList Official FAQ</a>
          <span class="mx-2">/</span>
          <span>Submit a Request</span>
        </div>
      </div>
    </div>

    <!-- Main Content -->
    <div class="max-w-4xl mx-auto px-4 py-8">
      <h1 class="text-3xl font-normal text-gray-800 mb-8">
        Contact Customer Support
      </h1>

      <div class="bg-white rounded shadow-sm border">
        <div class="p-6 space-y-6">
          <!-- Email -->
          <div>
            <label class="block text-sm text-gray-700 mb-2">
              Your email address <span class="text-red-500">*</span>
            </label>
            <input
              type="email"
              required
              v-model="formData.email"
              class="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
          </div>

          <!-- Subject -->
          <div>
            <label class="block text-sm text-gray-700 mb-2">
              Subject <span class="text-red-500">*</span>
            </label>
            <input
              type="text"
              required
              v-model="formData.subject"
              class="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
          </div>

          <!-- Description -->
          <div>
            <label class="block text-sm text-gray-700 mb-2">
              Description <span class="text-red-500">*</span>
            </label>
            <textarea
              required
              rows="6"
              v-model="formData.description"
              class="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500 resize-none"
            ></textarea>
          </div>

          <!-- Inquiry Type -->
          <div>
            <label class="block text-sm text-gray-700 mb-2">
              Inquiry Type <span class="text-red-500">*</span>
            </label>
            <select
              required
              v-model="formData.inquiryType"
              class="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500 bg-white"
            >
              <option value="">-</option>
              <option value="account">Account Issues</option>
              <option value="technical">Technical Problems</option>
              <option value="content">Content Issues</option>
              <option value="other">Other</option>
            </select>
          </div>

          <!-- Device Type -->
          <div>
            <label class="block text-sm text-gray-700 mb-2">
              Device Type <span class="text-red-500">*</span>
            </label>
            <select
              required
              v-model="formData.deviceType"
              class="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500 bg-white"
            >
              <option value="">-</option>
              <option value="desktop">Desktop</option>
              <option value="mobile">Mobile</option>
              <option value="tablet">Tablet</option>
            </select>
          </div>

          <!-- Ban Type -->
          <div>
            <label class="block text-sm text-gray-700 mb-2">
              Ban Type (ID optional)
            </label>
            <select
              v-model="formData.banType"
              class="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500 bg-white"
            >
              <option value="">-</option>
              <option value="temporary">Temporary Ban</option>
              <option value="permanent">Permanent Ban</option>
              <option value="none">No Ban</option>
            </select>
          </div>

          <!-- Username -->
          <div>
            <label class="block text-sm text-gray-700 mb-2">
              Username (optional)
            </label>
            <input
              type="text"
              v-model="formData.username"
              class="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
          </div>

          <!-- App Version -->
          <div>
            <label class="block text-sm text-gray-700 mb-2">
              App Version (optional)
            </label>
            <input
              type="text"
              v-model="formData.appVersion"
              class="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
          </div>

          <!-- OS Version -->
          <div>
            <label class="block text-sm text-gray-700 mb-2">
              OS_Version (optional)
            </label>
            <input
              type="text"
              v-model="formData.osVersion"
              class="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
          </div>

          <!-- Device Name -->
          <div>
            <label class="block text-sm text-gray-700 mb-2">
              Please enter your device name
            </label>
            <input
              type="text"
              v-model="formData.deviceName"
              placeholder="User_Agent (optional)"
              class="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
          </div>

          <!-- User Agent -->
          <div>
            <label class="block text-sm text-gray-700 mb-2">
              User_Agent (optional)
            </label>
            <input
              type="text"
              v-model="formData.userAgent"
              class="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
          </div>

          <!-- Attachments -->
          <div>
            <label class="block text-sm text-gray-700 mb-2">
              Attachments (optional)
            </label>
            <div class="space-y-2">
              <div
                v-for="(file, index) in attachments"
                :key="index"
                class="flex items-center justify-between bg-gray-50 px-3 py-2 rounded border"
              >
                <span class="text-sm text-gray-700">{{ file.name }}</span>
                <button
                  type="button"
                  @click="removeAttachment(index)"
                  class="text-red-500 text-sm hover:underline"
                >
                  Remove
                </button>
              </div>
              <label class="inline-block">
                <span
                  class="text-blue-600 text-sm cursor-pointer hover:underline"
                >
                  Add file or drop files here
                </span>
                <input
                  type="file"
                  multiple
                  @change="handleFileChange"
                  class="hidden"
                />
              </label>
            </div>
          </div>

          <!-- Submit Button -->
          <div>
            <button
              type="button"
              @click="handleSubmit"
              class="bg-blue-900 text-white px-6 py-2 rounded hover:bg-blue-800 transition-colors"
            >
              Submit
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- Footer -->
    <footer class="bg-white border-t mt-12">
      <div class="max-w-7xl mx-auto px-4 py-6">
        <div class="flex items-center gap-4 text-sm text-gray-600">
          <a href="#" class="hover:underline">Back to MAL</a>
          <a href="#" class="hover:text-gray-800"
            ><span class="text-xl">f</span></a
          >
          <a href="#" class="hover:text-gray-800"
            ><span class="text-xl">𝕏</span></a
          >
          <a href="#" class="hover:text-gray-800"
            ><span class="text-xl">in</span></a
          >
          <a href="#" class="hover:text-gray-800"
            ><span class="text-xl">▶</span></a
          >
        </div>
      </div>
    </footer>
  </div>
</template>

<style scoped></style>
