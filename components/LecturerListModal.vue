<template>
  <!-- Modal Overlay -->
  <Teleport to="body">
    <Transition name="modal">
      <div v-if="isOpen" class="fixed inset-0 z-50 overflow-y-auto" @click.self="closeModal">
        <!-- Backdrop -->
        <div class="fixed inset-0 bg-gray-900 bg-opacity-75 backdrop-blur-sm transition-opacity"></div>
        
        <!-- Modal Container -->
        <div class="flex min-h-screen items-center justify-center p-4">
          <div class="relative w-full max-w-7xl transform transition-all">
            <!-- Modal Content -->
            <div class="relative bg-white rounded-2xl shadow-2xl">
              <!-- Close Button -->
              <button
                @click="closeModal"
                class="absolute top-4 right-4 z-10 p-2 text-gray-400 hover:text-gray-600 bg-white rounded-full shadow-lg hover:shadow-xl transition-all duration-200"
                aria-label="Close modal"
              >
                <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
                </svg>
              </button>

              <!-- Modal Header -->
              <div class="px-8 pt-8 pb-4 border-b border-gray-200">
                <h2 class="text-2xl font-bold text-gray-900">Select Lecturer to Add</h2>
                <p class="text-sm text-gray-600 mt-1">Choose a lecturer from the list below to add to {{ facultyName }}</p>
              </div>

              <!-- Lecturer List Component -->
              <div class="p-6 max-h-[calc(100vh-200px)] overflow-y-auto">
                <LecturerList
                  ref="lecturerListRef"
                  :title="`Available Lecturers`"
                  :subtitle="`Select a lecturer to add to ${facultyName}`"
                  :showAddButton="false"
                  :showEditButton="false"
                  :showToggleButton="false"
                  :showDeleteButton="false"
                  @view-details="handleSelectLecturer"
                />
              </div>

              <!-- Modal Footer -->
              <div class="px-8 py-4 bg-gray-50 border-t border-gray-200 rounded-b-2xl flex justify-end">
                <button
                  @click="closeModal"
                  class="px-6 py-2.5 border border-gray-300 rounded-lg text-gray-700 hover:bg-gray-100 transition-all duration-200 shadow-sm hover:shadow-md font-medium"
                >
                  Cancel
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </Transition>
  </Teleport>
</template>

<script setup lang="ts">
import { ref } from 'vue'

interface Lecturer {
  email: string
  displayName: string | undefined
  photoURL: string | undefined
  role: 'lecturer'
  isActive: boolean
  createdAt: any
}

interface Props {
  isOpen: boolean
  facultyName?: string
}

const props = withDefaults(defineProps<Props>(), {
  facultyName: 'this faculty'
})

const emit = defineEmits<{
  (e: 'close'): void
  (e: 'select-lecturer', lecturer: Lecturer): void
}>()

const lecturerListRef = ref()

const closeModal = () => {
  emit('close')
}

const handleSelectLecturer = (lecturer: Lecturer) => {
  emit('select-lecturer', lecturer)
}

// Close modal on ESC key
const handleKeydown = (event: KeyboardEvent) => {
  if (event.key === 'Escape' && props.isOpen) {
    closeModal()
  }
}

onMounted(() => {
  document.addEventListener('keydown', handleKeydown)
})

onUnmounted(() => {
  document.removeEventListener('keydown', handleKeydown)
})
</script>

<style scoped>
.modal-enter-active,
.modal-leave-active {
  transition: opacity 0.3s ease;
}

.modal-enter-from,
.modal-leave-to {
  opacity: 0;
}

.modal-enter-active .relative,
.modal-leave-active .relative {
  transition: transform 0.3s ease;
}

.modal-enter-from .relative,
.modal-leave-to .relative {
  transform: scale(0.95);
}
</style>
